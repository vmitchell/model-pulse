# model-pulse

A daily check on the frontier AI models, built from public leaderboards that often disagree with each other.

Each day a GitHub Action pulls human-preference rankings (LMArena), a benchmark-based capability score (Epoch AI) and live serving data (OpenRouter). It puts them side by side and records what changed: a model sliding in the rankings, a price cut, or a provider quietly switching to lower-precision weights.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="chart-dark.svg">
  <img alt="Line chart of the best LMArena text rating per lab over the last 12 months, for Google, Anthropic, OpenAI and Meta" src="chart-light.svg">
</picture>

## Today

<!-- pulse:start -->
_Snapshot 2026-12-16 · LMArena published 2026-11-22_

| Model | LMArena text | LMArena WebDev | Epoch ECI | Providers | Uptime 24h | Cheapest output $/M | Precision |
|---|---|---|---|---|---|---|---|
| Gemini 4 Argon | #2 (1528) | #21 | 165.78 | 2 | 83.3% | $20.00 | — |
| Claude Opus 5.5 | #4 (1514) | #2 | 167.79 | 6 | 99.9% | $20.00 | — |
| Claude Fable 5.1 | #5 (1512) | #11 | 166.3 | 3 | 99.9% | $50.00 | — |
| Claude Sonnet 5.5 | #36 (1469) | #5 | 165.82 | 5 | 100% | $10.00 | — |
| GPT-6.1 Sol | #65 (1446) | #10 | 167.89 | 6 | 98.7% | $5.00 | — |
| GPT-6 Astra | #79 (1441) | #6 | 168.35 | 6 | 100% | $25.00 | — |
| Muse Wonder | #7 (1504) | #32 | 161.51 | 2 | 100% | $20.00 | — |
| Grok 4.7 | #163 (1401) | #33 | 156.4 | 6 | 99.8% | $6.00 | — |
| Kimi K3 | #28 (1475) | #26 | 158.35 | 30 | 99.7% | $3.50 | fp4/fp8/mxfp4 |
| Gemma 4 31B (open) | #74 (1443) | #129 | — | 22 | 98.6% | $0.10 | bf16/fp4/fp8/nvfp4 |

**Changes since the last snapshot**

- Gemini 4 Argon: Epoch ECI 165.89 → 165.78
- Gemini 4 Argon: providers 5 → 2
- Gemini 4 Argon: cheapest output $/M 10.0 → 20.0
- Claude Opus 5.5: Epoch ECI 167.89 → 167.79
- Claude Fable 5.1: Epoch ECI 166.37 → 166.3
- Claude Sonnet 5.5: Epoch ECI 165.86 → 165.82
- GPT-6.1 Sol: Epoch ECI 167.96 → 167.89
- GPT-6 Astra: Epoch ECI 168.5 → 168.35
- Muse Wonder: Epoch ECI 161.59 → 161.51
- Grok 4.7: Epoch ECI 156.46 → 156.4
- Kimi K3: Epoch ECI 158.41 → 158.35
- Kimi K3: providers 29 → 30
<!-- pulse:end -->

## How to read it

- **LMArena text / WebDev:** rank (and rating) from people blind-voting between two models' answers. The best variant counts (e.g. `High`/`Max` reasoning).
- **Epoch ECI:** the Epoch Capabilities Index, one score combining many benchmarks.
- **Providers / uptime / price / precision:** from OpenRouter's public endpoints API. Precision lists the number formats providers publicly declare (`bf16`, `fp8`, `fp4`). Lower precision is cheaper to serve and can cost quality.

When the leaderboards disagree, that's information, not noise. A model can top the benchmarks and still lose the chat vote.

## How it works

`pulse.py` (stdlib + `pyarrow`) runs daily in [`.github/workflows/pulse.yml`](.github/workflows/pulse.yml). It:

1. downloads the sources,
2. matches the models in [`models.json`](models.json) across them (each source names models differently),
3. appends every value to [`data/history.csv`](data/history.csv),
4. redraws the chart and this README.

A source that changes its format makes the run fail loudly instead of publishing wrong numbers. To track other models, edit `models.json`.

```bash
pip install pyarrow && python -m unittest && python pulse.py
```

## Data and credit

- [LMArena leaderboard dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset), CC BY 4.0
- [Epoch AI, "Capabilities & benchmarking"](https://epoch.ai/benchmarks), CC BY 4.0
- [OpenRouter](https://openrouter.ai) public models API

Code: MIT.
