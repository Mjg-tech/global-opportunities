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

## Next
- Scouts A and B, orchestrator re-verification (steps 2-3) in parallel.
