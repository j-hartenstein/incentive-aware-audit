# Extras

Larger files used by collaborators but not strictly needed to reproduce the
paper's figures and tables. **Not** mirrored to the anonymous reviewer
branch.

## `items_master.jsonl.gz`

Master per-item record on the EvoLM 4B / PolyPythias 410M panels.
31,774 rows, ~24 MB compressed (76 MB uncompressed). Each row is one OLMES
item with:

- noise: `noise_sigma`, `noise_sigma2`, `noise_mean_phat`, `noise_n_obs`,
  and the full `noise_matrix` of per-(seed, checkpoint) p̂ values.
- cost: anchor p̂ at 4B, per-axis OLS slopes (`beta_PT`, `beta_SFT`,
  `beta_RL`), the underlying x/y/residual arrays, dollar costs per axis,
  and the cheapest-axis label.
- eligibility flags: `keeps_noise`, `keeps_cost`, `keeps_both`.
- subgroup: `math` / `non-math`.

Read with:

```python
import gzip, json
with gzip.open("extras/items_master.jsonl.gz", "rt") as f:
    rows = [json.loads(line) for line in f]
```

This is the upstream of `data/cost.csv` and `data/noise.csv` — those CSVs
are flattened, eligibility-filtered projections of this file. If you need
the raw OLS residuals or the per-(seed, ckpt) p̂ matrix (e.g. to refit
slopes under a different specification), use this file.

## `item_welfare_scores_no_breadth.jsonl`

Per-item welfare under the **no-breadth** aggregation, single judge (Claude
Opus 4.5). 317 rows. Each row is one OLMES item with:

| Field | Description |
|---|---|
| `item_id` | `<task>_<doc_id:06d>`. |
| `lm_eval_task`, `doc_id` | OLMES task id and item index. |
| `dataset_family` | `math`, `mmlu_stem`, `mmlu_humanities`, `mmlu_social`, `mmlu_other`, `reasoning`, `pretrain`. |
| `w_auto`, `w_aug` | Per-item welfare in raw units (rescaled to [1, 5] in the figures). |
| `auto_ranked`, `aug_ranked` | Top-5 GWA ids per perspective. |
| `dropped_gwa_ids_seen` | GWAs the judge ranked but dropped (n<5 in WORKBank). |

`data/welfare.csv` is the flat 5-column projection of this file
(`task, doc_id, dataset_family, w_auto, w_aug`).
