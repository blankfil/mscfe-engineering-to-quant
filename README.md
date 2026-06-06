# MScFE Portfolio — Evans Manyara Morara

> **My live study portfolio for the Master of Science in Financial Engineering (MScFE) at WorldQuant University built in public from Nairobi, Kenya 🇰🇪**

---

## Who I am

I'm an Electronics & Computer Engineering graduate from Kirinyaga University who spent three years managing IT systems before discovering that the mathematics behind financial markets and the mathematics behind engineering systems are largely the same thing.

Stochastic processes. Signal noise. Feedback loops. Amplification and instability. The vocabulary is different. The intuition is identical.

In July 2026 I enrolled in the MScFE programme at WorldQuant University one of the world's only fully accredited, postgraduate degrees in financial engineering. This repository is where I document everything I build along the way.

---

## Programme Overview

**Institution:** WorldQuant University (WQU) — Washington DC, USA
**Degree:** Master of Science in Financial Engineering (MScFE)
**Cohort:** July 2026
**Expected graduation:** Mid-2028
**Format:** 100% online | 9 courses + Capstone

| Course | Title | Status |
|--------|-------|--------|
| MScFE 560 | Financial Markets | 🟡 In progress (July–Sept 2026) |
| MScFE 600 | Financial Data | ⏳ Upcoming |
| MScFE 610 | Econometrics | ⏳ Upcoming |
| MScFE 620 | Discrete-Time Stochastic Processes | ⏳ Upcoming |
| MScFE 630 | Continuous-Time Stochastic Processes | ⏳ Upcoming |
| MScFE 640 | Portfolio Theory | ⏳ Upcoming |
| MScFE 650 | Financial Risk Management | ⏳ Upcoming |
| MScFE 660 | Machine Learning in Finance | ⏳ Upcoming |
| MScFE 670 | Computational Finance | ⏳ Upcoming |
| MScFE 690 | Capstone Project | ⏳ Upcoming |

---

## Repository Structure

```
mscfe-portfolio/
│
├── 560-financial-markets/          # MScFE 560 — Financial Markets
│   ├── notes/                      # Concept notes and summaries
│   ├── problems/                   # Practice problems worked through
│   └── projects/                   # Graded project submissions
│
├── 600-financial-data/             # MScFE 600 — Financial Data
│   ├── notebooks/                  # Python notebooks
│   └── datasets/                   # Cleaned market datasets used
│
├── 610-econometrics/               # MScFE 610 — Econometrics
├── 620-discrete-stochastic/        # MScFE 620 — Discrete-Time Stochastic Processes
├── 630-continuous-stochastic/      # MScFE 630 — Continuous-Time Stochastic Processes
├── 640-portfolio-theory/           # MScFE 640 — Portfolio Theory
├── 650-risk-management/            # MScFE 650 — Financial Risk Management
├── 660-machine-learning/           # MScFE 660 — Machine Learning in Finance
├── 670-computational-finance/      # MScFE 670 — Computational Finance
├── 690-capstone/                   # MScFE 690 — Capstone Project
│
├── tools/                          # Reusable Python finance tools
│   └── kenya-markets-analyser/     # Bond pricer, Monte Carlo, VaR, Altman Z-Score
│
├── reading-notes/                  # Notes from Hull, Shreve, Joshi, Hilpisch
└── README.md
```

---

## Projects & Tools Built

### Kenya Financial Markets Analyser
`/tools/kenya-markets-analyser`

A quantitative finance toolkit built in pure Python — no external libraries. Applies financial engineering theory to Kenyan and African market data.

**Modules:**
- Bond pricing & Macaulay/Modified Duration (Kenya govt bonds)
- Portfolio return, volatility & Sharpe Ratio (NSE equities)
- Altman Z-Score credit risk model (Kenyan corporates)
- Monte Carlo GBM stock price simulation (Safaricom/SCOM)
- Historical & Parametric Value at Risk (VaR)

*More projects added as each course progresses.*

---

## The Engineer's Translation

One of the most useful things I've discovered is how cleanly ECE concepts map onto financial engineering:

| Engineering concept | Financial engineering equivalent |
|---|---|
| Signal attenuation | Cash flow discounting (time value of money) |
| DC trend + AC noise | Asset return + volatility |
| Signal-to-Noise Ratio (SNR) | Sharpe Ratio |
| Op-amp amplification + instability | Leverage & margin risk |
| RC circuit decay curve | Exponential discounting |
| Stochastic noise modelling | Brownian motion & Itô's lemma |
| Feedback control systems | Portfolio rebalancing algorithms |
| Circuit protection / breakers | Financial regulation & risk limits |

If you come from an engineering or mathematics background and want to understand quant finance  this framing might help you too.

---

## Tech Stack

```
Language:    Python 3.8+
Libraries:   NumPy · Pandas · SciPy · Matplotlib · Statsmodels · Scikit-learn
Tools:       Jupyter Notebooks · VS Code · Git
Data:        NSE Kenya · CBK (Central Bank of Kenya) · Yahoo Finance API
```

---

## Reading List

Books I'm working through alongside the programme — sequenced by course:

**Before MScFE 560**
- *Options, Futures, and Other Derivatives* — John Hull
- *A Random Walk Down Wall Street* — Burton Malkiel

**MScFE 560 & 600**
- *Python for Finance* — Yves Hilpisch
- *Statistics and Data Analysis for Financial Engineering* — Ruppert & Matteson
- *The Concepts and Practice of Mathematical Finance* — Mark Joshi

**MScFE 620 & 630**
- *Stochastic Calculus for Finance I* — Steven Shreve
- *Stochastic Calculus for Finance II* — Steven Shreve

**MScFE 660 & 670**
- *Quantitative Finance with Python* — Chris Kelliher

**Context & career**
- *My Life as a Quant* — Emanuel Derman
- *The Quants* — Scott Patterson

---

## Progress Log

| Date | Milestone |
|------|-----------|
| Jan 2026 | Applied to WQU MScFE |
| Feb 2026 | Conditionally accepted |
| May 2026 | Orientation Course completed (80%+) |
| May 2026 | Registered for MScFE 560 |
| Jun 2026 | Official transcript accepted by WQU Academic Dean |
| Jul 7 2026 | **MScFE 560 Financial Markets — START** |
| Oct 2026 | Target: FFE Certificate (80%+ cumulative) |
| Mid-2028 | Target: MScFE graduation |

---

## Why I'm Building in Public

Quantitative finance is one of the highest-paying disciplines in the world.

M-Pesa's risk models. Credit scoring at Tala and Branch. Bond pricing at the NSE. We built the systems. We should understand the models.

I'm documenting this journey publicly because I want other African engineers, developers, and mathematics graduates to see that this path is accessible even from Nairobi, even for free, even without a finance background.

If this repository helps one person apply to WQU or understand a financial concept they thought was out of reach, it's done its job.

---

## Connect

**X (Twitter):** [@evansquant](https://x.com/EvansQuant)
**LinkedIn:** [Evans Manyara Morara](https://linkedin.com/in/evans-manyara/)
**Email:** emorara79@gmail.com
**Location:** Nairobi, Kenya 🇰🇪

---

*Built in public. Updated continuously. July 2026 → 2028.*

