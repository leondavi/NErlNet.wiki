# Sensors and Data Sources

You have data, and you want your workers to learn from it. Maybe it is a CSV file on your laptop. Maybe it is a camera on a Raspberry Pi, or a robot arm that reports its joints fifty times a second. This page shows you how that data gets into a Nerlnet cluster, and how to choose which worker sees what.

In Nerlnet, data always enters through a **source** (see the [Glossary](Glossary)). A source turns data into batches, packs each batch as a NerlTensor (Nerlnet's compact tensor format), and streams the batches at a steady rate to the workers that should learn from them.

The data can be a piece of a CSV dataset that the API endpoint ships to the source, a synthetic test stream, or a **live sensor**: a camera, a robot, an IMU, a simulator, or any program that pushes samples over TCP, UDP, HTTP or an in-process plugin.

**What you will learn**

- The three source types, and how a source shares batches between workers
- How a CSV dataset travels from your disk to the workers
- How to connect a live sensor, from Python, C or any language
- How images reach image models, and how a source cuts image tiles
- How rates, epochs, flow control and wire precision fit together

---

## Sources at a glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/sensors-and-data-sources-1-dark.png">
  <img src="images/figures/sensors-and-data-sources-1-light.png" alt="A CSV piece from the ApiServer, or NRLS frames from a camera, robot or program through a sensor driver and a bounded buffer, become batches in the source, which sends them by its policy through the routers to the clients and workers.">
</picture>

*Two ways in: a CSV piece shipped by the API endpoint, or a live stream through a sensor driver. Either way the source turns it into batches and sends them on.*

A source is declared in the DC file, like this:

```json
"sources": [
  { "name": "source_1", "port": "8087", "frequency": "100", "policy": "1", "epochs": "1", "type": "0" }
]
```

For most experiments you only choose three things: how fast to send (`frequency`), who gets each batch (`policy`), and where the data comes from (`type`).

| Key | Values | Meaning |
|---|---|---|
| `frequency` | batches per second | Sending rate. The rate actually achieved is reported as `actual_frequency`. |
| `policy` | `0` casting, `1` round robin, `2` random | Which target worker gets each batch (below). |
| `epochs` | integer >= 0 | How many times a CSV source repeats its data in a training phase. Prediction phases always send one epoch. |
| `type` | `0` csv, `1` camDummy, `2` sensor | Where the data comes from (below). |
| `args` | `key=value;key=value` | The driver of a sensor source. |

## Source types

The `type` says where the data comes from:

| `type` | Name | Data |
|---|---|---|
| `"0"` | csv | The source's piece of the experiment CSV, shipped by the API endpoint before each phase (default). |
| `"1"` | camDummy | A synthetic stream (test signals, a camera stand-in), driver `synthetic`. |
| `"2"` | sensor | A live stream from the driver chosen in `args` (default driver `push`). |

## Sending policies: who gets each batch

A source usually feeds several workers. Its `policy` decides which of them gets each batch:

| `policy` | Name | Behaviour | Use it when |
|---|---|---|---|
| `"0"` | casting | Every batch goes to every target worker. | Several workers must see the same data, for example to compare models, or for prediction fusion. |
| `"1"` | round robin | Each batch goes to the next target worker in turn. | You want to split one stream between workers. |
| `"2"` | random | Each batch goes to one target worker picked at random. | You want an uneven, randomised split. |

The target workers are set per phase in the experiment flow (`sourcePieces[].workers`), so one source can feed different workers in training and in prediction.

A small example from the single-machine example: `source_1` uses round robin over `worker_1` and `worker_2`, so the two workers learn from different halves of the stream. `source_2` uses casting to `worker_3` and `worker_4`, so both receive identical batches.

## CSV sources: one batch's journey

This is the most common case. Your dataset is a CSV file, and the API endpoint hands each source its share. Here is what happens to one batch, from your disk to a worker:

1. **Split.** `ApiServer.initialization()` reads the experiment flow and cuts the dataset into one piece per source and phase: `numOfBatches x batchSize` rows starting at `startingSample`. With a `partitioning` method (`iid`, `dirichlet`, `shards`) it instead makes a non-IID split of the phase rows between its sources. See [Configuration Files](Network-and-Experiment-Configuration-Json-Files#partitioning).
2. **Ship.** Before each phase, the `ApiServer` sends each piece (compressed) through the main server to its source.
3. **Parse.** The source's native code parses the piece into batches of the wire type (`nerltensorType`). CRLF line endings, scientific notation and header rows are all handled.
4. **Cast.** When the main server says `startCasting`, the source streams its batches at `frequency`, following its policy, repeating them `epochs` times in training. When it has sent everything, it reports `sourceDone` to the main server.

The experiment-flow entry for that source looks like this:

```json
{ "sourceName": "source_1", "startingSample": "0", "numOfBatches": "120", "workers": "worker_1,worker_2", "nerltensorType": "float" }
```

**What you'll see:** after the phase, the communication statistics list `batches_sent` and `actual_frequency` for each source, and each target worker's loss curve shows one point per batch it trained on.

## Live sensor sources

A live source (type `"2"`) streams data as it is produced, instead of replaying a file. You pick a **driver** (the piece of code that receives the data) in `args`:

```json
{ "name": "source_1", "port": "8085", "frequency": "30", "policy": "1", "epochs": "1",
  "type": "2", "args": "driver=tcp;port=5555;shape=3x64x64" }
```

The source still appears in the phases of the experiment flow. There, `numOfBatches` is the number of batches streamed in that phase (`0` means until the phase is stopped or the stream ends), `workers` the targets, and `nerltensorType` the wire type. The CSV piece is ignored for live sources.

A **sample** is a flat vector of `shape` values: the features, followed by the labels when training. `shape=3x64x64` and `sample_size=12288` mean the same thing (up to 3 dimensions).

### Choosing a driver

The quickest choices:

- **Your own program on another machine:** `tcp` (it connects to the source) or `push` (it posts over HTTP, no extra port, friendly to firewalls).
- **A camera:** `camera`, or the Python camera adapter below.
- **Just testing:** `synthetic`.

<details>
<summary><b>Reference: every driver and its arguments</b></summary>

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

</details>

### Streaming from Python

Say your robot is controlled from a Python script. The `nerlSensors` package (`src_py/nerlSensors`) sends its readings to a `tcp` or `udp` source in a few lines:

```python
from nerlSensors import SensorStream

# source args: driver=tcp;port=5555;shape=6
with SensorStream("192.168.1.21", 5555, sample_shape=(6,)) as stream:
    while robot.running:
        stream.send(robot.read_joints())       # one sample, or an (N, 6) numpy array
```

There are also ready-made adapters you can run from a shell:

```bash
python3 -m nerlSensors synthetic --url tcp://192.168.1.21:5555 --shape 5 --rate 50
python3 -m nerlSensors camera    --url tcp://192.168.1.21:5555 --width 64 --height 64 --gray --fps 15
python3 -m nerlSensors replay    --url udp://192.168.1.21:5556 --csv telemetry.csv --rate 100
python3 -m nerlSensors.examples.ros2_bridge   --url tcp://192.168.1.21:5555 --topic /joint_states --type joint_states
python3 -m nerlSensors.examples.serial_sensor --url tcp://192.168.1.21:5555 --port /dev/ttyUSB0
```

`http://<host>:<source port>` URLs use the `push` driver.

### Streaming from C or C++

For robot controllers and embedded Linux there is a header-only client (`src_cpp/source/sdk/nerlnet_sensor_client.h`):

```c
#include "nerlnet_sensor_client.h"
nerl_client c;
nerl_client_open(&c, "192.168.1.21", 5555, NERL_CLIENT_TCP, 6);   /* 6 values per sample */
nerl_client_send_f32(&c, joints, 1);                            /* 1 sample */
nerl_client_close(&c, 1);                                       /* 1 = end of stream */
```

### In-process plugins

If you need zero-copy capture, write a plugin that runs inside the source. Implement the C ABI of `src_cpp/source/sdk/nerlnet_sensor.h` (create, get_info, start, read, stop, destroy) and export `nerl_sensor_entry()`. Start from `src_cpp/source/examples/example_sensor_plugin.c`, a simulated robot arm built as `libnerl_sensor_example.so`:

```json
"args": "driver=plugin;path=/path/to/NErlNet/build/release/libnerl_sensor_example.so;joints=6;rate_hz=50"
```

`path` is passed to `dlopen` as it is: give the absolute path on the device that runs the source (`~` and environment variables are not expanded). This is the most powerful option, and also the one that takes the most care.

<details>
<summary><b>Any language: the NRLS frame format</b></summary>

If none of the above fits, any program can speak the frame format directly: a 16-byte little-endian header followed by the row-major payload.

| Field | Size | Value |
|---|---|---|
| magic | 4 bytes | `"NRLS"` |
| version | 1 byte | `1` |
| dtype | 1 byte | `0` f32, `1` f64, `2` i32, `3` i16, `4` u8 |
| flags | 2 bytes | bit 0 = end of stream |
| num_samples | u32 | samples in this frame |
| sample_size | u32 | values per sample |

TCP: concatenated frames. UDP: one frame per datagram. HTTP: frames in the POST body. Frames whose sample size differs from the source's are rejected and counted (`frames_rejected`).

</details>

## Images and image tiles

Image models get their input from ordinary rows: one image per row, its pixels in **CHW order** (all of channel 0 row by row, then channel 1, and so on), followed by the labels when training. The worker turns each row back into an image with its `input_tensor_shape` (see [Workers](Generic-Worker#image-models)).

Each kind of source delivers images like this:

| Source | Layout | Notes |
|---|---|---|
| CSV (`type` `"0"`) | as stored in the CSV | Flatten images in CHW order (`image.reshape(-1)` of a `(C, H, W)` array); `numOfFeatures` = C x H x W. |
| `camera` driver | CHW by default (`layout=chw`), `layout=hwc` for interleaved | `gray=1` for one channel, `normalize=1` scales to [0, 1]. |
| `python3 -m nerlSensors camera` | CHW | Same order as the camera driver. |
| `synthetic` driver, `pattern=image` | **HWC**, with `shape=HxWxC` | A moving-gradient camera stand-in. For a CNN with C > 1, expect interleaved channels. |
| Any program (`tcp`, `udp`, `push`, NRLS frames) | what the producer sends | Send CHW to feed NCHW models directly. |

**Tiles (new in 1.7.2).** Say one camera image is too big for one small device, but you have four. When a worker is a member of a fusion collaboration with a `tiles` section, the source sends that member only its tile of each image, already cut and still in CHW order. This works for every sending policy and for CSV and live sources alike. Workers outside the collaboration still receive whole images.

If a row is shorter than the declared image (C x H x W values), the source does not send that batch to the member, logs the error and counts it as a batch issue. The whole story is on [Image Tiles and Fusion](Image-Tiles-and-Fusion).

## Wire precision: sending fewer bytes

Sensors usually produce float32. The source can transmit a more compact type, chosen per phase with `nerltensorType`: `float16` or `bfloat16` halve the bytes, `uint8` / `int8` quarter them. Workers adapt with `model_dtype` and `input_scale` (see [Workers](Generic-Worker#precision-and-quantized-batches)). The trade-offs, and a measured run, are on [Quantization and Wire Precision](Quantization-and-Wire-Precision).

| Type | Bytes per value | Typical use |
|---|---|---|
| `float` | 4 | default |
| `float16` | 2 | sensor data quantized from float32 |
| `bfloat16` | 2 | wide range, low precision |
| `uint8`, `int8` | 1 | images, quantized sensors (with `input_scale`) |
| `double`, `int32`, `int16` | 8, 4, 2 | legacy |

## Flow control: when workers are slower than the source

By default a source sends at its frequency, however fast the workers consume. That is fine until a worker falls behind and batches pile up.

Flow control fixes that with **credits**, like numbered tickets. Turn it on with `nerlnetSettings.flowControl.enabled: true`. A source may send `initialCredits` batches per worker before it needs a ticket, and gets `creditBatch` credits back for every `creditBatch` batches consumed.

What happens when a source runs out of credit depends on the data:

- A CSV source waits up to `creditWaitMs` and then sends anyway (counted as `credit_timeouts`).
- A live stream drops the batch instead (`batches_dropped_no_credit`), so the workers keep seeing fresh data.

Flow control is optional and off by default.

## Source statistics

Each source reports, per phase: messages and bytes sent and received, `batches_sent`, and `actual_frequency` (batches per second achieved). Live-source drivers also keep counters (`samples_received`, `samples_dropped`, `frames_rejected`), readable with `sourceNIF:source_info_nif/1`.

From Python, read them with `stats.get_communication_stats_sources()` and `stats.get_actual_frequencies_of_sources()`. See [Statistics and Results](Statistics-and-Results).

## Testing

```bash
./tests/NerlnetSourceNifTest.sh      # native C++, Erlang (in the VM) and Python SDK tests
```

## If something looks off

- **A live source sends nothing.** Usually no producer is connected, or its frames are rejected. Check `frames_rejected`: every frame must have exactly the source's `shape` values per sample.
- **`actual_frequency` is far below `frequency`.** The source is waiting for credit (flow control), or its producer is slower than the requested rate.
- **A camera-fed CNN learns nothing.** Check the channel layout. The camera driver sends CHW by default; the synthetic `pattern=image` stream sends HWC.
- **A plugin fails to load.** `path` must be an absolute path on the device that runs the source.
- **A tile member received no batches.** The rows are probably shorter than the declared `tiles.image`; the source logs the error and counts a batch issue.

## Next steps

- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): source keys, phases, partitioning
- [Image Tiles and Fusion](Image-Tiles-and-Fusion): one image, several small models
- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge): where to place sources and workers
- [Nerlnet NIF Implementation](Nerlnet-NIF-Implementation#sourcenif-csv-and-sensors): the `sourceNIF` API
- [Source and Sensor API README](https://github.com/leondavi/NErlNet/blob/master/src_cpp/source/README.md)
