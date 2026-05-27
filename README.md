# incentive-aware-audit

Code and per-item data for my final course project — an incentive-aware
audit of benchmark items along welfare alignment, improvability, and variance.

## Reproduce

```bash
pip install -e .
make all      # writes outputs/figureN.{pdf,png}, outputs/tableN.tex
```

Runs only `analysis/` against shipped CSVs in `data/`. No GPU or API keys
needed.

## Robustness

```bash
make robustness          # both sets
make robustness-set1     # pipeline perturbations (5 variants)
make robustness-set2     # 28-item, 3-rater human check
```

## Re-running the LLM judge (optional, costs $)

```bash
pip install -e .[refresh-judge]
cp env.example .env && edit .env   # OPENAI_API_KEY, ANTHROPIC_API_KEY
source .env
python -m analysis.fetch_olmes_items
make refresh-judge                  # 1 call, smoke test
```

See `data/README.md` for schemas. Author: Justin Hartenstein.
