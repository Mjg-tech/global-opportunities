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

## Resume run (started 12:38 UTC)
- Found pushed: plan, `scouts/orchestrator.json` (23 patches; the "Next" list above was already done in it), scouts A-D.
  Not found: scout E, any verdict (`judge/verdicts-J1.json` is empty: J1 never wrote a verdict).
- Judge split re-cut into parts with fresh inputs: J1 = orchestrator patches 1-12, J2 = orchestrator patches 13-23,
  J3 = scouts A+B (3 records, 4 lead exclusions), J4 = scouts C+D (2 records, 5 lead exclusions), J5 = scout E.
- Order: scout E + J1, then J2 + J3, then J4 + J5 (two subagents at a time). Judges read pages with the gate's own
  reader (`oplib.fetch` + `visible_lines`), so their quotes pass `judge.py apply`.
- 12:55 Scout E returned (first pass): 0 new records, evidence-only patches global-leadership-challenge-2026 and
  nasser-fellowship-international-leadership, 12 lead outcomes (1 exclusion, 1 rejection). Only 2 of 8 phrases run and
  Global Shapers not tried: scout E sent back to finish them (appending to the same E.json).
- 13:10 Scout E second pass returned: all 8 phrases run, still 0 new records (everything found was closed, stored,
  reserved, or for other audiences). `judge/input-J5.json` built (2 evidence patches, 2 lead exclusions). J2 started.
- 13:15 Judge J1 returned: 12 verdicts (9 ACCEPT, 3 DOWNGRADE: eu-delegation, obama, sciences-po; potential_issues/action
  only), 48 quotes all found by `judge.py verify`. J3 (scouts A+B) started.
- 13:25 Judge J2 returned: 11 verdicts (6 ACCEPT, 4 DOWNGRADE: mcf-cambridge, mandela-washington, stipendium-hungaricum
  (potential_issues only) and 1 RETURN: internet-society-fellowship-2027 (timeline wording and review dates changed,
  enrolment closed 22 Nov so the action is stale). 47 quotes found. J4 (scouts C+D) started. The orchestrator corrects
  the ISOC patch in `scouts/orchestrator.json`; it is re-judged in J5 together with scout E.
- 13:35 ISOC patch rewritten in `scouts/orchestrator.json` (deadline_text, program_dates, action, eligibility_reason,
  first potential issue, notes) from the page read today; `judge/input-J5.json` rebuilt: E's 2 evidence patches + the
  corrected ISOC patch + E's 2 lead exclusions. J5 starts when J3 or J4 returns. When merging, J5's ISOC verdict replaces
  J2's RETURN.
- 13:45 Judge J3 returned: 3 RETURN (fortis and kectil: participation_fee funding line "Not covered" for a programme with no
  fee, kectil eligibility_reason contradicts the new UNKNOWN criteria; mozilla: employment criterion quote, language
  requirement (FAQ: run in English), airfare "Paid directly" stronger than the page), 4 lead exclusions CONFIRMED.
  J5 started. The orchestrator makes the correction pass on fortis/kectil/mozilla in `scouts/A.json` (re-judged in J6).
- 13:50 Judge J4 returned: humanresponse ACCEPT, mastercard-foundation-associates-program DOWNGRADE (potential issue: age
  18-35 from aggregators, organiser FAQ PDF says 18-34), 5 lead exclusions CONFIRMED. 20 quotes found.
- 14:00 Correction pass on the J3 RETURNs written in `scouts/A.json` by the orchestrator (fortis, kectil, mozilla; see the
  file's notes). `judge/input-J6.json` built; J6 re-judges the three. J5 still running.
- 14:10 Judge J5 returned: nasser DOWNGRADE (potential issue), 2 lead outcomes CONFIRMED (Hoffmann, One Future),
  global-leadership-challenge-2026 RETURN (first round: education criterion bundles the student/young-professional
  condition), internet-society-fellowship-2027 RETURN again (second round: application_process and overview still carry
  old dates, "free" not on a cited page) -> ISOC is left out this cycle (runbook: one correction round) and named in the
  report. GLC corrected by the orchestrator in `scouts/E.json`; J5 asked to re-read it into `judge/verdicts-J7.json`.
- 14:15 Audit packets written: `audit/input-A1.json` (20 items, rejected:no_opportunity_word) and `audit/input-A2.json`
  (20 items, rejected:not_opportunity), from `reports/audit-2026-12-sample.json` (drawn with --today 2026-12-07).
  Audit workers start after J6 and the GLC re-read; their parts go to `audit/verdicts-A1.json` and `audit/verdicts-A2.json`.
- 14:20 GLC re-read (J5 agent) -> `judge/verdicts-J7.json`: ACCEPT. Audit worker A1 started (J6 still running).
- 14:35 J6 returned: fortis, kectil, mozilla ACCEPT after correction. Verdicts merged into `judge/verdicts.json` (J1-J7, a
  later part replaces an earlier verdict for the same id). `judge.py apply`: accepted 21, downgraded 8, returned 1 (ISOC,
  second round), 0 blocked / quote_failed / refused / evidence_dropped -> `accepted.json` (29 records).
  `upsert.py`: 1 added (mozilla-foundation-fellowship-2027-2028), 28 updated, 7 evidence files written.
  `apply-leads`: 51 applied, 0 held. validate 0 errors (4 old warnings), 221 tests OK, `refresh.py --no-network` done.
  -> checkpoint 1 pushed. Audit workers A1 and A2 returned (verdict files in `audit/`).
## Next
- Report `reports/2026-12-07-research.md`, final commit `Research cycle 2026-12-07`.
- Audit: check A1/A2 items decided without opening the page, merge into `reports/audit-2026-12-verdicts.json`,
  `audit.py record --month 2026-12`, commit `Audit 2026-12`, then COMPLETE.md.
- 14:50 Report `reports/2026-12-07-research.md` written; final research commit `Research cycle 2026-12-07`.
## Next
- Monthly audit: re-check the A1/A2 items decided without opening the page, merge into
  `reports/audit-2026-12-verdicts.json`, `audit.py record --month 2026-12`, commit `Audit 2026-12`, then COMPLETE.md.
- 15:00 Monthly audit: verdicts merged into `reports/audit-2026-12-verdicts.json` (36 CORRECT, 3 UNCLEAR, 1
  FALSE_EXCLUSION: UNICEF Agora free courses), `audit.py record --month 2026-12` -> `reports/audit-2026-12.md`: 5% and 0%,
  no stratum above 10%, sources: nothing to change. Committed as `Audit 2026-12`.
