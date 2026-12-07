# Development

This page describes how to set up a contributor environment and run the project headlessly. It is for contributors, not end users.

## Contents

1. [Prerequisites](#prerequisites)
2. [Repository layout](#repository-layout)
3. [Set up an isolated environment](#set-up-an-isolated-environment)
4. [Run without prompts (CI)](#run-without-prompts-ci)
5. [Shared-core rule](#shared-core-rule)
6. [Tests](#tests)

## Prerequisites

- Python 3 with `venv` and `pip` (`python3-venv`, `python3-pip` on Debian/Ubuntu).
- Git clone of the repository.
- No GPU or deep-learning framework needed; NumPy is the computational core (`requirements.txt`, `nn.py`).

## Repository layout

Verified from the project directory listing:

```text
app.py                # Streamlit web dashboard
nn.py                 # shared neural-network core (both UIs)
pyramid_generator.py  # procedural 3D data generation
dynamic_input.py      # feature engineering + normalization
run.py                # dependency check + launcher (web or TUI)
app_tui/              # terminal UI (main.py, config.py, screens.py, state.py, ...)
requirements.txt      # REQUIRED_PACKAGES dependency list
```

## Set up an isolated environment

Goal: a clean virtual environment with dependencies installed.

1. Create and activate the environment:
   ```bash
   python -m venv .venv && source .venv/bin/activate
   ```
   On Windows: `.venv\Scripts\activate`.
2. Launch through the dependency-checking runner:
   ```bash
   python run.py
   ```
3. Expected outcome: `run.py` verifies `REQUIRED_PACKAGES`, installs anything missing (with a `.venv` fallback on externally managed systems), and starts the selected interface.

## Run without prompts (CI)

Goal: start the app in a non-interactive environment without the launch-mode prompt.

1. Pass the `--no-prompt` flag (`run.py:651`):
   ```bash
   python run.py --no-prompt
   ```
2. Optionally preselect the interface with `--cli` or `--streamlit`; on Termux the TUI is selected automatically (`run.py:654-669`).
3. Expected outcome: the launcher skips `choose_launch_mode()` and starts directly (Streamlit dashboard by default, TUI with `--cli`).

## Shared-core rule

Both interfaces share the same neural-network core: a model trained in the web dashboard can be exported and loaded in the terminal UI and vice versa. Keep `nn.py` interface-agnostic — put Streamlit code in `app.py` and terminal code in `app_tui/`, never in `nn.py`.

## Tests

No test suite is checked into the repository (verified: no `tests/` directory and no `*test*.py` files). Verify changes by running the launcher and exercising both interfaces manually:

```bash
python run.py --cli
python run.py --streamlit
```

## See also

- [Troubleshooting](troubleshooting.md) — fix setup and import problems.
