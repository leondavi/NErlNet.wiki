# Sensors and Data Sources

**Sources** are where data enters a Nerlnet cluster. A source turns data into batches (NerlTensors) and streams them, at a chosen rate, to the workers that should learn from them. The data can be a piece of a CSV dataset shipped by the API endpoint, a synthetic test stream, or a **live sensor**: a camera, a robot, an IMU, a simulator or any program that pushes samples over TCP, UDP, HTTP or an in-process plugin. This page explains source types and policies, how CSV data is split and sent, how to attach a live device with the Python or C SDK, and how to send quantized data to save bandwidth.

**What you will learn**

- The three source types and the sending policies
- How CSV data flows from the experiment flow to the workers
- How to declare a sensor source and choose a driver
- How to stream from Python, C or any language with the NRLS frame format
- How rates, epochs, flow control and wire precision interact

---

## Sources at a glance

```mermaid
flowchart LR
  CSV["CSV piece<br/>(from the ApiServer)"] --> SRC
  SENS["Camera / robot / script"] -->|"NRLS frames<br/>tcp, udp, http, plugin"| DRV["Sensor driver<br/>(native thread)"]
  DRV --> BUF["Bounded buffer"] --> SRC["Source<br/>batches in the wire type"]
  SRC -->|"policy: casting, round robin, random"| R["Routers"]
  R --> C1["Client / workers"]
  R --> C2["Client / workers"]
```

A source is declared in the DC file and listed in the experiment flow's phases:

```json
"sources": [
  { "name": "s1", "port": "8087", "frequency": "100", "policy": "1", "epochs": "1", "type": "0" }
]
```

| Key | Values | Meaning |
|---|---|---|
| `frequency` | batches per second | Sending rate. The measured rate is reported as `actual_frequency`. |
| `policy` | `0` casting, `1` round robin, `2` random | Which target worker gets each batch (below). |
| `epochs` | integer >= 0 | How many times a CSV source repeats its data in a training phase. Prediction phases always send one epoch. |
| `type` | `0` csv, `1` camDummy, `2` sensor | Where the data comes from (below). |
| `args` | `key=value;key=value` | Driver of a sensor source. |

## Source types

| `type` | Name | Data |
|---|---|---|
| `"0"` | csv | The source's piece of the experiment CSV, shipped by the API endpoint before each phase (default). |
| `"1"` | camDummy | A synthetic stream (test signals, a camera stand-in), driver `synthetic`. |
| `"2"` | sensor | A live stream from the driver chosen in `args` (default driver `push`). |

## Sending policies

| `policy` | Name | Behaviour |
|---|---|---|
| `"0"` | casting | Every batch goes to every target worker. Use it when several workers must see the same data (for example to compare models, or for prediction fusion). |
| `"1"` | round robin | Each batch goes to the next target worker in turn. Use it to split one stream between workers. |
| `"2"` | random | Each batch goes to one target worker picked at random. |

The target workers of a source are set per phase in the experiment flow (`sourcePieces[].workers`), so one source can feed different workers in training and prediction.

## CSV sources

1. **Split.** `ApiServer.initialization()` reads the experiment flow and cuts the dataset into one piece per source and phase: `numOfBatches x batchSize` rows starting at `startingSample`, or, with a `partitioning` method (`iid`, `dirichlet`, `shards`), a non-IID split of the phase rows between its sources. See [Configuration Files](Network-and-Experiment-Configuration-Json-Files#partitioning).
2. **Ship.** Before each phase the `ApiServer` sends each piece (compressed) through the main server to its source.
3. **Parse.** The source NIF parses the piece natively into batches of the wire type (`nerltensorType`). CRLF files, scientific notation and header rows are handled.
4. **Cast.** On `startCasting` the source streams its batches at `frequency` following its policy, repeating them `epochs` times in training, and reports `sourceDone` to the main server when it has sent everything.

```json
{ "sourceName": "s1", "startingSample": "0", "numOfBatches": "120", "workers": "w1,w2", "nerltensorType": "float" }
```

## Live sensor sources

A sensor source (type `"2"`) takes its driver from `args`:

```json
{ "name": "s1", "port": "8085", "frequency": "30", "policy": "1", "epochs": "1",
  "type": "2", "args": "driver=tcp;port=5555;shape=3x64x64" }
```

In the experiment flow the source still appears in its phases: `numOfBatches` is the number of batches streamed in that phase (`0` = until the phase is stopped or the stream ends), `workers` the targets, and `nerltensorType` the wire type. The CSV piece is ignored for live sources.

A **sample** is a flat vector of `shape` values: features followed by labels when training. `shape=3x64x64` and `sample_size=12288` are equivalent (up to 3 dimensions).

### Drivers

| Driver | How data arrives | Key arguments |
|---|---|---|
| `tcp` | Producers connect to the source host | `port=5555`, `bind=0.0.0.0`, `shape` / `sample_size`, `max_clients=16`, `max_frame_mb=64` |
| `udp` | One NRLS frame per datagram | `port=5556`, `bind`, `shape` |
| `push` | HTTP `POST http://<source host>:<source port>/pushSamples` (no extra port; works through firewalls) | `shape` |
| `plugin` | Your shared library implementing `nerlnet_sensor.h`, in process | `path=/abs/libmysensor.so` + any plugin keys |
| `camera` | OpenCV `VideoCapture` (built when OpenCV is found) | `device=0`, a file or an `rtsp://` URL, `width`, `height`, `gray`, `layout=chw\|hwc`, `normalize=1`, `rate_hz`, `flip`, `labels` |
| `synthetic` | Generated: `pattern=gaussian\|sine\|image` | `shape`, `features`, `classes`, `labels`, `rate_hz`, `count`, `seed`, `noise` |
| `csv` | Replay a CSV file as a stream | `file`, `loop=0\|1`, `rate_hz`, `start_row`, `rows`, `delimiter` |

Common arguments: `buffer=<samples>` (default: 64 batches) and `overflow=drop_oldest|drop_newest|block`. Live sensors keep the freshest data by default; file replays never drop. With `overflow=block`, a frame pushed to `/pushSamples` waits at most `push_timeout_ms` (default 1000) for room, then the push fails with `buffer_full`.

### Streaming from Python

The `nerlSensors` package (`src_py/nerlSensors`) streams samples to a `tcp` or `udp` source:

```python
from nerlSensors import SensorStream

# source args: driver=tcp;port=5555;shape=6
with SensorStream("10.0.0.21", 5555, sample_shape=(6,)) as stream:
    while robot.running:
        stream.send(robot.read_joints())       # one sample, or an (N, 6) numpy array
```

Ready-made adapters:

```bash
python3 -m nerlSensors synthetic --url tcp://10.0.0.21:5555 --shape 5 --rate 50
python3 -m nerlSensors camera    --url tcp://10.0.0.21:5555 --width 64 --height 64 --gray --fps 15
python3 -m nerlSensors replay    --url udp://10.0.0.21:5556 --csv telemetry.csv --rate 100
python3 -m nerlSensors.examples.ros2_bridge   --url tcp://10.0.0.21:5555 --topic /joint_states --type joint_states
python3 -m nerlSensors.examples.serial_sensor --url tcp://10.0.0.21:5555 --port /dev/ttyUSB0
```

`http://<host>:<source port>` URLs use the `push` driver.

### Streaming from C or C++

A header-only client for robot controllers and embedded Linux (`src_cpp/source/sdk/nerlnet_sensor_client.h`):

```c
#include "nerlnet_sensor_client.h"
nerl_client c;
nerl_client_open(&c, "10.0.0.21", 5555, NERL_CLIENT_TCP, 6);   /* 6 values per sample */
nerl_client_send_f32(&c, joints, 1);                            /* 1 sample */
nerl_client_close(&c, 1);                                       /* 1 = end of stream */
```

### In-process plugins

For zero-copy capture, implement the C ABI of `src_cpp/source/sdk/nerlnet_sensor.h` (create, get_info, start, read, stop, destroy) and export `nerl_sensor_entry()`. Start from `src_cpp/source/examples/example_sensor_plugin.c`, a simulated robot arm built as `libnerl_sensor_example.so`:

```json
"args": "driver=plugin;path=/home/me/NErlNet/build/release/libnerl_sensor_example.so;joints=6;rate_hz=50"
```

`path` is passed to `dlopen` as is: give the absolute path on the device that runs the source (`~` and environment variables are not expanded).

### Any language: the NRLS frame

A 16-byte little-endian header followed by the row-major payload:

| Field | Size | Value |
|---|---|---|
| magic | 4 bytes | `"NRLS"` |
| version | 1 byte | `1` |
| dtype | 1 byte | `0` f32, `1` f64, `2` i32, `3` i16, `4` u8 |
| flags | 2 bytes | bit 0 = end of stream |
| num_samples | u32 | samples in this frame |
| sample_size | u32 | values per sample |

TCP: concatenated frames. UDP: one frame per datagram. HTTP: frames in the POST body. Frames whose sample size differs from the source's are rejected and counted (`frames_rejected`).

## Wire precision: quantized streams

Sensors usually produce float32; the source can transmit a more compact type, chosen per phase with `nerltensorType`: `float16` or `bfloat16` halve the bytes, `uint8` / `int8` quarter them. Workers adapt with `model_dtype` and `input_scale` (see [Workers](Generic-Worker#precision-and-quantized-batches)). The trade-offs are explained in [Quantization and Wire Precision](Quantization-and-Wire-Precision).

| Type | Bytes per value | Typical use |
|---|---|---|
| `float` | 4 | default |
| `float16` | 2 | sensor data quantized from float32 |
| `bfloat16` | 2 | wide range, low precision |
| `uint8`, `int8` | 1 | images, quantized sensors (with `input_scale`) |
| `double`, `int32`, `int16` | 8, 4, 2 | legacy |

## Flow control

By default a source sends at its frequency regardless of how fast workers consume. With `nerlnetSettings.flowControl.enabled: true`, clients return credits to sources: a source may send `initialCredits` batches per worker before it needs credit, and gets `creditBatch` credits back for every `creditBatch` batches consumed. A CSV source without credit waits up to `creditWaitMs` and then sends anyway (`credit_timeouts`); a live stream drops the batch (`batches_dropped_no_credit`), keeping the data fresh.

## Source statistics

Each source reports, per phase: messages and bytes sent and received, `batches_sent` and `actual_frequency` (batches per second achieved). Live-source drivers also keep counters (`samples_received`, `samples_dropped`, `frames_rejected`) readable with `sourceNIF:source_info_nif/1`. Read the source statistics with `stats.get_communication_stats_sources()` and `stats.get_actual_frequencies_of_sources()`; see [Statistics and Results](Statistics-and-Results).

## Testing

```bash
./tests/NerlnetSourceNifTest.sh      # native C++, Erlang (in the VM) and Python SDK tests
```

## See also

- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): source keys, phases, partitioning
- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge): where to place sources and workers
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation#sourcenif-csv-and-sensors): the `sourceNIF` API
- [Source and Sensor API README](https://github.com/leondavi/NErlNet/blob/master/src_cpp/source/README.md)
