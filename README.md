# py-plt-styler

**Consistent Matplotlib figures with a few lines of Python.**

`py-plt-styler` brings together reusable stylesheets, font settings, plot defaults,
and colorbar helpers. Use it to give analysis scripts and notebooks a consistent
appearance while keeping Matplotlib's familiar plotting API.

[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue)](https://www.python.org/)
[![PyPI](https://img.shields.io/pypi/v/py-plt-styler)](https://pypi.org/project/py-plt-styler/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

[Installation](#installation) · [Tutorial](#tutorial) ·
[Custom stylesheets](#custom-stylesheets) · [Development](#development) ·
[License](#license)

## Installation

Requires **Python 3.12+**. Install from PyPI:

```sh
python -m pip install py-plt-styler
```

Or add it to a project managed with [uv](https://docs.astral.sh/uv/):

```sh
uv add py-plt-styler
```

Matplotlib and NumPy are installed automatically. The installation name uses
hyphens (`py-plt-styler`); Python imports use underscores (`py_plt_styler`).

## Tutorial

### Style your first figure

Configure the style **before creating the figure**, then pass the plot defaults
to Matplotlib:

```python
import matplotlib.pyplot as plt
from py_plt_styler import py_plt_styler

x = [0, 1, 2, 3, 4]
y = [0.2, 0.8, 1.5, 2.1, 2.4]

styler = py_plt_styler()
styler.set_stylesheet("bright").set_font(size=12, weight="normal").apply()

line_options = styler.get_default_parameters("lineplot")
line_options.update(color="tab:blue", marker="o")

fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
ax.plot(x, y, label="Measurement", **line_options)
ax.set(xlabel="Time (s)", ylabel="Signal (a.u.)", title="Example measurement")
ax.legend()

fig.savefig("measurement.png", dpi=300)
plt.show()
```

This saves `measurement.png` in the working directory and displays the figure
when a graphical backend is available.

Keep the `styler` variable and reuse it. The class uses a shared instance, but
calling `py_plt_styler()` again reinitializes its settings and reapplies the
default style. The setters return the instance for chaining; `apply()` applies
the settings and returns `None`.

### Choose a preset

| Preset | Matplotlib style | Bundled font settings |
| --- | --- | --- |
| `default` | `default` | DejaVu Sans, bold, 12 pt |
| `bright` | `seaborn-v0_8-bright` | DejaVu Sans, bold, 12 pt |
| `dark` | `dark_background` | DejaVu Sans, bold, 12 pt |

Using the instance from the previous example:

```python
styler.set_stylesheet("dark").set_font(size=14, weight="normal").apply()
```

Create your next figure after this call. `apply()` resets Matplotlib's global
style settings before applying the selected style and font, so apply any further
`rcParams` customizations afterward. Styles affect subsequent plotting in the
same Python process.

### Reuse plot defaults

`get_default_parameters()` returns a fresh dictionary of keyword arguments:

| Plot type | Matplotlib method |
| --- | --- |
| `lineplot` | `ax.plot(...)` |
| `scatterplot` | `ax.scatter(...)` |
| `histogram` | `ax.hist(...)` |
| `boxplot` | `ax.boxplot(...)` |

Update the dictionary before unpacking it, as in the first example. The plot
defaults are independent of the stylesheet: for a dark background, choose
suitable line, marker, and edge colors explicitly. The current scatter defaults
contain `c="T"`, a placeholder that must be replaced with a valid color or an
array of numeric values.

### Add a matching colorbar

This complete example colors each point by temperature and adds a colorbar with
the same colormap and data range:

```python
import matplotlib.pyplot as plt
from py_plt_styler import py_plt_styler

time = [0, 1, 2, 3, 4]
signal = [0.2, 0.8, 1.5, 2.1, 2.4]
temperature = [20, 22, 24, 26, 28]

styler = py_plt_styler()
styler.set_stylesheet("bright").set_font(size=12, weight="normal").apply()

scatter_options = styler.get_default_parameters("scatterplot")
scatter_options.update(c=temperature, cmap="magma", s=60, alpha=1.0)

fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
ax.scatter(time, signal, **scatter_options)
styler.make_colorbar(temperature, ax=ax, cmap="magma", label="Temperature (°C)")
ax.set(xlabel="Time (s)", ylabel="Signal (a.u.)")
plt.show()
```

For direct color generation, `make_RGB()` and `make_RGBA()` map numeric data to
color arrays. `make_color_and_colorbar()` returns an RGBA array together with a
colorbar.

## Custom stylesheets

A stylesheet is a JSON object with `style` and `font` entries. Save this as
`my_style.json`:

```json
{
  "style": "default",
  "font": {
    "family": "DejaVu Sans",
    "weight": "normal",
    "size": 12
  }
}
```

Load it before creating a figure:

```python
from py_plt_styler import py_plt_styler

styler = py_plt_styler()
styler.set_stylesheet("my_style.json").apply()
```

You can also pass the same structure as a Python dictionary to
`set_stylesheet()`. The `style` entry selects a Matplotlib style; this wrapper
format is different from a `.mplstyle` file. Use a font installed on your system.

## Development

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then run:

```sh
git clone https://github.com/Zatyrus/py-plt-styler.git
cd py-plt-styler
uv sync
```

This creates `.venv`, installs the package in editable mode, and includes the
development dependency Ruff. Changes under `src/py_plt_styler/` are available
without reinstalling. `uv sync` also updates `uv.lock` when it does not match the
project metadata.

Save a tutorial example as `example.py` in the project root and run it without
manually activating the environment:

```sh
uv run python example.py
```

Check the source and build a wheel and source distribution:

```sh
uv run ruff check src
uv build
```

Suggestions, bug reports, and contributions are welcome through
[issues](https://github.com/Zatyrus/py-plt-styler/issues) and pull requests.
For plotting problems, include a small reproducible example and your Python,
Matplotlib, and package versions.

## License

`py-plt-styler` is licensed under the [Apache License 2.0](LICENSE).