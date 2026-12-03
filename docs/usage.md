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

Expected outcome: a dataset of samples with 4–12 vertices each, padded to a uniform shape.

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

| Option | Description |
| :--- | :--- |
| `1` — Streamlit Web Dashboard | Browser-based UI: dataset generation and CSV import, training curves, and an interactive 3D Plotly visualization |
| `2` — Terminal UI (TUI) | Full-screen terminal app: menus, forms, live training progress, and JSON/Markdown export |

The TUI asks on first launch whether you want Nerd Font icons or plain ASCII art (auto-detected on Linux terminals).

See also: [Getting started](getting-started.md) for installation and first launch.
