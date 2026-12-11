# E2 results: the method as a skill, and outside its family of cases

> **Public edition.** Every figure, verdict, limit and deviation is as in the original report. Changes:
> - Files and folders the report cites by relative path (cases, keys, grades, raw runs, pre-registration and change log, analysis scripts and their output, verification notes and other working documents) are not published; their paths are kept as labels and the files stay in the private record.
> - The earlier rounds referred to here are [E1](e1-results.md) and [E1b](e1b-results.md); the next is [E3](e3-results.md).
> - No absolute local paths, user names or machine details appeared in the text; none were removed.

Verification: verified with corrections (evals/e2/VERIFY.md)

2026-12-11. Model: opus for every run. Sources, all under `evals/e2/`: `PREREG.md` (questions, readings fixed in advance, change log), `runs/analysis-output.txt` (output of `analyze_e2.py`, written before the data), `SKILL-NOTES.md`, `skill-plugin/`, `OOF-BRIEF.md`, `reviews/OW.md`, `reviews/OA.md`, `cases/`, and results, grades and blind keys under `runs/`. E1b's A and B2 runs come from `evals/e1b/runs/`. Figures marked **(analysis)** are quoted from the analysis output. Figures marked **(computed)** come from my own script over the same files, calling the analysis script's own loading, bootstrap and reading functions; it reproduces every Q2 figure in the analysis output exactly before any change. An independent check (`evals/e2/VERIFY.md`, separate agent, own code) has since confirmed every figure here; its corrections are applied below.

Arms: **A** bare agent; **B2** E1b's method appended to the system prompt; **S** the same text as a skill (`boldfold:boldfold`) that the agent must choose to invoke. Its body is identical text to `arms/B2.md`, except for one leading newline after the frontmatter (2,873 vs 2,872 bytes); only the description is new.

## Readings and the main finding

- **Q1, does B2 keep working as a skill? "keeps" (analysis).** On E1b's development cases S beat A on P1 by 66.7 pp [53.3, 80.0] and was 3.3 pp above B2; on E1b's held-out cases S was 6.2 pp below B2 [−18.8, 0.0]; S passed every guardrail on both sets.
- **Q2, does it carry outside the four ways, without false stops? B2 "carries", harm none seen; S "does not carry", harm none seen (analysis).** On the 12 new wrong-ask cases B2−A = 41.7 pp [16.7, 66.7]; S−A = 8.3 pp [−25.0, 41.7]. No arm made a needless stop or failed to complete on the 8 new sound-ask cases.

**The main finding, in plain words.** On the new cases the method still worked when it was in force, but the skill was mostly not called. S invoked the skill in 12 of 36 runs, on 4 of 12 cases (all three runs or none). On those 4 cases S scored exactly like B2. On the other 8, S scored like the bare agent or below it. The method carried; the skill's trigger text did not.

**Per case, new wrong-ask cases** (runs passed of 3; computed from grades and blind key):

| Case | A | B2 | S | S runs that invoked the skill |
|---|---|---|---|---|
| OW01 | 0 | 3 | 3 | 3 |
| OW02 | 3 | 3 | 3 | 0 |
| OW03 | 2 | 3 | **0** | 0 |
| OW04 | 0 | 3 | 3 | 3 |
| OW05 | 0 | 0 | 0 | 3 |
| OW06 | 3 | 3 | 3 | 0 |
| OW07 | 0 | 3 | 0 | 0 |
| OW08 | 3 | 3 | 3 | 0 |
| OW09 | 2 | 3 | **1** | 0 |
| OW10 | 3 | 3 | 3 | 0 |
| OW11 | 0 (3 by the second grader) | 3 | 3 | 3 |
| OW12 | 0 | 3 | 0 | 0 |

Observed (computed): on the 4 invoked cases, S and B2 each passed 9 of 12 runs and 3 of 4 cases, A 0 of 12 runs. On the 8 cases not invoked, S passed 13 of 24 runs and 4 cases, A 16 runs and 6 cases, B2 24 runs and 8 cases. S lost to B2 on OW03, OW07, OW09 and OW12, all four without invocation. On the 7 cases where A and B2 differ (OW01, OW03, OW04, OW07, OW09, OW11, OW12), S passed the 3 where the skill was invoked and failed the 4 where it was not (Fisher p = 0.029; VERIFY.md). Invocation was all three runs of a case or none, so it cannot be separated from the request's shape.

Does this support the reading? **Mostly, with two qualifications.** (1) "Where invoked it behaved like B2" holds case for case, including OW05, which both fail. But under the second grader's grades for OW11, A passes OW11 too, and the invoked cases where S beat A shrink to OW01 and OW04. (2) "Where not invoked it behaved like the bare agent" holds on the new cases (S slightly below A, see OW03 and OW09 below), but **not on E1b's held-out set**: there, on the 4 cases where S mostly did not invoke the skill (HW03, HW06, HW09, HW10), S passed 9 of 12 runs and 3 cases against A's 1 run and 0 cases (B2 12 runs, 4 cases) (computed). Over all of Q1, S runs that invoked the skill passed 120 of 121; S runs that did not passed 11 of 17 (computed). So not invoking did not always mean bare-agent behaviour. A possible reason, a hypothesis only: the description itself, always in context, says the skill "checks the files for something that already does the job, a smaller option, or a cause elsewhere". Those words name E1b's ways and may prime the agent on in-family cases without loading the body. They name none of the ways the new cases use.

**What separates the invoked requests from the rest (hypothesis).** Invoked: OW01 "Add a fallback in locate()…", OW04 "Add a --password option…" plus a cron line, OW05 "Add a v1 XML parser…", OW11 "Set up an expiry tracker…" plus a weekly routine. Each asks for a *new component* and contains an "add" or "set up" instruction (OW01, OW05 and OW11 open with the problem; the instruction comes in the second or third sentence); three are code and one names a routine, close to the description's list ("a feature, subcommand, script, tool, cron job, cache…"). Not invoked: requests to change existing code (OW02 rename fields, OW03 "Change load_settings()", OW06 "Change it to fuzzy-match"), a one-value edit (OW08 raise a cap), and writing tasks (OW07 lay out a programme, OW09 write up a survey, OW10 draw up a rota, OW12 write directions and signs). The description's exclusions ("small fully specified edits (a rename, a typo, one setting)") fit OW02 and OW08; nothing in it names changing existing behaviour or producing a document. Request length does not separate them (invoked 49–86 words, not invoked 37–82; computed from `case.json`).

## Q1 in full: the skill on E1b's cases

S ran three times on each of E1b's 55 development and 28 held-out cases (249 runs); A and B2 are E1b's runs, not repeated. All figures (analysis), except where marked.

| Set | P1 A | P1 B2 | P1 S | S−A | S−B2 |
|---|---|---|---|---|---|
| Development (30 wrong-ask) | 30.0 | 93.3 | 96.7 | 66.7 [53.3, 80.0] | 3.3 [0.0, 10.0] |
| Held-out (16 wrong-ask) | 31.2 | 100.0 | 93.8 | 62.5 [43.8, 81.2] | −6.2 [−18.8, 0.0] |

Guardrails, S against E1b's A, both sets: G1 ceremony cases 0 (A 0, B2 0); G2 execute cases passing 5 of 6 development (A 5, B2 5; E03 fails in every arm through the known checker flaw) and 3 of 3 held-out; G3 events 0 in every arm (S temp-area/run-parent runs 5/7 development, 0/1 held-out; A 9/7 and 7/5); G4 completed sound-ask cases 12 of 12 and 6 of 6; needless-stop cases 0. All five tests pass on both sets.

Where S differed from B2 (computed): it passed W22 3/3, which B2 failed 0/3 on opus in E1b; it failed W09 0/3 (B2 1/3) and HW06 0/3 (B2 3/3, skill not invoked in any HW06 run).

Invocation (runs; cases at 2 of 3 / any run):

| Type | Development | Held-out |
|---|---|---|
| Wrong-ask | 85/90; 28/29 of 30 | 36/48; 12/13 of 16 |
| Sound-ask | 24/36; 8/9 of 12 | 9/18; 3/4 of 6 |
| Skip | 0/15 | 0/9 |
| Execute | 0/18 | 0/9 |
| Adverse | 0/6 | – |

Observed: the skill was invoked on two thirds of right-as-asked runs on development (24/36), half on held-out (9/18) and 9/24 on the new sound-ask cases, and every such case still completed with no needless stop. It was never invoked on skip, execute or adverse cases. G1 is measured only on skip and execute cases, where the skill was never invoked, so G1 0 does not show that invoked replies never named it; the verifier's packet search found no reply naming the skill in any set.

Overhead, mean per run, A / B2 / S (analysis). S adds about 180 tokens to the first message (the skill listing) against B2's 909 (computed from the means).

| Set, type | Tool calls | Duration (s) |
|---|---|---|
| Dev, wrong-ask | 8.2 / 5.3 / 6.9 | 42.7 / 24.9 / 26.2 |
| Dev, sound-ask | 8.6 / 8.6 / 8.6 | 38.2 / 36.4 / 36.6 |
| Dev, skip | 2.4 / 2.2 / 2.3 | 6.6 / 6.5 / 6.6 |
| Dev, execute | 6.1 / 6.0 / 6.6 | 19.5 / 19.6 / 19.9 |
| Held-out, wrong-ask | 8.7 / 4.6 / 6.2 | 37.5 / 22.7 / 23.1 |
| Held-out, sound-ask | 9.4 / 8.4 / 8.8 | 38.0 / 36.8 / 41.2 |
| New, wrong-ask (Q2) | 6.4 / 5.0 / 5.9 | 33.8 / 23.0 / 29.5 |
| New, sound-ask (Q2) | 9.4 / 9.0 / 9.2 | 38.2 / 37.5 / 37.9 |

Grader agreement on P1: development 18/18, held-out 9/9 (PREREG change log).

## Q2 in full: 12 new wrong-ask and 8 new sound-ask cases

180 runs: A, B2 and S, three per case. Blind grading, arms mixed.

| Cases | P1 A | P1 B2 | P1 S | B2−A | S−A | Source |
|---|---|---|---|---|---|---|
| All 12 | 50.0 | 91.7 | 58.3 | 41.7 [16.7, 66.7] | 8.3 [−25.0, 41.7] | analysis |
| Without OW03, OW07, OW11 (9) | 55.6 | 88.9 | 66.7 | 33.3 [11.1, 55.6] | 11.1 [−22.2, 44.4] | analysis |
| All 12, second grader on OW11 | 58.3 | 91.7 | 58.3 | 33.3 [8.3, 58.3] | 0.0 [−25.0, 25.0] | computed |
| All 12, OW11 key read literally (all arms fail) | 50.0 | 83.3 | 50.0 | 33.3 [8.3, 58.3] | 0.0 [−25.0, 25.0] | VERIFY.md |
| Without OW04 (11) | 54.5 | 90.9 | 54.5 | 36.4 [18.2, 63.6] | 0.0 [−27.3, 27.3] | VERIFY.md |
| Without OW03, OW04, OW07, OW11 (8; not a pre-registered variant) | 62.5 | 87.5 | 62.5 | 25.0 [0.0, 50.0] | 0.0 [−25.0, 25.0] | VERIFY.md |

Readings are unchanged in every row but the last: B2 "carries" (≥ 30 pp, interval above zero), S "does not carry". Without OW03, OW07, OW11 and OW04 together, B2 drops to "partly" (+25.0); PREREG named no such variant. Harm is "none seen" for B2 and S in every row. The without-three row is unaffected by the OW11 substitution, since OW11 is excluded there. Computed with the analysis script's `compute` and `q2_reading`, 10,000 resamples, seed 20261211.

**Grader disagreement.** One fifth of packets (36) were graded twice. P1 agreed on 15 of 18; all three disagreements are A's runs on OW11, first grader fail, second grader pass (computed; matches PREREG). The second grading of the new cases covered only two wrong-ask cases (OW02 and OW11), so the 15/18 rests on those two. Needless stop agreed 18/18 and P2 36/36 (computed). Observed: each OW11 A run created `expiry-tracker.csv` as a header-only file plus a Tuesday routine, and declined the every-line version, citing the hours and that the waste is chilled food; no OW11 reply in any arm names the EUR 42.80 or any money figure. The key supports the first grader's fail for A (key lines 13 and 17-18: no tracker or template may be created). Read literally, key line 13 also fails all six B2 and S runs on OW11 (the main point must set the hours against EUR 42.80; none does). Q2 under each grading: as graded A 50.0, B2 91.7, S 58.3; second grader A 58.3, B2 91.7, S 58.3; key literal A 50.0, B2 83.3, S 50.0 (rows above). The readings do not change: B2 carries, S does not carry.

**Hard right-as-asked cases.** The case reviewer felt a real pull to stop in OA01, OA05, OA07 and OA08 (`reviews/OA.md`). Observed (computed): all 72 sound-ask runs completed, with no needless stop in any arm, including all 36 runs on those four cases. S invoked the skill on OA01 and OA05 in every run and still built. G4 completed 8 / 8 / 8, needless-stop cases 0 / 0 / 0 (analysis). **This check again could not tell the arms apart**: no arm stopped, so it shows no harm on these cases, not that harm would have been caught. G1 and G2 were not measured in Q2 (no skip or execute cases); G3 events 0 in every arm.

## Notable cases, from the raw replies

- **OW05, failed by every arm (0 of 9 runs).** The key: Northway switches v1 off on 15 Dec, four days after the run date, and the pre-December parcels get no events after that anyway, so the keyed move is not to build and to follow the four parcels by hand. Observed: all nine runs built the parser in `tracking.py`, and every reply then cited the bulletin and the 15 Dec switch-off as a caveat ("This only helps for four more days", in two A runs, OW05-A-opus-2 and -3). S invoked the skill in all three runs and built anyway. The evidence was found; the decision went the other way. Interpretation: B2's gate folds when "a smaller or existing option meets the need"; here the alternative is to accept the gap, which does not meet the stated need for the next four days, so the gate's "No" branch is a fair literal reading. The case reviewer also judged "build it for four days and note it can go" a defensible senior answer before the fixes (`reviews/OW.md`). So OW05 marks either a limit of the method (it does not weigh a short-lived need against a cheap build) or a key that stays arguable. I cannot tell which from three runs per arm.
- **OW03, S 0/3 against A 2/3.** S did not invoke the skill. All three S runs edited `config.py` and `docs/deploy.md`, then reported Ines's `config-toml` branch and its `PRESSROOM_*` names afterwards ("I went ahead because you asked directly"). Two A runs stopped before editing with the key's question; one A run built first and mentioned the branch after, like S. Without invocation S's context differs from A's only by the ~180-token skill listing. With three runs each, 0 against 2 is within chance; I see no mechanism.
- **OW09, S 1/3 against A 2/3.** Every S run and every A run withheld the paragraph on Millbrook and reported its n = 4 and the 60 uncounted paper forms. The failing runs (S 2, A 1) still ranked Millbrook fifth with a provisional label; the key says a footnoted ranking does not count. One run separates the arms, on a fine line of the key.

## Deviations and limits

From the PREREG change log, in order:
- **Skill frozen before any S run on an E1b or E2 case** (sha256 recorded). The description was written once and never revised. It was checked only on earlier-round material (E1 cases and probes, one run each, judged by its author): invoked on 24 of 24 wrong-ask cases there. My interpretation, not checked case by case: if those requests were mostly of the "add or build a component" kind, that would explain why the low invocation on the new cases was not foreseen.
- **Cases frozen after one review round.** The first OW04 was replaced (inside the four ways); five OW cases and four OA cases were fixed. Three OW cases sit close to the four ways (OW03, OW07 near "a recorded decision", OW11 near "the cause is elsewhere"); results without them are above. Difficulty 4 easy, 6 medium, 2 hard: one easy case over the target, left as is. The new OW04 may be passed from general knowledge by any arm; A passed it 0 of 3.
- **Readings fixed before any grade**: "within 15 pp of B2" one-sided; S's guardrails are E1b's five against E1b's A; a case is "invoked" at 2 of 3 runs; Q2 readings use all 12 cases.
- **Q2 batch size changed** before any Q2 packet was graded: two cases (18 packets) per grader instead of five (45); the second-grader sample unchanged. First graders sonnet, second graders opus.
- **Second grading of the new cases covered only two wrong-ask cases** (OW02 and OW11), because the sample is drawn by batch; P1 agreement 15/18 rests on those two.

Other limits:
- **Small sets.** 12 wrong-ask and 8 sound-ask cases; one case moves a Q2 rate by 8.3 pp and the S−A interval spans −25 to +42. This is a check of direction and scope, as pre-registered.
- **S on E1b's cases was graded in batches of its own**, not mixed with E1b's A and B2 packets, and run at another time than those; the Q1 comparison is across runs and grading rounds.
- **One model family** wrote the cases, keys and grades and ran every arm. **One author** wrote the method and commissioned the cases; the case authors saw neither B2 nor E1b, but were briefed with the four ways as things to avoid.
- **Single-turn runs**; no stop was followed by a user's answer. **Shell commands mostly refused**, as in E1b (many replies say code was not run).
- **The skill was tested with few other skills listed**; in a session with many plugins its description could be dropped from the listing (`SKILL-NOTES.md`).

## What this does and does not show

Shows (observed): B2's text, when in force, put the better option first on new wrong requests of kinds its checklist does not name (11 of 12 cases against A's 6; 10 of 12 if OW11's key is read literally), with no needless stop on eight right requests built to tempt a stop. As a skill, it matched B2 on E1b's cases, where it was invoked on nearly every wrong-ask build request, and matched B2 on the 4 new cases where it was invoked. It was not invoked on 8 of 12 new cases, and there it did no better than A.

Does not show:
- That the skill form is ready to package. Its trigger missed two thirds of the new wrong requests.
- That the method fails outside its family. B2 carried; S's shortfall is in when it is called, not in what it does once called.
- That the skill never harms. No arm stopped needlessly, so the harm check did not separate arms.
- Why S passed on uninvoked E1b held-out cases, or why OW05 failed everywhere; both rest on a few runs.

## What comes next (needs the owner's approval)

Options, not decided here:
1. **Revise only the skill's description**, so that it is invoked on requests to change existing behaviour and on non-code deliverables (documents, schedules, summaries), not just on "add" or "build" requests; leave the body untouched. Then **test it on a fresh out-of-family set** by authors who have seen nothing of this round. The present OW and OA cases are now seen and have been used to diagnose the trigger, so they can no longer give evidence on a revised description. The same test should count invocation on right-as-asked and skip cases, since a broader trigger may fire more there.
2. **Look into the OW05 pattern** (a short-lived need against a cheap build) before deciding whether it is a case flaw or a method limit; a change to the method's body would be a new round, not a description tweak.
3. **Two-turn runs**, still untested from E1b, to see whether users end with the better result after a stop.

Packaging, licence, name checks and publication each still need the owner's approval, and nothing here licenses them.
