# Start tonight (function)

Classroom / honest stop. Full hard list: [Red-lines](Red-lines).

**Offline (in clone):** [`docs/CLASSROOM_TONIGHT.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/CLASSROOM_TONIGHT.md) mirrors Done when + submit + `print_qc` STOP.

## Before you click `flow.py`

1. Clone [gene-function-annotation](https://github.com/Xuzhen-Li/gene-function-annotation).
2. Have structure hand-off: `PROTEINS_FA` + `RELEASE_TAG` (or protein hash) — else go back to the structure wiki.
3. Copy `pipeline/flow_tool/answers.example.yaml` → `my_answers.yaml`.
4. Optional: copy `config/example.env` → `config/local.env` and list DB paths (placeholders OK if you **stop** tonight).

```bash
python3 pipeline/flow_tool/flow.py --answers my_answers.yaml -o my_fa_plan.md
```


## Accept & stop — no Done when ⇒ no cluster

**Tonight deliverable (filename locked):** `my_fa_plan.md` only (± path/DB list in `local.env`).

| Gate | Rule |
|------|------|
| Classroom | Hand in `my_fa_plan.md`. Do **not** claim L1 / F-L1 / finished BRAKER / IPS. |
| Before any `RUN=1` | [Done when](#done-when) on this page **and** METHODS checklist / oral [Concepts](Concepts) checks as applicable must be ticked. |
| `python3 pipeline/print_qc_commands.py` | Must exit **0** with **no** `[STOP]` (no `YOUR_*`, bare `eukaryota`, empty `PROTEINS_FA`). Otherwise **no cluster**. |

Unchecked Done when = **forbidden** to paste `RUN=1` / sbatch.

## Done when

- [ ] You generated and **read** `my_fa_plan.md`.
- [ ] DB paths in `local.env` are listed **or** honestly left empty for tonight.
- [ ] You can say one line: write `grade=` and `status=` separately (never `status=F-L1`); name `frame=F1` (or waiver). Oral: [Concepts](Concepts).


## Tonight: print only · Later: `RUN=1` (Snakemake `-np` tone)

| Box | Do |
|-----|-----|
| **Tonight** | `flow.py` → read plan; optional `python3 pipeline/print_qc_commands.py` — if `[STOP]` / exit 1, **stop** |
| **Cluster later** | Fix real env, then `RUN=1 bash pipeline/…` only after review |

Do not mix the two boxes into one “tool table.”

## When ready (after class)

Install DBs per [`INSTALL_FUNCTIONAL.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/INSTALL_FUNCTIONAL.md) + tick [`DB_INSTALL_CHECKLIST.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/DB_INSTALL_CHECKLIST.md), then `RUN=1` framework F1 only after review.

If `python3 pipeline/print_qc_commands.py` prints `[STOP]` and exits 1 (`YOUR_*`, bare `eukaryota`, empty `PROTEINS_FA`), fix `local.env` — do not paste `RUN=1` yet.

## Keypoints

1. **`my_fa_plan.md` is tonight’s deliverable** — not InterProScan.
2. **`F2_eggnog.sh` ≠ frame F2** — it is the eggNOG step inside framework F1.
3. **`[STOP]` means fix env** — placeholders are not a runnable QC plan. Browsing with `--env config/example.env` **will** show `[STOP]` — **expected**, not a broken printer.

[Home](Home) · [Concepts](Concepts) · [F-numbers](F-numbers) · [Red-lines](Red-lines)
