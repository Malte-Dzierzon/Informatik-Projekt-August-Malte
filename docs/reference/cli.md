# CLI reference

Launcher: `run.py`. Starts the terminal UI (TUI) or the Streamlit dashboard.

## Usage

```bash
python run.py [--cli|--streamlit|--no-prompt]
```

| Flag | Effect |
| --- | --- |
| `--cli` | Start the terminal UI (TUI). |
| `--streamlit` | Start the Streamlit dashboard. |
| `--no-prompt` | Skip interactive selection (useful for CI); defaults to Streamlit mode. |

Mode resolution order (`run.py:655-672`): `AUTO_SETUP_MODE=cli|web` wins over flags; then `--cli` / `--streamlit`; on Android/Termux the TUI is selected; otherwise an interactive prompt is shown when stdin is a TTY.

## Environment variables

| Variable | Values | Effect |
| --- | --- | --- |
| `AUTO_SETUP_MODE` | `cli` \| `web` | Force TUI (`cli`) or Streamlit (`web`) without prompting. The launcher also sets it after an interactive choice so a venv relaunch does not prompt again. |
| `RUN_NO_ICONS` | `1` | Use plain ASCII instead of Nerd Font icons (`run.py:8-9`). |

## TUI overview

On first run the TUI shows a welcome banner and a Nerd Font prompt (`app_tui/config.py:72-112`): icons (`▲ ◆ ▶ ✦ ⚙`) or ASCII fallbacks (`^ [M] > * >>`), with the default taken from terminal auto-detection. The answer is stored in `~/.config/pyramid-tui/config.json`.

Entry point (`app_tui/main.py:749-754`): load config, init theme from `use_nerd_font` / `use_color`, then run the app. At a high level the TUI offers menus (`MainMenuScreen`, `DataMenuScreen`, `TrainMenuScreen`, … in `app_tui/screens.py`), data-entry forms (generate dataset, import CSV, manual coordinate input, export), and screen navigation with back/menu actions.
