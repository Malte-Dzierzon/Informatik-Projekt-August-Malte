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

```mermaid
flowchart TD
    Flags[Parse flags and env] --> Env{AUTO_SETUP_MODE set?}
    Env -->|Yes| Use[Use cli or web from env]
    Env -->|No| Ask{Flag or Termux or TTY?}
    Ask --> TUI[Install CLI deps, run TUI]
    Ask --> Web[Install full deps, run Streamlit]
    Use -->|cli| TUI
    Use -->|web| Web
```

The decision reads top-down: explicit environment wins, then explicit flags (`--cli` for the terminal UI, `--streamlit` for the dashboard, `run.py:648-651`), then Termux auto-detection forces the TUI (`run.py:664-665`), and finally an interactive prompt (`choose_launch_mode`, `run.py:564`) or the Streamlit default for non-TTY runs such as CI (`--no-prompt`). The CLI path installs everything except `CLI_EXCLUDE` (`run.py:144`) and runs `app_tui.main.main()` (`run.py:623-624`); the web path installs `REQUIRED_PACKAGES` (`run.py:134-141`) and runs `python -m streamlit run app.py` (`run.py:607`). The choice is remembered via `AUTO_SETUP_MODE` so a venv relaunch does not prompt twice.

## Environment variables

| Variable | Values | Effect |
| --- | --- | --- |
| `AUTO_SETUP_MODE` | `cli` \| `web` | Force TUI (`cli`) or Streamlit (`web`) without prompting. The launcher also sets it after an interactive choice so a venv relaunch does not prompt again. |
| `RUN_NO_ICONS` | `1` | Use plain ASCII instead of Nerd Font icons (`run.py:81`). |

## TUI overview

On first run the TUI shows a welcome banner and a Nerd Font prompt (`app_tui/config.py:72-112`): icons (`▲ ◆ ▶ ✦ ⚙`) or ASCII fallbacks (`^ [M] > * >>`), with the default taken from terminal auto-detection. The answer is stored in `~/.config/pyramid-tui/config.json`.

Entry point (`app_tui/main.py:749-754`): load config, init theme from `use_nerd_font` / `use_color`, then run the app. At a high level the TUI offers menus (`MainMenuScreen`, `DataMenuScreen`, `TrainMenuScreen`, … in `app_tui/screens.py`), data-entry forms (generate dataset, import CSV, manual coordinate input, export), and screen navigation with back/menu actions.
