# From a table of measurements to a new question

[← Profile](https://github.com/ankhov)　·　[CurvativeParameter](https://github.com/ankhov/CurvativeParameter)　·　[Interactive model](https://ankhov.github.io/#research)

Our high-school project started with reading papers and transcribing tables. We wanted to describe how mixtures of two liquids behave as their composition changes. I wrote optimization routines so we could compare different ways of fitting the same model.

When we put the fitted coefficients into a table, we had another idea. **Could we tell which chemical families a mixture belonged to from its coefficients alone?** We started exploring that question with clustering.

## One fit, up close

Take 1-chlorobutane and ethanol at 278.15 K. The [source paper](https://doi.org/10.1021/je0000874) reports excess Gibbs energies derived from pressure data. The left plot shows the tabulated values and the fitted Margules curve. The right plot shows what the curve misses.

![Excess Gibbs energy and signed residuals for 1-chlorobutane and ethanol at 278.15 K](./margules.svg)

At an ethanol mole fraction of **0.4069**, the table gives 1116.00 J/mol. The model gives 1165.22 J/mol. The **+49.22 J/mol** difference is the largest absolute residual among the 16 points.

The residuals are mostly negative near the ends and positive in the middle. Even the least-squares fit leaves a pattern. That raises two separate questions. How close can an optimizer get to the best fit? How much does the model still miss at that fit?

## Reproduce the numbers

The [reference dataset](https://github.com/ankhov/CurvativeParameter/blob/9ecc4ddc035ff9979f81b14d74ac71c509c9c405/main/data/reference_points.json) contains 842 points in 59 temperature series. To reproduce the plot, run this in Python from the [project root](https://github.com/ankhov/CurvativeParameter#run-locally) with NumPy installed.

```python
import json
from pathlib import Path
from main.thermo import ge_model, least_squares

series = json.loads(Path("main/data/reference_points.json").read_text(encoding="utf-8"))
points = series["1-Chlorobutane(1) + Ethanol(2)"]["278.15"]
x, g = zip(*points)
a, b = least_squares(x, g, 278.15)
residuals = ge_model(a, b, x, 278.15) - g
i = abs(residuals).argmax()
print(f"A12 = {a:.4f}, A21 = {b:.4f}")
print(f"x2 = {x[i]:.4f}, residual = {residuals[i]:+.2f} J/mol")
```

Expected output

```text
A12 = 2.4865, A21 = 1.5065
x2 = 0.4069, residual = +49.22 J/mol
```

## What I would test next

The example above measures fit on the same points used to estimate the coefficients. To evaluate the chemical-family question, I would keep all temperatures for a given pair of liquids together, hold out entire pairs, and compare the results against a simple baseline. That would test whether the pattern carries over to unseen mixtures.

[Model and methods](https://github.com/ankhov/CurvativeParameter/blob/main/docs/methods.md)　·　[Optimizer tests](https://github.com/ankhov/CurvativeParameter/blob/main/main/tests/test_thermo.py)
