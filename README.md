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

When a connection drops for ten seconds, the first thing I want to know is what else failed at the same time. I built NDE for Windows to compare DNS, TCP, HTTP and ICMP checks across hosts and see when each service recovered.

The Go scheduler records each result in SQLite. In the React and Wails desktop app, I can filter the history by host and time, inspect error codes and copy the matching rows as CSV.

[![NDE dashboard with two peaks in round-trip time, rendered with synthetic measurements](./nde-dashboard.png)](https://github.com/ankhov/NDE)

*Earlier dashboard · 60 simulated measurements.* The average round trip is 24.5 ms, but the first spike reaches about 70 ms.

[Build NDE](https://github.com/ankhov/NDE#сборка-из-исходников)　·　[Go scheduler](https://github.com/ankhov/NDE/blob/main/internal/scheduler/scheduler.go)　·　[Incident analysis](https://github.com/ankhov/NDE/blob/main/frontend/src/features/diagnostics/episodes.ts)
