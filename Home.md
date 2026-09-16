# gene-function-annotation

Print-first gene **function** annotation (tables / GO / domains). Structure GFF lives in sibling [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation/wiki).

## Start here

| Need | Open |
|------|------|
| Three steps + Classroom stop | [README](https://github.com/Xuzhen-Li/gene-function-annotation#three-steps-start-here) |
| Chinese shortest path | [`docs/zh/`](https://github.com/Xuzhen-Li/gene-function-annotation/tree/main/docs/zh) |
| F numbering (frame / script / TOOLS / Gate) | [README F table](https://github.com/Xuzhen-Li/gene-function-annotation#f-numbering-four-namespaces) |
| Release gates F-L0 / F-L1 | [`docs/EVALUATION.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/EVALUATION.md) · [checklist](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/EVALUATION_CHECKLIST.md) |
| METHODS template | [`docs/METHODS_FUNCTIONAL.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/METHODS_FUNCTIONAL.md) |

## One-glance spine

proteins → F0 → **frame F1** (DIAMOND + eggNOG + InterProScan) → merge → optional plant add-ons → release.

Write `grade=F-L0|F-L1` and `status=provisional|qualified` separately (never `status=F-L1`).

## Honest classroom stop

Finish `my_fa_plan.md` (± list DB disk paths). That is enough for tonight without InterProScan.

## Note

Full docs live in the main repo. This wiki is a thin index so the Wiki tab is not empty.
