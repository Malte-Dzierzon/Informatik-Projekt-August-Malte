# Usage

This guide covers the common Pyramid Detection workflows: generating a dataset, training, testing, and moving data in and out.

## Contents

1. [Prerequisites](#prerequisites)
2. [Generate a dataset](#generate-a-dataset)
3. [Train the model](#train-the-model)
4. [Test a single vector](#test-a-single-vector)
5. [Import from CSV](#import-from-csv)
6. [Export results](#export-results)
7. [TUI versus Streamlit](#tui-versus-streamlit)

## Prerequisites

Complete [Getting started](getting-started.md) first: the launcher (`python run.py`) is running and dependencies are installed.

## Generate a dataset

1. Open dataset generation in your interface (Streamlit dashboard or TUI menu).
2. Generate procedurally created 3D vertex data: pyramids versus noise.

Expected outcome: a dataset of samples with up to 12 vertices each, padded to a uniform shape. Pyramids always use 5 core points (`pyramid_generator.py:15`); the dashboard enforces a minimum of 5 (`app.py:273-281`), and random negatives use 3 to `max_vertices` points (`pyramid_generator.py:148`).

Failure note: if generation reports missing packages, restart via `python run.py` so the launcher reinstalls them.

## Train the model

1. Open training in your interface.
2. Train with the `TrainConfig` defaults (`nn.py`):

| Option | Default |
| :--- | :--- |
| `epochs` | `1000` |
| `learning_rate` | `0.1` |
| `val_split` | `0.2` |
| `seed` | `42` |

Expected outcome: training completes and weights plus normalization parameters are saved as JSON, so a later session can resume.

Two code paths produce the same result: `train_model` (`nn.py:155-186`) shuffles with `config.seed` and holds out `val_split` (falling back to training data when the split is empty), while the Streamlit dashboard (`app.py:483-499`) runs its own head-slice 80/20 loop with live progress updates instead of calling it. See [API reference](reference/api.md#train_model-nnpy155-186) for the shared core.

Failure note: if validation loss looks wrong, check that `val_split` was not set to `0` or `1`, which leaves one side of the split empty.

## Test a single vector

1. Enter one vertex vector in the test/predict form of your interface.
2. Submit it to the trained model.

Expected outcome: the model returns a binary prediction (pyramid or noise).

Failure note: if the prediction errors on shape, confirm the vector matches the trained input size, including padding.

## Import from CSV

1. Choose CSV import in your interface.
2. Select a CSV file with vertex data.

Expected outcome: the dataset loads and is ready for training or testing.

Failure note: if the import fails to parse, confirm the file uses the expected columns and numeric values before retrying.

## Export results

1. Choose export in your interface.
2. Save as JSON or Markdown.

Expected outcome: a JSON or Markdown file with the results is written to disk.

Failure note: if no file appears, check the working directory and write permissions of the folder the app runs in.

## TUI versus Streamlit

Both interfaces share the same `nn.py` core, so a model trained in one can be exported and loaded in the other.

```mermaid
flowchart TD
    CSV[CSV import] --> Prep[filter_and_prepare fit True]
    Prep --> Core[Shared nn.py core]
    Core --> S[Streamlit dashboard]
    Core --> T[Terminal UI]
```

Data enters through CSV import (`pd.read_csv` with header-None fallback, `app.py:321-345`) or the built-in generator, is normalized once via `filter_and_prepare` (`dynamic_input.py:165-172`), and then flows into the shared network core. From there the paths diverge: the Streamlit dashboard (`app.py`, session state with the `ui_max_vertices_pending` pattern, `app.py:55-82`) offers dataset generation, CSV import, training curves, and Plotly 3D views, while the terminal UI (`app_tui/`, 10 `Screen` states in `app_tui/state.py:15-25`, config in `app_tui/config.py:9-23`) offers menus, forms, live training progress, and JSON/Markdown export. See [architecture](architecture.md) for the data pipeline and [CLI reference](reference/cli.md) for launching either interface.

| Option | Description |
| :--- | :--- |
| `1` — Streamlit Web Dashboard | Browser-based UI: dataset generation and CSV import, training curves, and an interactive 3D Plotly visualization |
| `2` — Terminal UI (TUI) | Full-screen terminal app: menus, forms, live training progress, and JSON/Markdown export |

The TUI asks on first launch whether you want Nerd Font icons or plain ASCII art (auto-detected on Linux terminals).

See also: [Getting started](getting-started.md) for installation and first launch.
