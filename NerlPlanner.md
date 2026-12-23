# NerlPlanner (legacy)

**Summary:** NerlPlanner, the Python GUI that earlier Nerlnet versions used to create configuration files, is **deprecated** and replaced by [NerlDesigner](NerlDesigner), a native desktop app that designs clusters, worker models, connection maps and experiment flows with validation as you edit. This page explains what replaced each old tool, how to move your existing files over, and how to open the classic planner if you still need it for old files.

## What replaced what

| Old tool | Status | Use instead |
|---|---|---|
| NerlPlanner (`./NerlnetPlanner.sh`, Python GUI) | deprecated; the launcher now opens NerlDesigner | [NerlDesigner](NerlDesigner) |
| The Python NerlDesigner (web UI) | removed | [NerlDesigner](NerlDesigner) (native app, same name) |
| NerlMonitor | removed | [NerlWorld](NerlWorld) (Execution › Machines & network, Monitor) |
| OpenNN workers | removed | libtorch or ONNX Runtime workers; legacy OpenNN definitions are converted to libtorch, see [Workers (Generic Worker)](Generic-Worker) |

NerlDesigner covers everything NerlPlanner did:

| NerlPlanner feature | Where it is now |
|---|---|
| settings, main server and API server, devices, routers, sources, clients, workers | the Cluster inspector and the Configuration page |
| LAN scanner | device inspector › **Scan the LAN for hosts** |
| worker dialog, presets | Workers page (libtorch, ONNX Runtime, templates, legacy conversion) |
| connection map dialog and graph | the Cluster canvas (router links, layouts, DOT/SVG export) |
| experiment flow dialog | the Experiment page |
| import and export with prefix detection | File menu and drag-and-drop (prefix and content detection) |
| Jupyter launcher | the Run page (**Launch JupyterLab**), or `nerlnet jupyter` |

Files written by NerlDesigner are byte-compatible with NerlPlanner's output (`json.dumps(indent=4)`), and unknown keys are preserved.

## What the old commands do now

```bash
./NerlnetPlanner.sh [files...]     # prints a deprecation note and starts NerlDesigner with the files
nerlnet planner [files...]         # the same, through the nerlnet command
./NerlnetPlanner.sh --check        # checks the NerlDesigner prerequisites
```

Everything after `--` is passed to NerlDesigner unchanged.

## Migrate your files in five steps

1. **Open the folder in NerlDesigner:** `nerldesigner path/to/your/jsons` (or drop the folder on the window). A project uses one `dc_`, one `conn_` and one `exp_` file per folder, plus every `worker_` file. Use File › **Import JSON files…** for files kept elsewhere.
2. **Convert legacy workers.** Workers in the old OpenNN format load with a *legacy* badge on the Workers page. Select one and press **Convert to torch**; the layer sizes, types and activations become a libtorch layer-spec model that you can edit in the layer designer.
3. **Convert legacy federated settings.** If the project uses the old distributed-system types for federated learning, the Cluster toolbar shows **Convert legacy FL → collaborations**. Press it to get a `collaborations` section, which you edit in the collaboration inspector on the canvas. See [Federated Learning Explained](Federated-Learning-Explained).
4. **Fix what validation reports.** Open the Validation page (`Cmd+6`, Ctrl on Linux); click each message to jump to the element. Checks cover IP addresses and placeholders, port conflicts, names, links, phases and the CSV file.
5. **Save** (`Cmd+S`) and press **Run in NerlWorld** to run the experiment.

Also check the dataset path: Nerlnet 1.7 keeps datasets in `~/.cache/nerlnet/data` (`$NERLNET_DATA_DIR`) and accepts `~`, `$NERLNET_DATA_DIR` and paths relative to the experiment file in `csvFilePath`; the old `/tmp/nerlnet/data/...` prefix is still mapped. See [Network and Experiment Configuration JSON Files](Network-and-Experiment-Configuration-Json-Files).

## Running the classic planner (legacy OpenNN-format files only)

`--classic` still runs the old planner from `src_py/nerlPlanner`. It reads and writes only the legacy OpenNN format; use NerlDesigner for 1.7 files (libtorch and ONNX workers, `train_params`, collaborations, transport settings).

```bash
./NerlnetPlanner.sh --classic             # run the classic planner
./NerlnetPlanner.sh --classic --check     # check graphviz, tkinter and python
./NerlnetPlanner.sh --classic --reinstall # re-create its virtual environment
```

It needs Graphviz (`dot`) and a Python built with tkinter (the GUI uses FreeSimpleGUI). Its virtual environment lives in `~/.cache/nerlnet/nerlplanner-venv` (change it with `--venv-path <dir>` or `NERLPLANNER_VENV_PATH`).

## See also

- [NerlDesigner](NerlDesigner) — the complete guide to the replacement.
- [NerlWorld](NerlWorld) — running and monitoring, the replacement for NerlMonitor.
- [Workers (Generic Worker)](Generic-Worker) — libtorch and ONNX Runtime workers, and legacy conversion.
- [Installation and Setup](Installation-and-Setup) — installing the desktop apps.
- [Examples](Examples) — ready-made 1.7 projects to start from instead of old files.
