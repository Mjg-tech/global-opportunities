# Progress of the 2026-11-30 research cycle

Orchestrator log, kept so that a usage-limit stop can be resumed. Helpers live outside the repo (session scratchpad).

## Done
- 07:06 UTC: `git pull --rebase` (up to date), `python scripts/scouts.py plan` (ISO week 49).
- Scouts A-E started in parallel (lighter model). Evidence backlog items that overlapped the orchestrator's re-verification
  list were withheld from scouts B, C and E (no record id may appear in two batch files) and given to a separate
  evidence helper, whose patches are merged into `scouts/orchestrator.json` before they are judged.
- Steps 2-3 (orchestrator): 27 records re-read (9 flagged, 15 closing within 30 days, France Excellence Eiffel and UN YPP
  seen again, Stipendium Hungaricum and Orange Corners RDC expected soon). 5 patches in `scouts/orchestrator.json`:
  irex-community-solutions-program (2027 application closed), youth-global-forum-2027-paris-cgdl (funded deadline moved
  to 30 Nov 2026), sciences-po-emile-boutmy-masters-2027 (deadline wording), stipendium-hungaricum-2027 (2027/28 call
  "will open soon"), raisina-young-fellows-2027-pcns (page removed; stale action). Everything else unchanged (see the
  file's notes). careers.un.org (UN YPP) refuses every reader.
- All five scout files written; `judge.py check` 0 blocked on every file.
- Judges J1 (orchestrator, A, E) and J2 (B, C, D) started on the full model; outputs `judge/verdicts-J1.json`,
  `judge/verdicts-J2.json`.

- Checkpoint 1 pushed (scout files, orchestrator patches, registry: Chinese embassy Kinshasa proposed, AfDB set to manual).
- Evidence helper finished: 6 evidence-only patches merged into `scouts/orchestrator.json` (maastricht, eiffel, gates,
  eu-delegation, mundus-mapp, wageningen); WFF left out (quotes only on a PDF the checker cannot read). Funding lines for
  items the organiser lists as covered were aligned with the stored convention ("Paid directly by organiser", mechanism in
  `conditions`). Judge J3 started on these six (`judge/verdicts-J3.json`).

## Next
- Merge J1 + J2 into `judge/verdicts.json`, `judge.py apply`, upsert `accepted.json` only, `apply-leads`, validate,
  tests, `refresh.py --no-network`, commit and push as checkpoint 1.
- Evidence helper patches -> `scouts/orchestrator.json` -> judge J3 -> final apply and upsert -> report -> final push.

## Known gate limitation
`judge.py` scores a page that answers 200 with no readable text (JS-only pages such as Workday) or a PDF as `not_found`,
and a `via` declaration does not rescue `not_found`. Records that rest only on such pages are held back.

## Finished 2026-12-02

Judge redone from the saved scout files, applied and validated. See reports/2026-11-30-research.md.
