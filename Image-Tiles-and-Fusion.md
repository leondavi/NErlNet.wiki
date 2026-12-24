# Image Tiles and Fusion

Say you have four small boards next to one camera. Each image is too much for any single board to learn from comfortably. What if you cut every image into four tiles, let each board learn from one tile, and combine their answers? This page explains that idea, how Nerlnet does it, and how to try it on your own computer.

It is for you if you work with images on edge devices, or if you are curious how several weak models can see more together than any one of them alone. You do not need to know federated learning to follow it.

**New in 1.7.2.** A fusion collaboration takes a `tiles` section, the source cuts the tiles for you, and the fused prediction is reported like any other worker's.

**What you will learn**

- How images travel through Nerlnet
- What tiles and fusion are, and why they help on the edge
- How to declare a tiled fusion collaboration
- How to read the results, and what to expect
- How the older offline tiles setup relates to the new one

---

## First, how an image travels

Nerlnet sends data in batches, one sample per row. An image sample is simply all its pixels in one row, in **CHW order**: channel 0 row by row, then channel 1, and so on, followed by the labels when training.

```
row = [ c0: y0 x0..xW-1, y1 ..., yH-1 | c1: ... | ... | label_0 ... label_L-1 ]
```

The worker turns each row back into an image before the forward pass, using the training parameter `input_tensor_shape` (batch first). A model for grey 28x28 images with batches of 50 takes `"input_tensor_shape": [50, 1, 28, 28]` and `"labels_shape": [50, 10]`. Both libtorch and ONNX Runtime workers do this.

If you prepare a CSV yourself, flatten each `(C, H, W)` image with `image.reshape(-1)`. Camera sources send CHW by default. [Sensors and Data Sources](Sensors-and-Data-Sources) lists the layout of every source.

## The idea: one image, several workers

Think of four friends looking at a photo through four small windows, one quadrant each. None of them sees the whole picture, but if each says what they think it is and you combine their opinions, the group usually gets it right.

That is a tiled **fusion** collaboration:

1. The **source** cuts every image into a grid of tiles and sends each **member** worker only its tile.
2. Each member is a small model on a small input, so a weak edge device can run it, and the network carries a fraction of the image to each device.
3. At prediction time the **fuser** combines the members' predictions of the same batch into one **fused prediction**, which in effect sees the whole image.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/image-tiles-and-fusion-1-dark.png">
  <img src="images/figures/image-tiles-and-fusion-1-light.png" alt="The source cuts every image into four tiles and sends tile 0 to tile_0, tile 1 to tile_1, tile 2 to tile_2 and tile 3 to tile_3; the members' predictions of the same batch go to the fuser, which reports the fused prediction.">
</picture>

*A tiled fusion collaboration: each member sees one tile, the fuser sees them all.*

The source cuts tiles for every sending policy (broadcast, round robin, random) and for CSV as well as live camera or sensor sources. Workers outside the collaboration keep receiving whole images.

## Try it: four tiles of a synthetic image

The [tiles_fusion_synthetic example](https://github.com/leondavi/NErlNet/tree/master/examples/tiles_fusion_synthetic) runs on one machine with libtorch workers. Its images are 1x16x16 noise with one bright blob; the class (0 to 3) is the quadrant that holds the blob. The `quadrantTiles` collaboration cuts each image into a 2x2 grid of 8x8 tiles, so each member sees exactly one quadrant.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-tiles-fusion-synthetic.webp" width="900" alt="NerlDesigner showing the tiles example: source_1, router_1, client_1 and client_2, and the quadrantTiles fusion collaboration drawn as a violet hull around tile_0 to tile_3 and the fuser"></p>

*The example in NerlDesigner: the violet hull is the quadrantTiles collaboration, with the four tile members and the fuser.*

1. Start Nerlnet on your machine:

   ```bash
   nerlnet run daemon start --device-ip 127.0.0.1
   ```

   **What you'll see:** `nerlnet run daemon status` reports that Nerlnet is running.

2. Run the example script from the checkout, with the Nerlnet Python environment (the script uses the Python API). It generates the dataset the first time, trains the four members, predicts and checks the result:

   ```bash
   ~/.local/lib/nerlnet/venv/bin/python examples/tiles_fusion_synthetic/run_tiles_fusion.py --check
   ```

   **What you'll see:** an accuracy for every worker, and the check passes. In the documented run on one device (5000 training and 1000 prediction samples):

   | Worker | Sees | Accuracy |
   |---|---|---|
   | tile_0 | rows 0-7, columns 0-7 | 0.505 |
   | tile_1 | rows 0-7, columns 8-15 | 0.481 |
   | tile_2 | rows 8-15, columns 0-7 | 0.487 |
   | tile_3 | rows 8-15, columns 8-15 | 0.481 |
   | fuser | the whole image (fused) | 1.000 |

3. Stop Nerlnet when you are done: `nerlnet run daemon stop`.

Why about half for each member? A member that sees the blob in its quadrant knows the answer; otherwise it can only guess among the three other quadrants. Together, exactly one member sees the blob every time, and the fused prediction gets every sample right.

`--check` fails unless every member and the fuser predicted every batch, the fuser's prediction of each batch equals the mean of the members' predictions, and the fuser classifies at least 90% of the samples and beats the best member.

**If something looks off:**

- *`ModuleNotFoundError` (for example `pandas` or `apiServer`)* usually means the script ran with a Python that is not the Nerlnet environment. Use the command above, or run it from a `nerlnet jupyter` terminal.
- *The script cannot reach the device* usually means Nerlnet is not running, or was started with another address. Start it with `--device-ip 127.0.0.1`, as in step 1.
- *Members near 0.25 instead of 0.5* means they are guessing. Check that the build has libtorch workers (`nerlnet build --infra torch` or `all`) and look at the training loss: it should fall.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/figures/image-tiles-and-fusion-2-dark.png">
  <img src="images/figures/image-tiles-and-fusion-2-light.png" alt="A 16 by 16 image with a bright blob in the top-right quadrant is cut into four tiles; tile_1 is confident about class 1, tile_0, tile_2 and tile_3 are unsure, and the fuser's average picks class 1.">
</picture>

*Four partial views, one confident answer.*

## Declaring tiles

`tiles` is an optional key of a `fusion` collaboration in the distributed config. This is the collaboration of the example:

```json
"collaborations": [{
  "name": "quadrantTiles",
  "paradigm": "fusion",
  "roles": { "members": ["tile_0", "tile_1", "tile_2", "tile_3"], "fuser": ["fuser"] },
  "strategy": { "name": "sum_prob" },
  "tiles": { "image": "1x16x16", "grid": "2x2", "overlap": 0 }
}]
```

The four fields, and what each one changes:

| Field | Values | Meaning |
|---|---|---|
| `image` | `"CxHxW"`, `"HxW"` (C = 1) or a list | The size of one sample's image: the first C·H·W values of every row. |
| `grid` | `"RowsxCols"` or a list | How many rows and columns of tiles. |
| `overlap` | integer >= 0, default 0 | Pixels shared by neighbouring tiles, so a member also sees a little context across the border. |
| `assignment` | `{member: tile index}`, optional | Which tile each member takes. By default member *i* of `roles.members` takes tile *i*. Several members may share a tile, for redundancy. |

Then give every member a model whose input is one tile. In the example all workers share one small CNN with `"input_tensor_shape": [50, 1, 8, 8]` and `"labels_shape": [50, 4]`. The fuser holds a model too (the same one is fine) but never trains.

You do not have to write this by hand. In NerlDesigner, the FL wizard's **Image tiles · fusion** recipe builds a tiled cluster like the example (one shared source, four 8x8 members, a fuser). Select any fusion collaboration and its inspector shows an **Image tiles** group with a live preview: the tiles drawn over the image with each member's name on its tile, the tile size, the `input_tensor_shape` each member needs, and any validation message. See [NerlDesigner](NerlDesigner#generate-a-federated-cluster-with-the-fl-wizard).

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-wizard.webp" width="900" alt="NerlDesigner FL wizard on its first step: recipe cards FedAvg 4 clients, FedAdam non-IID, Robust median, DP-FedAvg, Hierarchical edge to cloud, Gossip ring, Image tiles fusion and Fusion ensemble"></p>

*The FL wizard's recipes; **Image tiles · fusion** builds a tiled cluster in one click.*

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/nd-tiles-fusion.webp" width="900" alt="NerlDesigner collaboration inspector for quadrantTiles: paradigm Fusion, members tile_0 to tile_3, fuser, soft voting, round settings, and the Image tiles group at the bottom"></p>

*Select the collaboration to edit it; the **Image tiles** group sits at the bottom of the inspector, with the live preview of the grid.*

### How the tiles are cut

All tiles have the same size, so all members can share one model. Tiles are spread evenly so that together they cover every pixel, and they are numbered row by row (`index = row · Cols + col`). A few examples:

| Image | Grid | Overlap | Tiles |
|---|---|---|---|
| 28x28 | 2x2 | 0 | four 14x14 tiles |
| 28x28 | 3x1 (3 rows) | 0 | three 10x28 strips starting at rows 0, 9 and 18 |
| 16x16 | 2x2 | 2 | four 9x9 tiles starting at 0 and 7 |

A tile keeps the CHW order, so a member model takes `"input_tensor_shape": [batch, C, TH, TW]`.

<details>
<summary><b>The exact geometry</b></summary>

Tile height `TH = ceil((H + (Rows − 1)·overlap) / Rows)` (tile width `TW` likewise). Tile row *r* starts at `round_half_up(r·(H − TH) / (Rows − 1))`, and columns follow the same rule. The Erlang runtime and the Python validator share golden test vectors for this geometry.

</details>

### Validation

The main server on every device, and the API server before deploying, check the `tiles` section. These are errors: unknown keys, non-positive sizes, a grid larger than the image, an overlap without several tiles, a member count that differs from the number of tiles (without `assignment`), assignment indices out of range or naming non-members, and `tiles` in a paradigm other than `fusion`. A member whose `input_tensor_shape` does not match its tile is a warning.

From Python, `ApiServer.validate_jsons(dc, conn)` (run by `initialization()`) reports them together with the other checks.

## Reading the results

The fuser is reported like any other worker. `Stats.get_confusion_matrices()`, `get_accuracy_per_worker()` and `get_model_performence_stats()` list the members (each on its own tile) and the fuser (the fused prediction) side by side. NerlWorld's Prediction tab does the same, with each member's tile and a **fused** badge on the fuser, so the comparison you care about is one table.

How the fuser combines predictions depends on the strategy:

- `sum_prob` averages the members' outputs element by element. Members that end with `log_softmax` (trained with `nll`, as in the example) output log probabilities, so their mean favours the class every tile finds plausible. Members that output probabilities give classic soft voting.
- `majority` takes a vote of each member's top class per sample.

A member prediction that arrives after its phase ended is discarded, so it never leaks into the next prediction phase.

## The older offline tiles setup

Before 1.7.2, tiled experiments set `distributedSystemType: "7"` and a shared `distributedSystemToken` on the workers of one image. These configurations keep working unchanged: the dataset is tiled offline (one source per tile, for example the 9x28 MNIST strips of [examples/tiles3_mnist_example](https://github.com/leondavi/NErlNet/tree/master/examples/tiles3_mnist_example)), the workers are plain workers grouped by token, and the Python API combines their predictions after the run with `experiment_flow.generate_stats_tiles()`:

- `StatsTiles.get_confusion_matrices_tiles()`: hard voting. Per class (one versus rest), a sample counts as that class when a strict majority of the token's workers voted for it.
- `StatsTiles.get_confusion_matrices_tiles_new()`: soft voting, the class with the largest summed prediction.

Both take `source_groups` and `threshold`.

1.7.2 also fixed these offline statistics: samples are no longer counted twice when a token has several streams, descriptive source names are grouped correctly (`source_groups={source: stream}` sets the grouping explicitly), batches after a missing one are kept, and a single token can be plotted.

To move a legacy configuration to the runtime path, declare a tiled fusion collaboration with one source of whole images and a fuser worker, instead of the offline tiled dataset. NerlDesigner does most of this for you: open the project and use **Convert legacy tiles → fusion with tiles** in the Cluster toolbar; it creates the fusion collaborations and a fuser worker, and a `tiles` section when the tile shape is known. You still switch the data to one source of whole images yourself.

<p align="center"><img src="https://raw.githubusercontent.com/leondavi/NErlNet/master/website/assets/shots/ex-tiles3-mnist.webp" width="900" alt="NerlDesigner showing the 13-device legacy tiles example with the Convert legacy tiles to fusion with tiles action in the Cluster toolbar"></p>

*The legacy MNIST tiles example in NerlDesigner, with **Convert legacy tiles → fusion with tiles** in the toolbar.*

## Good to know

- The source cuts tiles from rows that hold the whole image. If a row is shorter than C·H·W, the source does not send that batch to the member and logs the error.
- On the wire, image batches stay matrices of one row per sample; the image shape lives in the models' `input_tensor_shape` and in `tiles.image`.
- One image size per collaboration; tiles are rectangular and of equal size.
- Multi-label (multi-hot) targets are scored as single label (the top class).

## Next steps

- [Models Collaborating on the Edge](Models-Collaborating-on-the-Edge): fusion among the other ways models cooperate
- [Configuration Files](Network-and-Experiment-Configuration-Json-Files): the collaboration section key by key
- [Statistics and Results](Statistics-and-Results): accuracy, confusion matrices and the fuser in the results
- [Examples](Examples): every bundled example
- [docs/ImageTiles.md](https://github.com/leondavi/NErlNet/blob/master/docs/ImageTiles.md): the reference guide
