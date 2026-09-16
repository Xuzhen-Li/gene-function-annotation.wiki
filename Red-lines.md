# Red lines (function)

Hard English do-nots. Second screen after [Home](Home) Tonight. Classroom detail: [Start-tonight](Start-tonight).

## Classroom

- Tonight submit **`my_fa_plan.md`** (± DB disk paths) — **not** InterProScan / full F1.
- Classroom minimum ≠ finish IPS tonight.
- Do not start function work without a stable structure protein hand-off (`PROTEINS_FA` + `RELEASE_TAG` / hash).
- Use `RUN=1` only after reviewing printed commands and installing required DBs.

## METHODS

- Write **`grade=F-L0|F-L1`** and **`status=provisional|qualified` separately** — never `status=F-L1`.
- Name the **frame** (`frame=F1` or a written waiver for F2/F3/F5).
- Pin tool + DB versions (Swiss-Prot / eggNOG / InterPro). Undated FA is not reproducible.
- Script `F2_eggnog.sh` is the eggNOG **step inside F1** — not framework F2. Do not confuse them in METHODS speech.
- Do not brand a BLAST-only dump as the functional master table.

## Bioinfo

- Function is a **second layer** — do not use FA to paper over broken structure.
- Gate-F*: fail any hard gate ⇒ not F-L1 (provenance, F0 sanity, frame, versions, merge integrity, …).
- Orthology ≠ BLAST best hit — prefer eggNOG-style transfer; still not ground truth.
- Domains are evidence, not gene names — naming (AHRD / PANNZER) is a separate optional step.
- CAFA-style GO accuracy is a research benchmark — not what a DIAMOND dump proves.
- Merge must fail closed on duplicate / empty catastrophes — do not ship a silent broken master TSV.

## Genetics (FA)

- Structure ≠ function — coordinates live upstream; this wiki labels proteins.
- F8 is an **NLR candidate screen**, not a whole-genome NLR census.
- Plant add-ons (F4/F6/F8/F9) are METHODS modules — **not** a higher grade than F-L1.
- Do not invent GO/pathway claims that the evidence tables do not support.

## F8 screen

- F8 = candidates (`nlr_candidates.tsv`) after IPS (± HRP) — not “all resistance genes proven.”
- Do not conflate structure **S7** `families.tsv` timing with FA F8 output (convert with `F8b` if looping back).

## F1 required; add-ons optional

- Default qualified path is framework **F1** (DIAMOND + eggNOG + InterProScan) unless METHODS records a waiver.
- F4 / F6 / F8 / F9 are optional by figure/paper need — skipping them does not fail F-L1 by itself.

Back: [Home](Home)
