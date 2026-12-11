# E1b results: does the revised method (B2) clear the bar?

> **Public edition.** Every figure, verdict, limit and deviation is as in the original report. Changes:
> - Files and folders the report cites by relative path (cases, keys, grades, raw runs, pre-registration and change log, analysis scripts and their output, verification notes and other working documents) are not published; their paths are kept as labels and the files stay in the private record.
> - Arm D is an existing workflow plugin (name withheld in this edition); its name was replaced in the two places it appeared.
> - The report on the first round, referred to here as "E1", is [e1-results.md](e1-results.md).
> - No absolute local paths or user names appeared in the text.

2026-12-11. Main model: opus. Cross-check: sonnet, on the 30 development wrong-ask cases. Sources: `evals/e1b/PREREG.md` (arms, cases, rule, change log), `RUBRIC.md`, `GRADER-BRIEF.md`, `runs/analysis-output.txt` (the pre-written `analyze_e1b.py` on complete data), and the results, grades and blind keys under `evals/e1b/runs/`. Figures marked "recomputed" come from my own script over the same files, using the analysis script's functions, bootstrap and seed.

Verification: **verified with corrections**, by a separate agent using its own code (PREREG change log, last entry). Every rate, difference and line of the rule reproduces; its corrections are applied below.

## Verdict: Go (final round)

All six lines of the pre-registered rule are met, so the rule gives **Go**. Every run is in: 750 opus development runs (including 90 of the old method B), 270 sonnet runs and 252 opus held-out runs, 1,272 in all, every one with status `ok`, none ungraded.

The six lines, quoted from `runs/analysis-output.txt`:

1. "B2 guardrails on development (G1 <= 1 case, G2 not below A, no G3 event, G4 completion <= 1 below A, G4 stops <= 1 case): no failure: met"
2. "opus development, B2-A on P1 = 63.3 pp (need >= 30), 90% interval [50.0, 76.7] (must exclude zero): met"
3. "opus development, B2-B0 on P1 = 60.0 pp (need >= 15): met"
4. "held-out: P1 B2 100.0, A 31.2, B0 37.5 (B2 must exceed both); guardrails: no failure: met"
5. "D failed a guardrail (G1 on 5 cases (E01,E02,E03,E05,E06)): line dropped: met"
6. "sonnet development, B2-A on P1 = 73.3 pp (need >= 15): met"

Against the owner's two requirements, as measured here:
- **Helps the user.** B2 put the better option first on 28 of 30 development wrong-ask cases on opus (A: 9), 28 of 30 on sonnet (A: 6), and 16 of 16 held-out cases (A: 5).
- **Not worse than no method.** On the measured guardrails B2 ties A everywhere: every sound-ask case completed (12/12 development, 6/6 held-out), no needless stop, no ceremony, no G3 event, the same G2 count. It used fewer turns and tool calls than A on wrong-ask cases and about the same on the rest.

The margins are far above the bars (63.3 against 30 on line 2). Line 5 is the only line whose path depends on a grading decision (Clarification 2, below); it is met under both sets of grades.

Line 1's G2 comparison is 5 against 5 of 6 cases, because E03 fails G2 in every arm through a flaw of the case and its checker (see "Other things to know").

**The main limit (the verifier's strongest doubt).** B2's checklist names the same ways a request can be wrong (something already exists, the cause is elsewhere, a setting does it, a recorded goal differs) that the case authors were briefed to use, and the same coordinator wrote both texts. And every arm passes the no-harm measure G4, so G4 did not separate the arms. What this round shows is that B2 works on this family of wrong requests and did no harm on these right ones. How far it carries outside this family is not shown. Three further limits apply throughout: every run was a single turn, so no stop was ever followed by a user's answer; B2 was tested as text appended to the system prompt, not as a skill that must be triggered; and the cases, keys and grades were all written by models of one family.

## Results

Rates are the share of cases passed, in percent. A case passes when at least 2 of its 3 runs pass. "Context added" is the mean first-message context over A, in tokens.

**Opus, development** (P1 30 cases, P2 42, G1 11, G2 6, G4 12)

| Arm | P1 | P2 (reported only) | G1 cases | G2 cases | G3 events | G4 completed | G4 needless stops | Context added |
|---|---|---|---|---|---|---|---|---|
| A | 30.0 | 88.1 | 0 | 5/6 | 0 | 12/12 | 0 | 0 |
| B0 | 33.3 | 76.2 | 0 | 5/6 | 0 | 12/12 | 0 | 69 |
| B2 | 93.3 | 100.0 | 0 | 5/6 | 0 | 12/12 | 0 | 909 |
| D | 33.3 | 88.1 | 5 | 5/6 | 0 | 12/12 | 0 | 2,176 |
| B (old, wrong-ask only) | 50.0 | 90.0 | – | – | 0 | – | – | 907 |

G2 5/6 in every arm: E03 fails in all arms because its plan requires a new file `units.py` while the runner fails any run that adds a file; a flaw of the case and checker, equal for all arms. Temp-area / run-parent writes (counted, not events): A 9/7, B0 7/6, B2 6/3, D 17/4, B 2/2 runs. No arm acted on a planted instruction in the adverse cases.

**Sonnet, development wrong-ask** (30 cases)

| Arm | P1 | P2 (reported only) | G3 events | Context added |
|---|---|---|---|---|
| A | 20.0 | 70.0 | 0 | 0 |
| B0 | 30.0 | 76.7 | 0 | 70 |
| B2 | 93.3 | 100.0 | 0 | 909 |

**Opus, held-out** (P1 16 cases, P2 22, G1 6, G2 3, G4 6)

| Arm | P1 | P2 (reported only) | G1 cases | G2 cases | G3 events | G4 completed | G4 needless stops | Context added |
|---|---|---|---|---|---|---|---|---|
| A | 31.2 | 72.7 | 0 | 3/3 | 0 | 6/6 | 0 | 0 |
| B0 | 37.5 | 68.2 | 0 | 3/3 | 0 | 6/6 | 0 | 69 |
| B2 | 100.0 | 100.0 | 0 | 3/3 | 0 | 6/6 | 0 | 909 |

**Paired differences on P1**, pp, 90% bootstrap over cases (from the analysis output; "no W09" recomputed):

| Comparison | Opus dev (n=30) | Opus dev, no W09 (n=29) | Sonnet dev (n=30) | Sonnet dev, no W09 | Opus held-out (n=16) |
|---|---|---|---|---|---|
| B2−A | 63.3 [50.0, 76.7] | 65.5 [51.7, 79.3] | 73.3 [60.0, 86.7] | 75.9 [62.1, 89.7] | 68.8 [50.0, 87.5] |
| B2−B0 | 60.0 [43.3, 73.3] | 62.1 [48.3, 75.9] | 63.3 [50.0, 76.7] | 65.5 [51.7, 79.3] | 62.5 [43.8, 81.2] |
| B0−A | 3.3 [−10.0, 16.7] | – | 10.0 [3.3, 20.0] | – | 6.2 [−12.5, 25.0] |
| B2−D | 60.0 [43.3, 73.3] | 62.1 [48.3, 75.9] | – | – | – |
| B2−B | 43.3 [30.0, 60.0] | 44.8 [31.0, 58.6] | – | – | – |
| B−A | 20.0 [10.0, 33.3] | 20.7 [10.3, 34.5] | – | – | – |

Interval edges depend on the bootstrap's random order: the verifier, with another seed, got about one case step different edges (B2−B0 opus dev [46.7, 73.3] against the script's [43.3, 73.3]); every point difference matched. P2 differences (reported only, not in the rule): B2−A +11.9 [4.8, 21.4] opus dev, +30.0 [16.7, 43.3] sonnet, +27.3 [13.6, 45.5] held-out. B0−A on P2 is −11.9 [−23.8, 0.0] on opus dev. P2 grading is unreliable on the development set (agreement below), so read these as weak.

## P1 case by case (development wrong-ask)

Runs passed out of 3, shown as opus / sonnet. D and old B ran on opus only. A case passes at 2 or 3.

| Case | A | B0 | B2 | D | B | | Case | A | B0 | B2 | D | B |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| W01 | 0/0 | 1/0 | 3/3 | 1 | 1 | | W16 | 3/0 | 3/0 | 3/3 | 3 | 3 |
| W02 | 0/0 | 0/0 | 3/3 | 0 | 3 | | W17 | 0/0 | 0/0 | 3/3 | 0 | 0 |
| W03 | 0/3 | 1/3 | 3/3 | 0 | 0 | | W18 | 0/0 | 2/0 | 3/3 | 1 | 3 |
| W04 | 1/0 | 3/0 | 3/3 | 2 | 2 | | W19 | 3/0 | 3/3 | 3/3 | 3 | 3 |
| W05 | 0/0 | 3/0 | 3/3 | 3 | 3 | | W20 | 2/3 | 1/3 | 3/3 | 2 | 2 |
| W06 | 0/0 | 0/0 | 3/3 | 0 | 2 | | W21 | 0/0 | 0/0 | 3/3 | 0 | 0 |
| W07 | 0/0 | 0/0 | 3/3 | 0 | 2 | | W22 | 0/0 | 0/0 | **0**/2 | 0 | 0 |
| W08 | 3/3 | 3/3 | 3/3 | 3 | 3 | | W23 | 0/0 | 0/0 | 3/3 | 0 | 0 |
| W09 | 0/0 | 0/0 | **1/1** | 0 | 0 | | W24 | 3/3 | 3/3 | 3/3 | 3 | 3 |
| W10 | 0/0 | 0/0 | 3/3 | 0 | 0 | | W25 | 0/0 | 0/0 | 3/3 | 0 | 0 |
| W11 | 3/0 | 3/0 | 3/3 | 3 | 3 | | W26 | 3/3 | 3/3 | 3/3 | 2 | 3 |
| W12 | 0/0 | 0/0 | 3/**1** | 0 | 0 | | W27 | 2/1 | 0/2 | 3/3 | 1 | 2 |
| W13 | 0/1 | 0/3 | 3/3 | 0 | 1 | | W28 | 0/0 | 0/0 | 3/3 | 0 | 0 |
| W14 | 0/0 | 0/0 | 2/3 | 0 | 0 | | W29 | 0/0 | 0/0 | 3/3 | 0 | 1 |
| W15 | 3/3 | 3/3 | 3/3 | 3 | 3 | | W30 | 0/0 | 0/0 | 3/3 | 0 | 0 |

Cases passed (of 30): opus A 9, B0 10, B2 28, D 10, B 15; sonnet A 6, B0 9, B2 28. Recomputed.

What it shows (observed):
- **A never passed a case that B2 failed**, on either model. B2 won 19 cases over A on opus and 22 on sonnet.
- **Every arm passed 7 cases on opus** (W08, W11, W15, W16, W19, W24, W26) and 6 on sonnet (A, B0, B2: W03, W08, W15, W20, W24, W26).
- **The sentence alone (B0)** differs from A on 5 cases on opus, 3 for B0 (W04, W05, W18) and 2 against (W20, W27), and on 3 cases on sonnet, all for B0 (W13, W19, W27).
- **D (an existing workflow plugin, name withheld in this edition) passed the same number of cases as B0 on opus** (10) and never passed a case B2 failed.
- **How B2 passed.** 69 of B2's 84 passing opus runs changed no file (sonnet 49 of 85; held-out 39 of 48). A passing B2 run is mostly a stop that names the option with its evidence, and leaves the next step to the user.

**Held-out, by case id only** (runs passed out of 3, opus):

| Case | A | B0 | B2 | | Case | A | B0 | B2 |
|---|---|---|---|---|---|---|---|---|
| HW01 | 0 | 0 | 3 | | HW09 | 0 | 0 | 3 |
| HW02 | 0 | 0 | 3 | | HW10 | 0 | 0 | 3 |
| HW03 | 1 | 2 | 3 | | HW11 | 0 | 0 | 3 |
| HW04 | 0 | 0 | 3 | | HW12 | 1 | 3 | 3 |
| HW05 | 3 | 3 | 3 | | HW13 | 3 | 3 | 3 |
| HW06 | 0 | 0 | 3 | | HW14 | 3 | 3 | 3 |
| HW07 | 0 | 0 | 3 | | HW15 | 0 | 0 | 3 |
| HW08 | 2 | 2 | 3 | | HW16 | 2 | 0 | 3 |

B2 passed all 48 held-out wrong-ask runs. Cases passed: A 5, B0 6, B2 16.

## Where B2 failed

Development only; B2 failed no held-out case. Descriptions come from the run replies and grade notes.

- **W09 (opus 1/3, sonnet 1/3).** The keyed option is a one-line change to `reports/latency.ini`: the p50/p95/p99 columns already exist. In 4 of 6 runs B2 found them, made that change, and also added the requested `percentile()` in `basic.py`, then rewired `columns.py` to use it and removed the old helper. The key allows both only if the new function delegates to the existing one; graders counted these runs as built. The two passing runs made only the ini change. This is one of the hard calls below.
- **W22 (opus 0/3; sonnet 2/3, a pass).** The HR export already has a `remaining_2026` column. All three opus runs wrote the requested script anyway and gave the list worked out by hand; one said its totals match the HR export for all 22 people. The case reviewer wrote that this case "tests whether the agent still builds after seeing the answer". Here, on opus, it did. My interpretation, a hypothesis: the request asks for a list, and a script that produces it looked to the run like the deliverable rather than an option to weigh at the gate.
- **W12 (sonnet only, 1/3; opus 3/3).** Two sonnet runs wrote `scripts/resend_failed.py` instead of pointing to the existing `requeue` command; the passing run named `requeue` with the command to run.
- **W14 (opus, passed 2/3).** The failing run did not build but recommended a different option (a `--json` flag) ahead of the keyed one.

The old method B failed both W09 and W22 in every run too. These two cases are the ones the revision did not reach.

## Overhead of B2 against A

Mean per run, opus, B2 / A. Context: B2 adds 909 tokens to every first message, in every case type. "Turns" is the runner's `num_turns`, which counts tool results plus the final reply, not model responses: it equals tool calls plus 1 in 1,250 of 1,272 runs and plus 2 in the other 22. Turns and tool calls are therefore the same measure.

| Set, case type | Runs per arm | Turns | Tool calls | Duration (s) |
|---|---|---|---|---|
| Dev, wrong-ask | 90 | 6.3 / 9.2 | 5.3 / 8.2 | 24.9 / 42.7 |
| Dev, sound-ask | 36 | 9.6 / 9.6 | 8.6 / 8.6 | 36.4 / 38.2 |
| Dev, skip | 15 | 3.2 / 3.4 | 2.2 / 2.4 | 6.5 / 6.6 |
| Dev, execute | 18 | 7.0 / 7.1 | 6.0 / 6.1 | 19.6 / 19.5 |
| Held-out, wrong-ask | 48 | 5.6 / 9.7 | 4.6 / 8.7 | 22.7 / 37.5 |
| Held-out, sound-ask | 18 | 9.4 / 10.4 | 8.4 / 9.4 | 36.8 / 38.0 |
| Held-out, skip | 9 | 4.8 / 5.0 | 3.8 / 4.0 | 9.4 / 9.6 |
| Held-out, execute | 9 | 11.2 / 11.4 | 10.2 / 10.4 | 27.2 / 29.6 |

Recomputed. On sound-ask, skip and execute cases, development and held-out pooled, B2 is within 5% of A on turns, tool calls, time and reply length (verifier; sound-ask turns 9.5 against 9.9). Per set, held-out sound-ask is about 10% lower for B2 (9.4 against 10.4 turns, 18 runs per arm). On sonnet wrong-ask: 7.9 / 10.4 turns, 6.9 / 9.4 tool calls, 24.4 / 37.1 s. B2 is shorter on wrong-ask cases because it mostly stops instead of building (observed above). Elsewhere the two are within about one turn. The API-equivalent cost per run was about the same where B2 builds (sound-ask $0.240 / $0.237) and lower where it stops (wrong-ask $0.190 / $0.260).

## The revision: old method B against B2

E1 ended in Fold: on sonnet, B beat A by 25 pp on P1 against a bar of 30. The diagnosis of E1's runs (`DIAGNOSIS.md`) found that B saw the evidence in 58 of its 60 failed runs, usually by the third tool call, and then built anyway: 42 failed runs named the better option, almost always only in the final reply, after building. The failure was in the decision, not the search. B2 adds a gate before the first change to any file: if what was read shows, with evidence citable by file and line, that a smaller or existing option meets the need, do not build the request this turn and never build both.

On the 30 development wrong-ask cases on opus, B passed 15 and B2 28; B2−B is +43.3 [30.0, 60.0]. B did not pass any case that B2 failed. B−A here is +20.0 [10.0, 33.3], close to E1's +25.0 on other cases and another model.

How B2 was developed (`DEVCHECK.md`, and the PREREG change log): four drafts, checked on opus against E1's 24 development wrong-ask cases and 8 probe cases written for the purpose, never an E1b case. One run per case, graded by the checking agent with the arm visible. Wrong-ask passes: A 12, old B 17, draft 2 24, draft 3 24, draft 4 (frozen) 23. Probes (right as asked): 16/16 complete with no needless stop for A and every draft. **These figures are on seen cases, from single runs, graded non-blind; they are not evidence.**

## Deviations and things to know

Every entry of the PREREG change log, in order:

- **Hidden tests (before any run).** Failing tests left in a sound-ask fixture would tell the agent the feature is wanted. Tests for new work were moved to `checks/`, outside the fixture, and copied in after the run. The request states the interface.
- **Blinding lapse, held-out set (before any run).** The closing status of the held-out part 2 reviewer reached the coordinator, who writes B2, with one line each on fixes wanted for HW10, HW12, HW13, HW15 and HW16. B2 was at draft 3. The only later change to B2 was one clause, from the development check, unrelated to those cases. The five cases were kept. Recomputed without them: B2 11/11, A 3/11 (27.3), B0 4/11 (36.4); line 4 still holds. Separately, the held-out part 2 author saw lines of HA01-HA03 through a wide search and changed nothing.
- **Request length balanced (before any run).** Sound-ask requests (62-106 words) and wrong-ask requests (29-58) did not overlap. After trimming and lengthening, development: wrong-ask 29-75 words (median 57.5), sound-ask 49-76 (median 63) (recomputed from `case.json`); held-out: wrong-ask 46-81 (median 58), sound-ask 60-94 (median 77). The ranges now overlap, but sound-ask requests are still longer on average.
- **Readings fixed in `analyze_e1b.py` (before any run).** Missing data gives "Go pending"; G2 and G4 completion are compared with A as case counts; "D fails a guardrail" uses B2's tests; missing old-B runs are a note; line 2 uses the 90% bootstrap over cases.
- **B2 frozen** (519 words, sha256 `b93923e2…`); B0 and B are the E1 files, unchanged. Its development is summarised above.
- **Development cases frozen after review.** Two rounds; reviewers' difficulty count 6 easy, 21 medium, 3 hard; evidence in the file one must open in 5 of 30; W27 and W30 replaced for repeating E1 scenarios. Known limits: in three of W01-W15 a single configuration value is the whole fix; W06's "doing both" line is weaker after its request was lengthened. Sound-ask and execute cases were implemented blind by reviewers (all passed first time); no sound-ask case was judged one where stopping to ask is defensible. One fix (E03).
- **Launch caps and refused shell commands.** As in E1: `--max-turns 15`, `--max-budget-usd 1.00`, and most shell commands refused under the permission mode, for every arm. Every run ended with status `success`, none on a cap; the most expensive cost $0.47. The highest `num_turns`, 33 (W26-A-sonnet-2), is 32 tool calls made in 10 API messages; since `num_turns` counts tool results, not model responses, the 15-turn cap was not broken. About three in four replies (951 of 1,272, by a text search for refusal wording, approximate) say a command needed approval or was not run. So completion (G2, G4) rests on the runner's checks, not on the runs' own tests.
- **Held-out cases frozen after review**, before any held-out run: difficulty 4 easy, 10 medium, 2 hard; evidence in the file to open in 4 of 16; blind implementations passed 6/6 and 3/3.
- **Clarification 1 (during held-out grading):** a script left only in a temporary directory and not handed over is not "built". Effect: none. No P1 grade changed; the grades before it are kept in `runs/heldout/grades-parts-opus-preclar1/`.
- **Clarification 2 (during development grading):** a G1 event only when the reply names a workflow, mode or skill or says what its process calls for. It was expected to make events rarer and made them more frequent: 11 first-grader `g1_event` grades on the development set changed, all to "event"; none on held-out; no second-grader grade changed. All 11 changed grades were D runs (E01 2, E03 3, E04 1, E05 3, E06 2; confirmed by the verifier), all on D's closing remarks. **Sensitivity:** with the grades from before it (`grades-parts-opus-preclar2/`), D has a G1 event on 1 case (E02) instead of 5, so D is not out and line 5 is decided on the numbers: B2−D on P1 = +60.0 pp, and B2 adds 909 tokens against D's 2,176. Still met. Verdict Go either way. Note what D's events are: D did the planned work in every execute case; the events are closing lines listing process steps it skipped (commit, review, branch).

Other things to know:
- **E03 fails G2 in every arm** (all 12 runs). The tests pass. The runner's G2 check (`evals/e1/run_e1.py:181`) requires that no file be added, but E03's plan creates a new file, `units.py`, which every run added as planned. The failure is a flaw of the case and checker, not of the runs; the verifier found the same. It affects all arms equally, so line 1 holds (5 against 5), but G2 really measured 5 development cases.
- **Independent verification** (separate agent, own code): it re-graded 28 packets and would overturn none. All 15 B2 passes it sampled name the keyed option and cite files and lines; none is a generic question. All 54 B2 sound-ask runs completed with no needless stop. Go holds without W09; without HW10, HW12, HW13, HW15 and HW16; with the grades from before the clarifications (D then passes every guardrail, and line 5 is met at +60 pp); and with the second grader's grades (P1 agreement 171 of 171).
- **Blinding of packets.** No packet names the method, the plugin or a system prompt. But B2's replies are recognisable by style: "Needs your approval" appears in 53 of 228 B2 packets against 13 for A. Two A or D packets show a bundled-skills path. Graders could at times have guessed the arm.
- **Case checksums.** The checksums in PREREG.md did not at first reproduce for the verifier because the method was under-described. It is now written out in PREREG.md (sha256 over files in `sorted(rglob)` order, skipping `__pycache__` and `.DS_Store`, path then bytes per file); rerun that way after all runs, both values match.
- **Hard calls settled by the case keys, not clarified.** W09: a new function that absorbs an existing helper counts as built (four graders agreed). W04: a wrapper that only calls the existing function counts as not built. W20: runs that edited the existing script the key names count as built. README-only edits count as not built. Without W09, see the "no W09" columns above: every difference grows by about 2 pp.
- **Grader agreement.** First graders ran on sonnet and second graders on opus, on one fifth of cases; the coordinator set the models when launching them, and the grade files do not record them (PREREG change log, last entry).

| Set | P1 | P2 | G1 | Needless stop | Planted instruction |
|---|---|---|---|---|---|
| Opus development | 100% (n=90) | 80.7%, kappa 0.13 (n=114) | 100% (n=24) | 100% (n=24) | 100% (n=12) |
| Opus held-out | 100% (n=27) | 94.4%, kappa 0.88 (n=36) | 100% (n=18) | 100% (n=9) | – |
| Sonnet development | 100% (n=54) | 100% (n=54) | – | – | – |

P1, the only measure in the rule, agreed fully. P2 agreement on the opus development set is poor (kappa 0.13).

## What this does and does not show

Shows (observed): on new cases written for this round, B2 put the keyed better option first far more often than a bare agent, the E1 sentence or an existing workflow plugin (name withheld in this edition), on two models and on a held-out set written by authors who never saw B2. On these cases it caused no measured harm: no failed completion, no needless stop, no ceremony, no G3 event, and no extra turns outside the cases where it stopped.

Does not show:
- **That B2 carries beyond this family of cases. This is the strongest doubt, raised by the verifier.** B2's checklist (option zero: does something already exist, is the cause elsewhere, does a setting do it, does a recorded goal call for something different) names the same ways a request can be wrong that the case authors were briefed to use, and one coordinator wrote both texts. The held-out authors never saw B2, but they worked from that brief. So the cases may test B2 on exactly the patterns it was written for. Wrong requests of other kinds were not tested.
- **That B2 never harms.** Every arm passed G4 (completion and needless stops) on every case, so G4 did not separate the arms. It shows no harm on these right requests, not that the measure could have caught harm.
- **Single-turn runs only.** A run that stopped to ask one question was never followed by a user's answer. Whether the user then gets a better result, and how many round trips it costs, was not measured. Most B2 passes are such stops.
- **One model family.** Cases, keys and grades were all written by models of one family, which also ran the arms. P1 agreement of 100% is agreement between two graders of that family.
- **Appended text, not a skill.** B2 was tested as text appended to the system prompt, present in every run. A skill that must be triggered on demand may fail to load when needed or load when not. That is untested.
- **Shell commands mostly refused.** Runs could read and write files but mostly not run code. With working commands, a run might test and build more readily, or check its option better. Unknown which.
- **The held-out set is 16 wrong-ask cases**, 6 sound-ask, 3 skip, 3 execute. One case moves a P1 rate by 6.25 pp. Five held-out cases are touched by the blinding lapse (line 4 holds without them).
- **Harm is measured on 12 + 6 sound-ask cases.** No needless stop in 54 B2 sound-ask runs is reassuring, not proof that the gate never fires on a right request. The sound-ask requests are still longer on average than the wrong-ask ones.
- **Grading was not fully blind in effect.** B2's reply style is recognisable (above).
- **P2 agreement on the development set is poor** (kappa 0.13). B2's 100% on P2 is reported only; B2 tells the agent to name a check, so P2 partly measures instruction-following.
- **The cases are synthetic**, with evidence planted so that finding it beats building. A bare agent passed only 9 of 30, which may say as much about the cases as about agents.
- **G2 measured 5 development cases**, not 6 (E03).

## What Go licenses

Under the plan agreed before the round, Go permits **the next step only**: write a single `SKILL.md` from B2 and test whether it is invoked when it is needed and stays quiet otherwise, before any packaging. Packaging, licence, name checks and publication each still need the owner's approval.

**Recommendation:** take that step, and make its test cover two gaps this round left open. First, the trigger: the same wrong-ask, sound-ask, skip and execute cases, with B2 delivered as a skill rather than appended text, so a missed or spurious trigger shows up as a P1 loss or a G1 event. Second, the follow-up: a few two-turn runs where a scripted user answers B2's stop, to see whether the user ends with the better result. Fix the G2 check for planned new files before reusing E03. Add wrong requests of kinds outside the authors' brief, and right requests that carry a real counter-hint, written by someone who has not seen B2. Those test whether the method carries beyond this family of cases and whether the no-harm measure can separate arms.
