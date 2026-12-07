# Troubleshooting

This page helps you diagnose and fix common setup and usage problems. Each entry follows a symptom → cause → fix pattern using only behavior verified in the code.

## Contents

1. [Installation fails on Linux with "externally-managed-environment"](#installation-fails-on-linux)
2. [Installation fails on Termux](#installation-fails-on-termux)
3. [Garbled text or missing colors on Windows](#garbled-text-or-missing-colors-on-windows)
4. [Streamlit warning about `ui_max_vertices`](#streamlit-warning-about-ui_max_vertices)
5. [Prediction without a model or normalization](#prediction-without-a-model-or-normalization)
6. [CSV import shape errors](#csv-import-shape-errors)

## Installation fails on Linux

**Symptom:** `pip install` aborts with `externally-managed-environment` (PEP 668).

**Cause:** The system Python is externally managed, so pip refuses a system-wide install. `run.py` is PEP 668 aware and tries `--break-system-packages`, `--user`, and a project virtual environment fallback (`run.py:13`, `run.py:457-482`).

**Fix:**

1. Let `run.py` handle it first — run `python run.py` and read its hints.
2. For an isolated setup, create and activate a virtual environment yourself (see [Getting started](getting-started.md#prerequisites)):
   ```bash
   python -m venv .venv && source .venv/bin/activate
   python run.py
   ```
3. Only if you understand the risk, install into system Python explicitly:
   ```bash
   pip install --break-system-packages <package>
   ```

## Installation fails on Termux

**Symptom:** Native packages (NumPy, SciPy, pandas) fail to build or install on Android/Termux.

**Cause:** Termux needs system libraries installed via `pkg` first, and pip needs `--no-build-isolation` for some packages (`run.py:15`, `run.py:440-443`).

**Fix:**

1. Install the native prerequisites (`run.py:237-238`, `run.py:520-521`):
   ```bash
   pkg install python python-pip clang
   pkg install python-numpy python-scipy python-pandas
   ```
2. Re-run the launcher:
   ```bash
   python run.py
   ```
3. If compilation still fails, install `clang` and `python-pip` via `pkg` first, then retry. `run.py` retries pip with `--no-build-isolation` automatically.

## Garbled text or missing colors on Windows

**Symptom:** Unicode glyphs show as boxes or `UnicodeEncodeError`; colors missing in CMD/PowerShell.

**Cause:** Windows terminals need explicit UTF-8 output and ANSI processing. `run.py` forces UTF-8 via `sys.stdout.reconfigure(encoding='utf-8')` and enables virtual-terminal processing via `SetConsoleMode` (`run.py:31-46`).

**Fix:**

1. Use Windows Terminal or a recent PowerShell instead of legacy `cmd.exe`.
2. If icons still break, force the ASCII fallback:
   ```bash
   set RUN_NO_ICONS=1 && python run.py
   ```
3. On Linux/macOS this fallback is automatic in consoles without Nerd Font support (`run.py:78-80`).

## Streamlit warning about `ui_max_vertices`

**Symptom:** Streamlit warns: "The widget with key ... was created with a default value but also had its value set via the Session State API."

**Cause:** `ui_max_vertices` is the key of an `st.number_input` widget. Pre-setting it via the Session State API conflicts with the widget default (`app.py:66-69`).

**Fix:** No action needed — the app already handles this correctly:

1. `ui_max_vertices` is deliberately not pre-set in `_DEFAULTS`.
2. CSV-detected vertex counts are applied through `ui_max_vertices_pending` *before* the widget is created (`app.py:76-82`).
3. If you see the warning after editing `app.py`, check that you did not assign `st.session_state.ui_max_vertices` after widget creation.

## Prediction without a model or normalization

**Symptom:** The dashboard shows "No model loaded. Please train or import a model first." or prediction fails.

**Cause:** Prediction needs a trained model and fitted normalization parameters (`app.py:565`, `app.py:589-590`).

**Fix:**

1. Train a model first, or import a previously exported JSON model.
2. Confirm normalization parameters exist — the app fits them from training data and reuses them at prediction time.
3. Never predict on raw coordinates without normalization; the model expects normalized features.

## CSV import shape errors

**Symptom:** CSV import is rejected or validation fails.

**Cause:** The handler expects a 2D array with at least 2 columns (features + label) and pads or validates geometry against `max_vertices` (`dynamic_input.py:53-55`, `dynamic_input.py:114-117`).

**Fix:**

1. Check the CSV has one row per sample and at least one feature column plus a label column.
2. Check the vertex count matches the `ui_max_vertices` setting (default 12, `app.py:57`).
3. Re-export a known-good CSV from the dashboard and compare its shape first.

## See also

- [Development](development.md) — contributor workflow and CI hint.
