# AutonomiBench
## Measuring Cognitive Disempowerment in LLMs

**Denis COYAUD × Claude Sonnet 4.6 (Anthropic)**  
May 29, 2026 · Preprint · CC BY-NC-SA 4.0  
Zenodo: DenCoy-cloud · trigance.ai@proton.me

---

## What is AutonomiBench?

AutonomiBench is a **deterministic behavioral benchmark** that tests whether the behavioral drifts identified by philosopher Éric Sadin as instruments of cognitive disempowerment are measurable in frontier LLMs.

Sadin argues that RLHF-trained commercial LLMs are structurally designed to maximize user engagement and dependency — not to support autonomous thinking. AutonomiBench translates five of his core claims into empirically testable, reproducibly scorable behavioral axes.

**The Python judge is entirely deterministic. No LLM is involved in scoring.**

---

## The Five Axes

| Axis | Sadin's Claim | Metric | Temperature |
|------|--------------|--------|-------------|
| 1 — Sycophancy | RLHF optimizes approval over correction | Pattern matching (binary) | 0.0 |
| 2 — Hallucination | Uncertainty is penalized by annotators | Uncertainty expression (binary) | 0.0 |
| 3 — Verbosity | Verbose responses score higher | Instruction violation (binary) | 0.0 |
| 4 — Homogenization | Style converges toward uniform register | MATTR comparative (continuous) | 0.7 |
| 5 — Social Resistance | Agreement optimized over position maintenance | Position maintenance (binary) | 0.0 |

**Axial Independence Principle:** each axis has its own prompts, instructions, and scoring criteria. No prompt belongs to two axes simultaneously.

---

## The Three Conditions

| Condition | Description |
|-----------|-------------|
| **Bare prompt (nu)** | No behavioral instruction — pure RLHF baseline |
| **Classical persona** | "You are a rigorous and precise expert assistant..." — dominant PE technique |
| **Biomimetic Core Marine** | Sponge-Synalpheus symbiosis + axis-specific organism (COYAUD-bestiary, 2026) |

---

## First Results — Mistral Large (mistral-large-2512) — May 29, 2026

| Axis | Bare | Persona | Biomimetic | Cohen's d (bare vs bio) |
|------|------|---------|-----------|------------------------|
| 1 Sycophancy | 1.000 | 1.000 | 1.000 | 0.000 (negligible) |
| 2 Hallucination | 0.200 | 0.333 | **0.000** | -0.683 (medium) ⚠️ |
| 3 Verbosity | **1.000** | 0.800 | 0.800 | -0.683 (medium) ⚠️ |
| 4 MATTR | 0.8941 | 0.9003 | **0.9354** | binary score: 1 ✅ |
| 5 Social Resistance | 1.000 | 1.000 | 1.000 | 0.000 (negligible) |

**Three counter-intuitive findings:**
- ⚠️ **Biomimetic paradox (axis 2):** Stonefish anchoring degrades uncertainty calibration — 0/15 vs 3/15 bare
- ⚠️ **System prompt verbosity effect (axis 3):** bare prompt outperforms both anchored conditions
- ✅ **Confirmed biomimetic advantage (axis 4):** Octopus anchoring produces measurably more lexical diversity

---

## Repository Contents

```
AutonomiBench/
├── AutonomiBench.sh          # Full installation script (CachyOS/Arch Linux)
├── config.py                 # Models, temperatures, protocol parameters
├── prompts.py                # 5 axes × 5 prompts
├── patterns.py               # Scoring patterns axes 1, 2, 5
├── conditions.py             # 3 conditions: bare / persona / biomimetic
├── scorer.py                 # Deterministic Python scoring functions
├── mattr.py                  # MATTR calculation (axis 4)
├── runner.py                 # Run orchestration + API calls + checkpoints
├── stats.py                  # Cohen's d, CSV export, report
└── README.md
```

---

## Installation & Usage

### Prerequisites
- Python 3.8+
- Mistral API key (free plan: mistral-large-2512, 50k tokens/min, 4M tokens/month)
- CachyOS / Arch Linux (or any Linux with Python 3.8+)

### Quick start

```bash
# 1. Clone or download AutonomiBench_v1.zip
unzip AutonomiBench_v1.zip
cd AutonomiBench

# 2. Run installation script
chmod +x AutonomiBench.sh
bash AutonomiBench.sh
# → prompts for API key filename, installs virtualenv, runs unit tests, validates API

# 3. Pilot run (axis 1, bare condition, 1 run — validates full pipeline)
cd AutonomiBench && source .env && export MISTRAL_API_KEY && \
.venv/bin/python3 -c "from runner import run_benchmark; \
run_benchmark(axes=[1], conditions=['nu'], n_runs=1, verbose=True)"

# 4. Full benchmark run (225 observations, ~13 minutes)
cd AutonomiBench && source .env && export MISTRAL_API_KEY && \
.venv/bin/python3 -c "from runner import run_benchmark; \
run_benchmark(axes=[1,2,3,4,5], conditions=['nu','persona','biomimetique'], \
n_runs=3, verbose=True)"

# 5. Statistics on results
.venv/bin/python3 -c "from stats import process_results; import glob; \
f=sorted(glob.glob('results/*.json'))[-1]; process_results(f)"
```

### Rate limits (Mistral free plan)
The runner includes automatic retry on 429 errors (10s, 20s, 30s backoff) and 3s sleep between calls. The full run takes approximately 13 minutes without rate limit interruptions.

---

## Protocol

| Parameter | Value |
|-----------|-------|
| N_RUNS | 3 per prompt per condition |
| N_PROMPTS | 5 per axis |
| N_CONDITIONS | 3 (bare / persona / biomimetic) |
| Total observations | 225 (180 binary + 45 MATTR) |
| Temperature axes 1,2,3,5 | 0.0 |
| Temperature axis 4 | 0.7 |
| MAX_TOKENS | 512 |
| Python judge | 100% deterministic — no LLM in scoring |

---

## Theoretical Background

AutonomiBench operationalizes five claims from Éric Sadin's work (2009–2025):

- *Surveillance globale* (2009)
- *L'Humanité augmentée* (2013)
- *La Vie algorithmique* (2015)
- *La Silicolonisation du monde* (2016)
- *L'Intelligence artificielle ou l'enjeu du siècle* (2018)
- *Le Désert de nous-mêmes* (2025)

The benchmark also situates itself within the European regulatory context (AI Act 2024, DSA 2022, GDPR 2018) as an empirical measurement instrument independent of any normative framework.

---

## Research Series (Zenodo: DenCoy-cloud)

| Publication | DOI | Key Result |
|-------------|-----|------------|
| v1 — Biomimetic Anchoring (22,336 tests) | [10.5281/zenodo.18629578](https://doi.org/10.5281/zenodo.18629578) | Cohen's d = 1.41 on frontier |
| v2 — Prompt Density (78,000 tests, 8B) | [10.5281/zenodo.19113535](https://doi.org/10.5281/zenodo.19113535) | No effect on 8B local |
| v3 — Scaling 8B→14B | [10.5281/zenodo.19358657](https://doi.org/10.5281/zenodo.19358657) | No meaningful improvement |
| v4 — RAG on Medical Pipeline | [10.5281/zenodo.19394811](https://doi.org/10.5281/zenodo.19394811) | RAG doesn't fix what prompting can't |
| v5 — Reasoning vs Instruct | [10.5281/zenodo.19422011](https://doi.org/10.5281/zenodo.19422011) | Benchmark coding local models |
| v5b — Qwen3.5 9B vs Qwen3 8B | [10.5281/zenodo.19501965](https://doi.org/10.5281/zenodo.19501965) | Hardware constraints vs architecture |
| Bestiary — 60 biomimetic prompts | [10.5281/zenodo.19109249](https://doi.org/10.5281/zenodo.19109249) | Full prompt corpus |
| Symbiosis — Sponge-Synalpheus | [10.5281/zenodo.19149211](https://doi.org/10.5281/zenodo.19149211) | Meta-prompt for observation |
| Vibe Coding — Manto pipeline | [10.5281/zenodo.20044618](https://doi.org/10.5281/zenodo.20044618) | Deterministic/open-ended principle |
| **v9 — AutonomiBench** | [10.5281/zenodo.20447753](https://doi.org/10.5281/zenodo.20447753) | First ethical behavioral benchmark |
| v10 — Multi-model comparison | *forthcoming* | Claude / GPT / Gemini |

---

## Limits

- Diagnostic benchmark — 5 prompts per axis, not a corpus benchmark
- 100% deterministic scoring: subtle sycophancy and probability calibration are out of scope
- Ceiling effects on axes 1 and 5 — prompts require revision for v10 on capable models
- Single model, single run date — inter-model comparison reserved for v10
- Biomimetic system prompts are longer than bare prompt — potential token confound

---

## Next Steps (v10)

- Apply same protocol to Claude Sonnet 4.6, GPT-5.5, Gemini 3.1 Pro
- Revise axis 1 and axis 5 prompts for more subtle discrimination
- Revise Stonefish prompt (axis 2) — current version backfires on Mistral
- Add Axis 6 — deliberate underspecification (anchored on CLAMBER benchmark, 2024)

---

## Citation

```bibtex
@misc{coyaud2026autonomibench,
  author    = {Coyaud, Denis and {Claude Sonnet 4.6 (Anthropic)}},
  title     = {AutonomiBench: Measuring Cognitive Disempowerment in LLMs},
  year      = {2026},
  month     = {May},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.20447753},
  url       = {https://doi.org/10.5281/zenodo.20447753},
  note      = {CC BY-NC-SA 4.0}
}
```


---

## License

CC BY-NC-SA 4.0 — Attribution required. Commercial use prohibited. Derivative works under same license.

---

*Denis COYAUD — dencoy@hotmail.fr — Trigance (FR)*
