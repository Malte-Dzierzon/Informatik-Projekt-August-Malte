<div align="center">

# Pyramid Detection

**Pyramid detection · NumPy · Streamlit & TUI**

[![last-commit](https://img.shields.io/github/last-commit/Malte-Dzierzon/Informatik-Projekt-August-Malte?style=flat-square&color=16242d&labelColor=070e15)](https://github.com/Malte-Dzierzon/Informatik-Projekt-August-Malte)
![](https://img.shields.io/badge/python-3-3776AB?style=flat-square&logo=python&logoColor=ffffff&labelColor=070e15)
![](https://img.shields.io/badge/license-MIT-0e5433?style=flat-square&labelColor=070e15)

</div>

---

## Pyramid Detection stack

| Layer | Software |
|---|---|
| Web UI | [Streamlit](https://streamlit.io) dashboard (`app.py`) |
| Terminal UI | Fullscreen TUI (`app_tui/`) |
| Compute | [NumPy](https://numpy.org) MLP — no deep-learning framework, no GPU needed |
| Data | [pandas](https://pandas.pydata.org), [SciPy](https://scipy.org) |
| 3D visualization | [Plotly](https://plotly.com) |
| Launcher | `run.py` — dependency check plus venv bootstrap |
| Docs | [mdBook](https://rust-lang.github.io/mdBook/) over `docs/` |

---

## Quick start

One launcher checks dependencies and starts either interface.

```bash
git clone https://github.com/Malte-Dzierzon/Informatik-Projekt-August-Malte
cd Informatik-Projekt-August-Malte
python run.py
```

Special cases:

- Windows: use `py run.py` instead of `python run.py`.
- Termux/Android: install natives first (`pkg install python python-numpy python-scipy python-pandas`); the TUI starts automatically — [details](docs/troubleshooting.md#installation-fails-on-termux).
- PEP 668 systems (`externally-managed-environment`): work in a venv — [details](docs/troubleshooting.md#installation-fails-on-linux).

---

## Interfaces

<details>
<summary><b>Streamlit dashboard</b></summary>

- `app.py` — dataset generation, CSV import, training curves, interactive 3D Plotly view

</details>

<details>
<summary><b>Terminal UI</b></summary>

- `app_tui/` — fullscreen menus, forms, live training progress, JSON/Markdown export
- `app_tui/config.py` — first launch asks Nerd Font icons vs ASCII art (`RUN_NO_ICONS=1` forces ASCII)

</details>

<details>
<summary><b>Launch modes</b></summary>

- `run.py --cli` — start the terminal UI directly
- `run.py --streamlit` — start the Streamlit dashboard directly
- `run.py --no-prompt` — skip the mode prompt (CI); remembers the choice via `AUTO_SETUP_MODE`

</details>

---

## Core & configuration

<details>
<summary><b>Neural network</b></summary>

- `nn.py` — two-layer NumPy MLP (ReLU hidden, sigmoid output), full-batch MSE gradient descent, JSON save/load shared by both UIs

</details>

<details>
<summary><b>Data pipeline</b></summary>

- `pyramid_generator.py` — procedural samples: pyramids (4 base points plus apex) vs noise, rotated and translated
- `dynamic_input.py` — rotation-invariant pairwise-distance features plus min-max normalization to [0, 1]

</details>

<details>
<summary><b>Configuration</b></summary>

- `nn.py` — `TrainConfig`: epochs `1000`, learning rate `0.1`, val split `0.2`, seed `42`
- `run.py` — env `AUTO_SETUP_MODE=cli|web`, `RUN_NO_ICONS=1`
- `~/.config/pyramid-tui/config.json` — TUI preferences (font, color, language)
- Full tables: [configuration](docs/configuration.md)

</details>

---

## Documentation

Full guides in [`docs/`](docs/README.md): [getting started](docs/getting-started.md), [usage](docs/usage.md), [architecture](docs/architecture.md), [configuration](docs/configuration.md), [troubleshooting](docs/troubleshooting.md), [reference](docs/reference/README.md). Searchable HTML book: `mdbook build`, then `mdbook serve` (`book/` is gitignored).

---

## License

MIT
