[![ankhov — light moving across an ASCII mountain range](./pass.gif)](https://ankhov.github.io/)

## Nikita Udaloy · ankhov

I’m a first-year student at **NRNU MEPhI**. I build interactive tools for exploring data and testing algorithms. I also like making landscapes out of text.

[**Interactive portfolio ↗**](https://ankhov.github.io/)　·　[ASCII renderer](https://github.com/ankhov/ankhov.github.io/blob/main/src/engine/renderer.ts)　·　[Telegram](https://t.me/ankhovv)

### 01　[CurvativeParameter](https://github.com/ankhov/CurvativeParameter)

In high school, my team and I collected measurements from published papers. I implemented optimization algorithms to fit a model of liquid mixtures. Then we tried clustering the fitted parameters to see whether mixtures from the same chemical families grouped together.

[![Margules fit to 16 tabulated values. At an ethanol mole fraction of 0.4069, the model overshoots by 49.22 J/mol.](./margules.svg)](./mixtures.md)

**Where does the fit miss?** The orange point marks the largest discrepancy in this series. The app lets you compare five optimizers and inspect each residual.

[Read the experiment](./mixtures.md)　·　[Rotate the model](https://ankhov.github.io/#research)　·　[Python implementation](https://github.com/ankhov/CurvativeParameter/blob/main/main/thermo.py)

### 02　[Network Diagnostics Engine](https://github.com/ankhov/NDE)

I built a desktop app to see when a connection slows down. A Go scheduler runs the checks, SQLite keeps the history, and a React dashboard receives updates through Wails.

[![NDE dashboard with two peaks in round-trip time, rendered with synthetic measurements](./nde-dashboard.png)](https://github.com/ankhov/NDE)

*Dashboard preview with 60 simulated measurements.* The average round trip is 24.5 ms, but the first spike reaches about 70 ms.

[Build NDE](https://github.com/ankhov/NDE#build-from-source)　·　[Go scheduler](https://github.com/ankhov/NDE/blob/main/internal/scheduler/scheduler.go)　·　[Dashboard source](https://github.com/ankhov/NDE/blob/main/frontend/src/features/dashboard/index.tsx)
