# gene-function-annotation

Workshop-style wiki (layout inspired by [SMBE 2025 BPP workshop wiki](https://github.com/bpp/smbe-2025-workshop/wiki)): **TOC → classroom stop → spine → evaluate**. Structure GFF lives in sibling [gene-structure-annotation](https://github.com/Xuzhen-Li/gene-structure-annotation/wiki).

### Workshop map

### [Start tonight (classroom)](Start-tonight)
* [Before you click `flow.py`](Start-tonight#before-you-click-flowpy)
* [Done when](Start-tonight#done-when)
* [Print-only vs `RUN=1`](Start-tonight#tonight-print-only--later-run1-snakemake--np-tone)

### [Concepts (anti-examples)](Concepts)
* [GFF ≠ function](Concepts#1-structure-gff--function-done)
* [Domains ≠ proof of model](Concepts#2-fa-domains--go--proof-the-gene-model-is-correct)
* [F8 ≠ census](Concepts#3-f8-screen--nlr-census)

### [F-numbers](F-numbers)
* [Four namespaces](F-numbers)

### [Spine-F1](Spine-F1)
* [proteins → F0 → F1 → merge](Spine-F1)

### [Evaluate / release](Evaluate-release)
* [METHODS required checklist](Evaluate-release#methods-required-checklist-joss--ear-tone)
* [Golden pack — what done looks like](Evaluate-release#golden-pack--what-done-looks-like)
* [DB install checklist](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/DB_INSTALL_CHECKLIST.md)

### [Red-lines](Red-lines) · [Plant-addons](Plant-addons) · [Chinese-door](Chinese-door)

---
## Overview

| | |
|--|--|
| **Objectives** | (a) Produce `my_fa_plan.md`. (b) Name framework **F1** (or a written waiver). (c) State that tonight’s stop ≠ InterProScan. |
| **Time** | Classroom stop ≈ **30–45 min** (plan only). |
| **Requirements** | Clone this repo; stable structure `proteins.faa` + `RELEASE_TAG` (or hash) before claiming FA progress. |

## Agenda (classroom)

| Min | Do |
|-----|-----|
| 0–10 | Read **Tonight** + skim [Red-lines](Red-lines) |
| 10–25 | Run FA `flow.py` → open `my_fa_plan.md` |
| 25–40 | List DB paths in `local.env` **or** honest stop |
| After class | [Spine-F1](Spine-F1) / [F-numbers](F-numbers) → `RUN=1` when DBs exist |

## Tonight

| Box | Do |
|-----|-----|
| **Submit tonight** | **`my_fa_plan.md`** only (filename locked; ± path / DB list) — that is the homework |
| **Print-only until review** | `flow.py` / `print_qc_commands.py`; if `print_qc` prints `[STOP]` and exits 1 ⇒ **no** `RUN=1` |

Do **not** treat InterProScan / full F1 as tonight’s deliverable.

**Accept & stop:** no [Done when](Start-tonight#done-when) / green `print_qc` ⇒ **no** `RUN=1`.

Expand: [Start-tonight](Start-tonight) · [Concepts](Concepts) · [Red-lines](Red-lines)

## Path

Default spine: proteins → **F0** → framework **F1** (DIAMOND + eggNOG + InterProScan) → merge → optional plant add-ons → release.

Keep the **four namespaces** straight (framework vs script filenames vs TOOLS cards vs Gates). Plant add-ons (F4/F6/F8/F9) sit **on top of F1** — they are not a higher grade by themselves.

![Functional spine](https://raw.githubusercontent.com/Xuzhen-Li/gene-function-annotation/main/docs/figures/functional_spine.png)

[F-numbers](F-numbers) · [Spine-F1](Spine-F1) · [Plant-addons](Plant-addons) · [`docs/POST_STRUCTURE.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/POST_STRUCTURE.md)

## Evaluate

Release grades are **F-L0 / F-L1**. Write `grade=` and `status=provisional|qualified` separately — never `status=F-L1`.

Use the METHODS template when you package a release.

[Evaluate-release](Evaluate-release)

DB install ticks: [`docs/DB_INSTALL_CHECKLIST.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/DB_INSTALL_CHECKLIST.md).

### Full page index

[Start-tonight](Start-tonight) · [Concepts](Concepts) · [F-numbers](F-numbers) · [Spine-F1](Spine-F1) · [Evaluate-release](Evaluate-release) · [Red-lines](Red-lines) · [Plant-addons](Plant-addons) · [Chinese-door](Chinese-door)


Full ops docs live in the [main repo](https://github.com/Xuzhen-Li/gene-function-annotation).
