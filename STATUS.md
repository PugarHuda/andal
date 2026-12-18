# Status

v0.2.0, working, still in development.

Done:
- gateway with repairs, retries, per-model failover, hedged requests, hash-chained ledger, traces;
- `raw`/`andal` A/B bench and report: pass rate, tokens and seconds per passed task, tool trajectory;
- offline `andal replay` of recorded upstream answers; `andal verify-ledger`;
- `andal fuzz`: 88 malformed outputs, 100% of repairable ones repaired, 0 unsafe promotions;
- trust gate with hash-chained receipts, validators pinned to their model; live Portal panel;
- doctor with `--apply` (writes per-model profiles);
- lint, project-wide, 7 rules tied to upstream issues; field run on 10 projects;
- 68 offline tests, CI;
- upstream: [openminion#1286](https://github.com/openminion/openminion/issues/1286) (closure judge null field), fix on a branch, waiting for maintainer go-ahead before the PR;
- Cortensor Portal feedback: `PORTAL_FEEDBACK.md`.

Next:
- Claude Haiku 5.5 control arm: code and tests done, not run live (needs API credit);
- more Portal runs when the network is healthier; each run appends, `andal report` re-derives;
- upstream issue for the late `min_scope` crash.
