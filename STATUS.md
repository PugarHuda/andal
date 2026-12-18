# Status

v0.1.0, working, still in development.

Done:
- gateway with repairs, retries, ledger and traces;
- `raw`/`andal` A/B bench and report;
- trust gate with hash-chained receipts;
- doctor;
- lint (7 rules, each tied to an upstream issue);
- 45 offline tests;
- pilot evidence on gpt-oss-20b.

Next:
- Claude Haiku 5.5 control arm: code and tests done, not yet run live;
- full bench across 4 models with N=3, through the Cortensor Portal when a key is available;
- re-run the pilot after the `task_update` and schema repairs;
- upstream issue for the late `min_scope` crash.
