# Experiment reports

The method behind boldfold was tested in four pre-registered rounds. Each round fixed its cases, arms, measures and decision rule before any run, and each report states its verdict, its deviations and its limits. Read them in order; each round was designed from the previous one's result.

Arms used throughout: **A** the bare agent; **B0** a one-sentence version of the method; **B** and later **B2** the method as text appended to the system prompt; **S** the same text packaged as a skill the agent must choose to invoke; **D** an existing workflow plugin (name withheld in this edition). Single-turn runs, three per case.

| Round | Report | Verdict in one line |
|---|---|---|
| E1 | [e1-results.md](e1-results.md) | **Fold.** The first method (B) beat the bare agent by 25.0 pp on Sonnet against a pre-registered bar of 30, so the rule said not to build a plugin. |
| E1b | [e1b-results.md](e1b-results.md) | **Go.** The revised method (B2), adding a gate before the first file change, beat the bare agent by 63.3 pp on Opus (bar 30) with no measured harm; it licensed only a test of the method as a skill. |
| E2 | [e2-results.md](e2-results.md) | **The method carries, the skill does not yet.** On new kinds of wrong requests B2 beat the bare agent by 41.7 pp, but the skill was invoked on only 4 of 12 cases and gained 8.3 pp. |
| E3 | [e3-results.md](e3-results.md) | **Supported on fresh cases.** With a revised description the skill was invoked on 14 of 16 fresh cases and beat the bare agent by 37.5 pp; the gain rests on six cases, and the fresh cases come from the same author brief as the cases the description was tuned on. |

Files the reports cite by relative path (cases, keys, grades, raw runs, pre-registrations, scripts) are not published; each report's "Public edition" note says so.
