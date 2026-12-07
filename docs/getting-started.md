# Getting started

This tutorial takes you from a fresh checkout to a first working run of Pyramid Detection v2.0.

## Contents

1. [Prerequisites](#prerequisites)
2. [Install and launch](#install-and-launch)
3. [First success](#first-success)

## Prerequisites

You need `python3` on Linux/macOS or `py` on Windows. The launcher checks dependencies and installs missing packages automatically (see [CLI reference](reference/cli.md)).

Required packages (`requirements.txt`):

- `numpy>=1.24`
- `scipy>=1.10`
- `pandas>=2.0`
- `plotly>=5.15`
- `streamlit>=1.28`
- `Pillow>=10.0`

For an isolated setup, create a virtual environment first:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows use `.venv\Scripts\activate` instead.

## Install and launch

1. Clone the repository and enter it:

```bash
git clone https://github.com/Malte-Dzierzon/Informatik-Projekt-August-Malte.git
cd Informatik-Projekt-August-Malte
```

Expected outcome: the project directory is checked out and current.

Failure note: if `python` is not recognized, use `python3` (Linux/macOS) or `py` (Windows).

2. Start the launcher:

```bash
python run.py
```

Expected outcome: `run.py` checks dependencies, installs missing packages, and shows the interface choice.

Failure note: on a headless or non-interactive shell there is no prompt, so the launcher defaults to Streamlit; pass `--cli` explicitly to force the terminal UI.

3. Pick an interface. Without flags the launcher asks:

```text
[1]  Streamlit Web Dashboard
[2]  Terminal UI (TUI)
```

Type `1` or `2` at the `Choice [1/2]:` prompt. To skip the prompt, use a flag directly:

```bash
python run.py --streamlit
python run.py --cli
python run.py --no-prompt
```

- `--cli` starts the terminal UI (TUI).
- `--streamlit` starts the Streamlit dashboard explicitly.
- `--no-prompt` skips interactive selection (useful for CI).

## First success

Choose `1` for the Streamlit Web Dashboard or `2` for the Terminal UI (TUI). Either choice is a complete first run: the selected interface starts with the shared `nn.py` core behind it.

Expected outcome: the Streamlit dashboard opens in the browser, or the full-screen terminal UI renders its menu.

Failure note: if the browser does not open for Streamlit, check the terminal output for the local URL and open it manually.

See also: [Usage](usage.md) for the next workflows once the app is running.
