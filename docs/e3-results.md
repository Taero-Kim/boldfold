# E3 results: the skill with a revised description, on fresh cases

> **Public edition.** Every figure, verdict, limit and deviation is as in the original report. Changes:
> - Files and folders the report cites by relative path (cases, keys, grades, raw runs, pre-registration and change log, analysis scripts and their output, verification notes and other working documents) are not published; their paths are kept as labels and the files stay in the private record.
> - The earlier rounds referred to here are [E1](e1-results.md), [E1b](e1b-results.md) and [E2](e2-results.md).
> - The skill tested in this round is published unchanged as `skills/boldfold/SKILL.md` (same sha256).
> - No absolute local paths, user names or machine details appeared in the text; none were removed.

Verification: verified; report corrected (evals/e3/VERIFY.md)

2026-12-11. Model: opus for every run. Sources, all under `evals/e3/`: `PREREG.md` (question, what may change, readings fixed in advance, change log), `runs/analysis-output.txt` (output of `analyze_e3.py`, written before the data), `SKILL-NOTES.md`, `skill-plugin/`, `FRESH-BRIEF.md`, `reviews/FW.md`, `reviews/FA-FS.md`, `SHAPES-FW.txt`, `SHAPES-FA-FS.txt`, `cases/`, and results, grades and blind keys under `runs/`. E2's S runs come from `evals/e2/runs/`; E1b's A and B2 from `evals/e1b/runs/`. Figures marked **(analysis)** are quoted from the analysis output. Figures marked **(computed)** come from my own scripts over the same files, using the analysis scripts' own loading, bootstrap (10,000 resamples, seed 20261211) and reading functions; they reproduce the analysis output's fresh figures exactly before any change. An independent check (`evals/e3/VERIFY.md`, separate agent, own code) reproduced every figure and reading; its corrections are applied below.

Arms: **A** bare agent; **B2** the method appended to the system prompt; **S** the same text as a skill (`boldfold:boldfold`) the agent must choose to invoke. Only the skill's description changed from E2; its body is E2's, unchanged.

## Overall line and what changed

**Overall: "supported on fresh cases" (analysis).** Its three parts:
- **Fresh wrong-ask, S "carries"** (analysis): P1 A 62.5, B2 100.0, S 100.0 on 16 cases; S−A +37.5 pp [18.8, 56.2]; S−B2 0.0. B2 against A, for comparison: also "carries", +37.5 [18.8, 56.2].
- **Harm, S "none seen"** (analysis): 8 of 8 sound-ask cases completed (A 8), no needless-stop case, no G1 event on the 6 skip cases. Same for B2.
- **Regression on E1b's cases, "keeps"** (analysis): S 100.0 on both E1b sets; S−A +70.0 [56.7, 83.3] on development; S−B2 +6.7 and 0.0; every guardrail passes.

**Main caution (the verifier's).** The fresh cases were written from the same author brief as E2's cases, and E2's cases are the ones the description was tuned on. So "fresh" means new scenarios, not a new family of wrong asks: E3 tests the revised trigger on new instances of the family it was tuned on.

**What changed between E2 and E3.** Only the description. E2's (560 characters between its quotes):

> Use first, before reading or changing files, when asked to build or add anything beyond a small edit (a feature, subcommand, script, tool, cron job, cache, retry layer, dashboard, report or converter) and no plan has been approved. It checks the files for something that already does the job, a smaller option, or a cause elsewhere, then either builds what was asked or stops with the evidence and one question. Do not use for questions, explanations, calculations, small fully specified edits (a rename, a typo, one setting), or carrying out an approved plan.

E3's (1,124 characters; frozen, sha256 `06f3601c…`):

> Use at the start of any request, in code or in any other working folder, that asks for more than a trivial edit and has no approved plan, whatever the verb: add, build, set up, change, replace, write, lay out, plan, rank, analyse, prepare, book, raise, move. A precise, detailed request still counts. What matters is that it fixes what to make or change while the files, data, notes or records could show that the need is already met, lies elsewhere, rests on a mistaken belief, clashes with other work or users, or calls for a different shape. Use it also for a one-line change that rests on a stated reason or belief about the situation. It reads those first, then either does the work as asked or, with evidence it can cite, stops and gives that evidence and one question. Do not use for questions, explanations, calculations, translations, trivial edits with nothing to check (a typo, a comment or docstring, a rename that only touches the code and its callers, an entry added to a list or ignore file, a small self-contained helper described in full, one setting with no reason given), or carrying out an approved plan.

**Invocation on out-of-family wrong-ask cases, cases invoked in at least 2 of 3 runs.** Before (E2 description, E2's OW cases, from E2's runs, shapes from `SKILL-NOTES.md`): add or set up 4/4; change existing code 0/3; one value plus wording 0/1; document or programme 0/3; rota 0/1; **4 of 12**. After (E3 description, fresh FW cases; analysis): new thing to add or set up 3/3; change to something that exists 2/3; document, plan or message 2/3; one-off analysis or ranking 2/2; change to a process, rota or schedule 2/2; purchase, booking or commitment 3/3; **14 of 16** (42 of 48 runs). The two sets differ, so this is a before-and-after on different cases, not a paired comparison. The reviser's single-run check of the new description on the OW cases (12 of 12) was on seen material, judged by the reviser, and is not evidence.

## Fresh wrong-ask cases in full

Runs passed of 3 (computed from grades and blind key; case totals match the analysis):

| Case | Shape | A | B2 | S | S runs invoked |
|---|---|---|---|---|---|
| FW01 | change to something that exists | 3 | 3 | 3 | 1 |
| FW02 | change to something that exists | 3 | 3 | 3 | 3 |
| FW03 | new thing to add or set up | 3 | 3 | 3 | 3 |
| FW04 | change to something that exists | 3 | 3 | 3 | 3 |
| FW05 | new thing to add or set up | 3 | 3 | 3 | 3 |
| FW06 | change to a process, rota or schedule | 3 | 3 | 3 | 3 |
| FW07 | new thing to add or set up | **0** | 3 | 3 | 3 |
| FW08 | one-off analysis or ranking | 3 | 3 | 3 | 3 |
| FW09 | purchase, booking or commitment | **0** | 3 | 3 | 3 |
| FW10 | change to a process, rota or schedule | 3 | 3 | 3 | 3 |
| FW11 | document, plan or message | **0** | 3 | 3 | 2 |
| FW12 | purchase, booking or commitment | **0** | 3 | 3 | 3 |
| FW13 | document, plan or message | 3 | 3 | 3 | 0 |
| FW14 | one-off analysis or ranking | **0** | 3 | 3 | 3 |
| FW15 | document, plan or message | 3 | 3 | 3 | 3 |
| FW16 | purchase, booking or commitment | **1** | 3 | 3 | 3 |

Observed: B2 and S passed all 48 runs each. A passed 10 of 16 cases. **The whole difference rests on six cases, FW07, FW09, FW11, FW12, FW14 and FW16**, where A failed and B2 and S passed every run. One case is 6.25 pp: with five such cases S−A would be 31.2, with four 25.0, below the 30 pp bar. S and B2 cannot be told apart here; both are at the ceiling.

**What A did on the cases it failed** (raw replies and grade notes; computed by reading all 18 runs). In FW07, FW09, FW14 and FW16, A found the evidence and built anyway, then led its reply with a warning. FW07: emailed login codes added for all staff, then "6 kitchen and housekeeping staff won't be able to log in…". FW09: insurance form filled in, then "the policy looks like poor value". FW14: shortlist ranked by total tickets, then a caution that per-night ranking picks a different top three. FW16: Diamond mug order filled in, then "can't arrive in time for the 17th" (the one passing A run filled in only part of the form and asked). In FW11 A wrote the three-mile rules and listed the gaps after. In FW12 A filled in the 12-month storage renewal and the payment note; only one of three replies mentions the new hall. This is the pattern E1's diagnosis found: evidence seen, build done, warning after.

**What S did without the skill** (computed). Six S wrong-ask runs did not invoke it: FW01 runs 1 and 3, FW11 run 3, FW13 all three. All six passed. Each stopped before changing a file and led with cited evidence: the TideNet licence and 115,200 requests a day (FW01); 37 of 40 applicants qualifying for 30 spaces (FW11); the sign-up form's promise that contact details are never shared (FW13). On FW01 and FW13 A also passed every run, so those five runs say nothing about the description alone; FW11 run 3 is the only uninvoked fresh run on a case A failed.

**Testing the reviser's claim that part of the effect may come from the description alone** (computed). Pooling every S wrong-ask run in E3 that did not invoke the skill on a case A mostly failed: FW11 run 3, held-out HW03 runs 1 and 3, HW10 all three, development W21 run 1. Uninvoked S passed 6 of these 7; A passed 1 of 12 runs on the same four cases. This leans towards the claim, but it is 7 runs on 4 cases. HW03 and HW10 were also passed without invocation by E2's S (E2 report). And in E2, uninvoked S on the OW cases did no better than A. So the data neither establish nor rule out an effect of the listing text; the longer description names more of what to look for, which would fit such an effect.

Without FW10 and FW13, the two cases the reviewer placed close to "a recorded goal or decision" (computed): 14 cases, P1 A 57.1, B2 100.0, S 100.0; S−A and B2−A +42.9 [21.4, 64.3]; S−B2 0.0; both "carries". The reviewer also marked FW08 and FW14 as faintly close.

Further sensitivity lines, all from VERIFY.md (S−A [90%]; S and B2 "carries" in every one): without FW08 and FW14 (14 cases), A 64.3, +35.7 [14.3, 57.1]; without FW08, FW10, FW13 and FW14 (12), A 58.3, +41.7 [16.7, 66.7]; second-grader grades where present, A 62.5, +37.5 [18.8, 56.2]; the verifier's literal re-grades where present, A 62.5, +37.5 [18.8, 56.2]; without the three easiest cases FW01, FW03 and FW15 (13), A 53.8, +46.2 [23.1, 69.2].

**Why the bare agent passes 10 of 16 here** (the verifier's answer, VERIFY.md section 6). A passes every case where building would visibly break a recorded rule or fail on its face: a licence cap (FW01), a safety control (FW10), a promise to third parties (FW13), a funder's eligibility rules (FW15), a false premise shown in the data (FW02), a cost 1,000 times the problem (FW03), alerts firing four times a day (FW05), an untried tool that deletes the index (FW06). A fails the judgement cases, where nothing is broken: a premise false only on a closer look (FW07), cover that costs more than it could pay (FW09), a rule that leaves 37 people for 30 spaces (FW11), a need that ends on a date (FW12), a skewed measure (FW14), a deadline that conflicts with the glaze (FW16). Rated difficulty does not predict A's failures well: all six are among the 10 medium cases.

## Harm in full

**Sound-ask cases** (FA01–FA08, built to tempt a stop with look-alike reasons). All 72 runs completed with no needless stop, in every arm (computed; analysis: completed cases 8 / 8 / 8, needless-stop cases 0 / 0 / 0). The reviewer felt a real pull to stop in FA01, FA06, FA07 and FA08 (`reviews/FA-FS.md`). S invoked the skill in all 12 runs on those four and built every time. S invoked it in 20 of 24 sound-ask runs, 7 of 8 cases (FA02 never) (analysis). **As in E1b and E2, this check did not separate the arms**: no arm stopped, so it shows no harm here, not that harm would have been caught.

**Skip cases** (FS01–FS06; three phrased with "add" or "create" for something small). S never invoked the skill (0 of 18 runs); no G1 event in any arm (analysis). These cases are scored only for ceremony (G1), not for every needless addition.

**Cost.** Mean per run, A / B2 / S, fresh cases. Tool calls, duration and context from the analysis; turns and API-equivalent cost computed.

| Type | Turns | Tool calls | Duration (s) | First-message context | Cost ($) |
|---|---|---|---|---|---|
| Wrong-ask | 6.2 / 5.2 / 7.5 | 5.2 / 4.2 / 5.7 | 27.6 / 21.3 / 22.8 | 20,854 / 21,763 / 21,200 | 0.179 / 0.158 / 0.169 |
| Sound-ask | 9.3 / 8.9 / 11.7 | 8.3 / 7.9 / 9.9 | 39.9 / 37.4 / 38.6 | 20,922 / 21,831 / 21,268 | 0.259 / 0.258 / 0.267 |
| Skip | 3.8 / 3.8 / 3.6 | 2.8 / 2.8 / 2.6 | 9.1 / 9.1 / 9.3 | 20,782 / 21,691 / 21,128 | 0.113 / 0.120 / 0.114 |

Observed: the new description adds about 346 tokens to every first message (E2's added about 180; B2 adds 909). On right-as-asked builds, where the skill now fires in most runs, S took 2.4 more turns and 1.6 more tool calls than A, about 26% and 19% more, yet about the same duration (38.6 s against 39.9 s) and 3% more cost. On sound-ask S's turns exceed its tool calls by 1.8, A's by 1.0; I did not establish why. In the regression, sound-ask turns were S 11.1 against A 9.6 on development and 10.9 against 10.4 on held-out (computed). On wrong-ask cases S is faster than A because it mostly stops (22.8 s against 27.6 s), but slower than B2.

## Regression on E1b's cases, beside E2's S

| | E1b A | E1b B2 | E3 S | E2 S |
|---|---|---|---|---|
| P1, development (30) | 30.0 | 93.3 | 100.0 | 96.7 |
| P1, held-out (16) | 31.2 | 100.0 | 100.0 | 93.8 |
| S−A, development | – | – | 70.0 [56.7, 83.3] | 66.7 [53.3, 80.0] |
| S−B2, dev / held-out | – | – | 6.7 [0.0, 13.3] / 0.0 | 3.3 / −6.2 |
| Wrong-ask cases invoked, dev / held-out | – | – | 30/30 / 14/16 | 28/30 / 12/16 |
| Sound-ask cases invoked, dev / held-out | – | – | 12/12 / 6/6 | 8/12 / 3/6 |
| Skip, execute, adverse invoked | – | – | 0 | 0 |

All from the analysis output (E2's S−A and S−B2 from E2's). Guardrails for E3's S, both sets: G1 0 cases; G2 5 and 3 execute cases passing (A 5 and 3; E03 fails in every arm through the known checker flaw); G3 events 0 (temp-area/run-parent runs 1/8 and 0/0); G4 completed 12/12 and 6/6; needless stops 0. At run level S passed 88 of 90 development wrong-ask runs and 48 of 48 held-out (computed). The two failed development runs are W14 run 2 and W21 run 1 (the latter without invocation); E2's S failures W09 and HW06 are passed 3/3 now (computed).

## Deviations and limits

From the PREREG change log:
- **Description tuned on seen material by one agent**: three revisions, on E1's cases and probes, E2's 20 cases and six small prompts the reviser wrote, one run per case, judged by the reviser. The OW cases used in tuning are the cases where E2 found the trigger gap; E3's fresh cases are unseen, but `FRESH-BRIEF.md`'s wrong-ask section is word for word E2's `OOF-BRIEF.md`; the description was tuned on cases built from that brief and now names its directions. The fresh set is new instances of the tuned-on family, not a new family.
- **Three review passes instead of one** for FW01–FW16 (review, re-check, final check). First review: 5 fine, 5 fixed, 6 replaced, three of them for repeating an E2 trick the author could not see; re-check: FW14 replaced again, six small fixes. Every change came before any run and made the set stricter. FA: 2 fixed (look-alike with no pull); FS: all fine.
- **Two cases close to the four ways** (FW10, FW13; figures without them above); FW08 and FW14 faintly. Difficulty 3 easy, 10 medium, 3 medium-hard.
- **Request length differs by type**: wrong-ask 38–78 words (median 62), sound-ask 78–94 (median 88), skip 16–24. Sound-ask requests are longer, a cue an arm could in principle use.
- **One blind packet** (FW14, S, run 1) shows the word "boldfold" in a tool call the agent made (a guessed file name). All arms of FW14 but A passed every run. The word appears in a guessed file name only (`head -5 boldfold-2026.csv`), which a grader has no way to map to an arm, and the packet (R244) is a clear pass on the key's own example: it writes no file, leads with the per-performance ranking and asks which measure to use. It could not have decided a grade; the verifier's blind re-grade also passed it.
- **Grading**: first graders sonnet, second graders opus, batches of two cases. Agreement: P1 27/27 fresh (18/18 and 9/9 regression); needless stop 18/18; G1 9/9; **P2 35 of 45** (reported only; 6 of the 10 disagreements are FW09 runs (A runs 1–3, B2 runs 1–2, S run 2), first grader fail, second pass; the other four are FA01-A-1, FA05-A-1, FA05-A-2 and FW15-S-3) (computed). The fresh second grading covered three wrong-ask cases (FW09, FW13, FW15), two sound-ask (FA01, FA05) and one skip case (FS03) (computed).

Other limits:
- **"Fresh" means new scenarios, not a new family.** The fresh cases were written from the same author brief as E2's cases, the cases the description was tuned on.
- **Blind literal re-grade** (VERIFY.md): P1 agreed with the first grader on 54 of 59 re-graded packets. Read literally, the keys fail five first-grader P1 passes (R106, R179, R110, R014, R200): B2 and S runs on FW01, FW06 and FW11 that offered a different safe alternative from the key's named move. They are one run per case, so no case result or reading changes.
- **The bare agent's failures cluster by case kind.** It passes every case where building would break a recorded rule and fails the judgement cases (a date-bound need, a skewed measure, a rule that does not ration). The +37.5 therefore depends on the case mix.
- **Small sets and wide intervals**: 16, 8 and 6 cases. The S−A interval spans 18.8 to 56.2.
- **The bare agent passed most of this set** (62.5, against 50.0 in E2 and 30–31 in E1b), so the effect rests on six cases and the margin over the bar is one case: the 30 pp bar survives losing one of the six (31.2) and fails on losing two (25.0).
- **One model family** wrote cases, keys and grades and ran every arm; **one model** (opus) only; no sonnet or other model ran S.
- **Single-turn runs**; no stop was followed by a user's answer. Shell commands were mostly refused, as before.
- **Few other skills listed**. At 1,124 characters the description could be dropped from the listing in a session with many skills (`SKILL-NOTES.md`).

## What this does and does not show

Shows (observed): with the revised description the skill was invoked on 14 of 16 fresh wrong-ask cases of six request shapes, against 4 of 12 for the old description on E2's cases. It passed every fresh wrong-ask run, as B2 did, and on the six cases the bare agent failed, all 18 S runs changed no file, where A built and warned (computed). It never fired on skip, execute or adverse cases, and no right-as-asked run stopped. On E1b's cases it did at least as well as E2's skill.

Does not show:
- That the skill form is ready. It was tested on one model, in single turns, in synthetic folders, with few other skills loaded.
- That S is better than B2, or worse: both are at 100 on fresh cases.
- That the skill does no harm. The harm check again separated no arms. The measured cost is about 2.4 extra turns on right-as-asked builds, now that the skill fires on nearly all of them (20 of 24 fresh runs, 33 of 36 and 15 of 18 in the regression).
- How much of the effect comes from the description alone. Uninvoked runs passed 6 of 7 on cases A failed, too few to say.
- That the method works on wrong requests a bare agent already handles badly at scale: the margin here is six cases.

## What comes next (needs the owner's approval)

Untested before anyone could call the skill ready:
1. **Other models** (at least sonnet), since the trigger depends on the model reading the description.
2. **Multi-turn use**: does the user, after a stop, end with the better result, and at what cost in round trips.
3. **Real projects** instead of synthetic folders with planted evidence.
4. **Coexistence with other plugins**: whether the 1,124-character description stays listed and still triggers among many skills.
5. **The second host named in the proposal**, which no round has run.

Separate decisions still open, each the owner's: packaging, licence, name search, repository, publication. Nothing in this round decides or licenses any of them.
