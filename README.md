# py_plt_styler
A simple package to provide a collection of stylesheets and default values for Python matplotlib figures. The goal is to make it easy to create visually appealing and consistent plots with minimal effort.

I will add more stylesheets and default values in the future! If you have any suggestions or want to contribute, feel free to open an issue or a pull request.

# Installation
You can install py-plt-styler using pip:
```bash
pip install py-plt-styler
```

# Usage
To use py-plt-styler, simply import the desired stylesheet and apply it to your matplotlib figures. For example:
```python
import matplotlib.pyplot as plt
from py_plt_styler import py_plt_styler

# Apply the default stylesheet
py_plt_styler().apply()

# Apply a predefined stylesheet (e.g., "dark")
py_plt_styler().set_stylesheet("dark").apply()

# Apply a custom stylesheet - must be json (see below for an example)
py_plt_styler().set_stylesheet("path/to/stylesheet.json").apply()

# Change the font
py_plt_styler().set_font(family="Arial", weight="normal").apply()

# Because the py_plt_styler is a singleton and the methods return the instance itself, you can chain the methods together for conveniently readable code:
py_plt_styler().set_stylesheet("dark").set_font(family="Arial", weight="normal").apply()

# The py_plt_styler inclused default parameters for the following plot types:
# - Line plots
# - Scatter plots
# - Box plots
# - Histograms

lineplot_defaults = py_plt_styler().get_default_parameters("lineplot")

## Example
import matplotlib.pyplot as plt
from py_plt_styler import py_plt_styler

# Create sample data
x = [1, 2, 3, 4, 5]
y = [1, 4, 9, 16, 25]

# Apply the stylesheet BEFORE creating the plot
py_plt_styler().set_stylesheet("bright").set_font(size=12, weight="bold").apply()

# Create a sample plot
fig, ax = plt.subplots(1,1, figsize=(8, 6))

# plot the data using the default parameters for line plots
lineplot_defaults = py_plt_styler().get_default_parameters("lineplot")
ax.plot(x, y, **lineplot_defaults)

# apply labels and title
ax.set_title("Sample Plot")
ax.set_xlabel("X-axis", fontsize=14, fontweight='bold')
ax.set_ylabel("Y-axis", fontsize=14, fontweight='bold')

plt.show()
```