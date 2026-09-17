# Evaluate / release (F-L0 · F-L1)

## Grades

| Grade | Meaning |
|-------|---------|
| **F-L0** | Slim / provisional — fast frame, IPS deferred, or incomplete merge |
| **F-L1** | Qualified — hard Gate-F* (default paper FA) |

**Accept & stop:** METHODS checklist incomplete or `print_qc` still `[STOP]` ⇒ **no cluster / no L1 claim** (classroom plan-only exempt).

**grade ≠ status** — never write `status=F-L1`.

Plant add-ons are not a higher grade by themselves.

## METHODS required checklist (JOSS / EAR tone)

Missing any line ⇒ pack **not ready** (classroom plan-only is exempt).

- [ ] `grade=F-L0|F-L1`
- [ ] `status=provisional|qualified`
- [ ] `frame=F1` (or written waiver naming F2/F3/F5)
- [ ] Protein provenance: structure `RELEASE_TAG` or hash
- [ ] **Programs** row: DIAMOND / eggNOG-mapper / InterProScan (+ versions)
- [ ] **Databases** row: Swiss-Prot / eggNOG / InterPro (+ release dates)
- [ ] Gate-F ≠ frame F — do not say “Gate-F3” when you mean framework F1

Wrong fill such as `status=F-L1` ⇒ send back.

Template: [`docs/METHODS_FUNCTIONAL.md`](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/METHODS_FUNCTIONAL.md)


## Golden pack — what “done” looks like

A qualified function release is a **directory** `function/release/TAG/` (or your `FUNCTION_DIR/release/TAG/`) that looks like:

```
function/release/TAG/
  functional_master.tsv   # one row per gene_id
  proteins.faa            # or TAG.proteins.faa — same IDs as master (required by check_release_pack.py)
  METHODS.md              # grade= · status= · frame= · versions · protein provenance
  qc/                     # F0 BUSCO summary, merge notes (optional; no multi-GB DBs)
```

**Done when (pack):**

- [ ] `python3 pipeline/check_release_pack.py path/to/release/TAG` → exit **0** (master TSV + **proteins `.faa`** + METHODS-like file).
- [ ] METHODS required checklist on this page is fully ticked (classroom plan-only exempt).
- [ ] `grade` / `status` / `frame` agree with what you ran (framework F1 vs waiver).
- [ ] Upstream structure `RELEASE_TAG` / protein hash is recorded (Gate-F1).

**Picture:** if you only have scattered DIAMOND/eggNOG raw tables and no master + **proteins `.faa`** + METHODS, you are not done.

## Checklists

- [EVALUATION.md](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/EVALUATION.md)
- [EVALUATION_CHECKLIST.md](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/EVALUATION_CHECKLIST.md)

[Home](Home) · [Red-lines](Red-lines) · [F-numbers](F-numbers) · [Start-tonight](Start-tonight)
