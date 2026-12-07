# Progress of the 2026-12-07 research cycle

Orchestrator log, kept so that a usage-limit stop can be resumed from a fresh clone. Today is the first Monday of
December 2026, so the monthly audit (`Audit 2026-12`) is due after the final research commit.

## Done
- 07:05 UTC: `git pull --rebase` (up to date), `python scripts/scouts.py plan` (ISO week 50, intake 2027).
  Orchestrator list: 11 flagged, 13 closing within 30 days (2 overlap), 6 seen again, 58 recurring without a date
  (of which UN YPP, PAU, EU Delegation DRC and Türkiye Burslari carry `check_now`; Orange Corners RDC and
  Stipendium Hungaricum have an organiser-stated window that is now).

## Decisions
- Evidence-backlog records that are also on the orchestrator's re-verification list are withheld from the scouts
  (a record id may appear in only one batch file): C loses mastercard-foundation-scholars-cambridge-2027,
  auc-african-graduate-fellowship-2027 and noha-erasmus-mundus-humanitarian-action-2027 (replaced by
  grenfin-erasmus-mundus-energy-finance-2027, humanresponse-erasmus-mundus-humanitarian-2027, glocal-erasmus-mundus-2027);
  D loses afox-graduate-scholarships-oxford-mba-2027 (replaced by mastercard-foundation-associates-program);
  E loses raisina-young-fellows-2027-pcns (replaced by nasser-fellowship-international-leadership).
  The withheld records are handled in `scouts/orchestrator.json`.
- At most two subagents at a time. Scouts on the lighter model; judges on the full model, split in parts
  (`judge/verdicts-<part>.json`, merged into `judge/verdicts.json`).

- Scouts A and B started 07:20 UTC (sonnet). Scout B returned 07:45: no records; 6 lead outcomes (2 exclusions with
  quotes: Fulbright UK Summer Institutes, FirstRand Blavatnik), evidence backlog skipped (PDF-only / 403 pages).
- Orchestrator re-verification notes so far (pages re-read today with the gate's reader):
  unchanged -> last_verified only: african-union-commission-internship-programme, african-union-youth-volunteer-corps,
  eu-delegation-drc-subsidised-internship, noha-erasmus-mundus-humanitarian-action-2027, pan-african-university-scholarships,
  sciences-po-emile-boutmy-masters-2027, turkiye-burslari-2027, auc-african-graduate-fellowship-2027,
  french-african-foundation-young-leaders, ned-hurford-youth-fellows-2027 (deadline today, page unchanged).
  closed, wording changed: jim-leech (page: 'Applications for 2027 cohort are closed'), mcw-global (title now 'APPLICATIONS
  ARE CLOSED!'), obama-foundation-leaders ('Applications for the 2028-2029 Leaders Africa Program will open in Fall 2027').
  not re-readable: raisina (404), afox (403 to both readers), fao job page (JS only). east-africa-biodesign: official page
  still shows the 2025 cycle (no patch).

- Scout A returned 07:58: 1 new record (mozilla-foundation-fellowship-2027-2028), evidence patches fortis-fellowship-2027 and
  kectil-program-2027, 9 lead outcomes (3 leads left without outcome: Tsinghua Amgen, RC Trust, Summer Programs in Europe).
- Scout C started 07:47.

- 08:10 `scouts/orchestrator.json` written: 23 patches (steps 2-3), `judge.py check` 0 blocked, 3 review (fee-present on
  NOHA, Sciences Po, Gates: stored fees, unchanged). Scout D started 08:02.

- Judge J1 (orchestrator.json, 23 patches) started 08:20 on the full model, input `judge/input-J1.json`.
- Scout C returned 08:26: evidence patch humanresponse-erasmus-mundus-humanitarian-2027, 12 lead outcomes (2 exclusions).
- Scout D returned 08:27: evidence patch mastercard-foundation-associates-program, 12 lead outcomes (1 rejection, 2 exclusions).

## Next
- Scout E; J1 running. Then judges for A-E; then D, E. Finish re-verification (gates, isoc, maastricht, mcf-cambridge, eiffel,
  MWF, YALI, UN YPP, orange corners, stipendium hungaricum) and write scouts/orchestrator.json.
