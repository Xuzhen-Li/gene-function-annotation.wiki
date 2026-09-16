# Evaluate / release (F-L0 · F-L1)

## Grades

| Grade | Meaning |
|-------|---------|
| **F-L0** | Slim / provisional — fast frame, IPS deferred, or incomplete merge |
| **F-L1** | Qualified — hard Gate-F* (default paper FA) |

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

## Checklists

- [EVALUATION.md](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/EVALUATION.md)
- [EVALUATION_CHECKLIST.md](https://github.com/Xuzhen-Li/gene-function-annotation/blob/main/docs/EVALUATION_CHECKLIST.md)

[Home](Home) · [Red-lines](Red-lines) · [F-numbers](F-numbers) · [Start-tonight](Start-tonight)
