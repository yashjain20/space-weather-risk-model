# Space Weather Risk Model

Analysis of geomagnetic storms, solar flares, and infrastructure exposure during Solar Cycle 25 (2020–2025), using NASA observational data and a simple economic loss model.

*Yash Jain*

> The notebook has all outputs pre-rendered — you can read the full analysis on GitHub without running anything.

---

## Overview

Solar Cycle 25 started in December 2019 and peaked around 2024, stronger than early predictions. This project uses NASA event data to measure how activity changed year over year and where the modeled economic impact falls — across GPS, satellites, power grids, and polar aviation.

Q5 sends the findings to two LLMs (Claude Opus and GPT-5.5 via OpenRouter) and compares their risk scores.

## Data Sources

| Source | What it provides | Date range |
|---|---|---|
| NASA DONKI `/GST` | Geomagnetic storms with Kp index and duration | Jan 2020 – Dec 2025 |
| NASA DONKI `/FLR` | Solar flares by class (A through X) | Jan 2020 – Dec 2025 |
| NASA DONKI `/SEP` | Solar energetic particle events | Jan 2020 – Dec 2025 |
| NASA OMNIWeb HAPI | Hourly solar wind: Bz, Kp, Dst | Jan 2020 – Dec 2025 |
| OpenRouter | Claude Opus + GPT-5.5 risk scoring | Applied in Q5 |

## Analysis

Five questions:

- **Q1 — Activity growth:** How much did storm and flare counts increase across the cycle?
- **Q2 — Compound events:** Were storms hitting one system or multiple at once?
- **Q3 — Economic exposure:** How did cumulative modeled cost build up over time?
- **Q4 — Infrastructure breakdown:** Which category — GPS, satellites, grid, or aviation — took the most?
- **Q5 — Risk profile:** How do two models score the same evidence?

Key numbers: storms went from 1 in 2020 to 24 in 2025; X-class flares peaked at 54 in 2024; total modeled exposure is ~$11.5B, with GPS/Navigation at ~59% of that.

## Setup

### Requirements

Python 3.8 or higher.

```bash
pip install -r requirements.txt
```

### API Keys

The notebook reads keys from environment variables (or Google Colab secrets):

| Variable | Where to get it |
|---|---|
| `NASA_API_KEY` | [api.nasa.gov](https://api.nasa.gov) — free, instant |
| `OPENROUTER_API_KEY` | [openrouter.ai](https://openrouter.ai) — only needed for Q5 |

```bash
export NASA_API_KEY=your_key_here
export OPENROUTER_API_KEY=your_key_here
```

Or add them as Colab secrets if running on Google Colab.

### Running

Open `space-weather-risk-model.ipynb` and run all cells top to bottom. API responses are cached in a `data/` folder on first run (~5 MB of JSON and CSV), so re-running is fast.

## Project Structure

```
space-weather-risk-model/
├── space-weather-risk-model.ipynb  # Main notebook (outputs pre-rendered)
├── requirements.txt                # Pinned dependencies
├── data/                           # API cache (gitignored, created on first run)
└── README.md
```

## Notes

- The loss model is illustrative, not actuarial. It's anchored to NOAA's $1B estimate for the May 2024 G5 storm — the strongest in two decades — and scales by Kp and duration. The pathway weights (GPS 55%, satellite 25%, grid 15%, aviation 5%) are inputs — the output shares differ because each pathway has a different Kp activation threshold.
- OMNIWeb fill values for missing data are cleaned out during preprocessing.
- Q5 costs a small amount per run via OpenRouter.
