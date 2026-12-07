# Configuration

All tunable values and where they live. Defaults are taken from code; anything
not found in code is marked unknown.

## TrainConfig (`nn.py:16-20`)

| Field | Type | Default | Meaning |
|---|---|---|---|
| `epochs` | int | `1000` | Full-batch gradient steps per `train()` call |
| `learning_rate` | float | `0.1` | Step size in `train_step` |
| `val_split` | float | `0.2` | Fraction of samples held out for validation |
| `seed` | int | `42` | Seed for shuffle + weight init |

## Data pipeline

| Setting | Location | Default |
|---|---|---|
| `max_vertices` | `DynamicInputHandler` (`dynamic_input.py:27`) | `12` |
| `coordinates_per_vertex` | `DynamicInputHandler` (`dynamic_input.py:27`) | `3` |
| `PyramidGenerator` seed | session default (`app.py:56`, `app_tui/state.py:48`) | `42` |

Geometry block length is `max_vertices * coordinates_per_vertex`
(`dynamic_input.py:82`); do not hardcode it. Extra-feature count (4) and core
point count (5) are defined by the generator, see [architecture](architecture.md).

## TUI config (`app_tui/config.py:10-23`)

File: `~/.config/pyramid-tui/config.json`.

| Field | Type | Default |
|---|---|---|
| `use_nerd_font` | bool \| None | `None` (auto-detect) |
| `use_color` | bool \| None | `None` (auto-detect) |
| `language` | str | `"en"` |
| `terminal_width` | int | `0` (auto) |
| `show_tooltips` | bool | `true` |
| `compact_mode` | bool | `false` |
| `last_version` | str | `""` (set to `"1.0.0"` after first run) |

Unknown fields in the JSON file are ignored on load.

## Environment variables (`run.py`)

| Variable | Effect |
|---|---|
| `RUN_NO_ICONS=1` | Force ASCII fallback instead of Nerd Font icons (`run.py:81`) |
| `AUTO_SETUP_MODE` | `cli` or `web`; set from CLI flags or auto-detect, remembered across venv relaunch so the launcher does not prompt twice (`run.py:655-672`) |

CLI flags that feed `AUTO_SETUP_MODE` (`run.py:648-651`):
`--cli` (TUI), `--streamlit` (dashboard), `--no-prompt` (skip prompt, CI).
