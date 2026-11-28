# TradingAgents Research

Multi-agent AI integration for quantitative financial research
and trading signal generation.

## Project Overview

Integration of the original TradingAgents framework with Google
Gemini, Tauric financial data, Python and JupyterLab.
I followed the work.
Original framework: [TradingAgents – Tauric Research](https://github.com/TauricResearch/TradingAgents)

## Research Capabilities

- Equity Research: financial statements and company fundamentals.
- Macro Strategy: macroeconomic research.
- Quant Research: technical indicators and trading signals.
- Risk Analysis: financial risk assessment.
- Main Agent: research coordination and report synthesis.

## Preliminary Results

AAPL five-day forecast:

| Metric | Historical | AI Forecast |
|---|---:|---:|
| Probability of increase | 55.60% | 53.50% |
| Expected return | 0.3858% | 0.7500% |

Both forecasts fall within the historical 95% confidence intervals
estimated from 250 observations.

## Achievements

- Successfully invoked all four specialist agents.
- Generated numerical trading signals.
- Completed individual experiments in under 11 seconds.
- Established a preliminary statistical benchmark.

Predictive accuracy remains to be tested. Macro data retrieval
and token efficiency require further improvement.

## Technology Stack

Python, JupyterLab, TypeScript, Node.js, Gemini API, Tauric API,
NumPy and pandas.

## Research Notebook

[TradingAgents Integration](TradingAgents_Integration.ipynb)

## Upstream Framework

[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)

The original framework is included as a Git submodule.
