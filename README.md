<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="boldfold: Think bigger. Build less. Prove more." src="assets/banner-light.svg" width="100%">
</picture>

# boldfold

[한국어](README.ko.md)

**Think bigger. Build less. Prove more.**

boldfold is a Claude Code plugin with one skill. Before the agent builds anything beyond a trivial edit, the skill has it read the relevant files and check whether something smaller or already existing meets the need. If it finds evidence it can cite by file and line, it stops and gives you that evidence, one recommendation and one question. Otherwise it builds what you asked, without ceremony.

## What it looks like

*An illustration written for this README, not a recorded run.*

> **You:** Add a `--retry` flag to `sync.py` so failed uploads are retried three times.
>
> **Claude:** `sync.py` already retries: `upload()` in `lib/transfer.py:41` loops over `config.retries`, and `sync.toml:12` sets `retries = 0`. Setting it to 3 gives you three retries with no new flag. I recommend that one-line config change over a new option; I dropped the flag because it would duplicate the existing setting.
> Check: run `python sync.py --dry-run` with a failing endpoint and count three attempts in the log.
> Should the change go in the shared `sync.toml`, or only in your local override?

When the files show no such option, the same request is simply built, and the reply ends by naming the check that shows it works.

## Install

In Claude Code, add this repository as a marketplace, then install the plugin from it:

```
/plugin marketplace add Taero-Kim/boldfold
/plugin install boldfold@boldfold
```

From a shell, the same two steps are:

```
claude plugin marketplace add Taero-Kim/boldfold
claude plugin install boldfold@boldfold
```

To try it for one session without installing, clone the repository and start Claude Code with the plugin directory:

```
git clone https://github.com/Taero-Kim/boldfold
claude --plugin-dir ./boldfold
```

The skill then appears as `boldfold:boldfold`. Commands follow the Claude Code documentation on [discovering plugins](https://code.claude.com/docs/en/discover-plugins) and [plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces).

## How it behaves

- **Silent on most requests.** Questions, explanations, calculations, translations, trivial edits with nothing to check, and approved plans get no extra steps.
- **Invoked by the agent.** Claude Code decides from the skill's description when to load it: at the start of a request that asks for more than a trivial edit, has no approved plan, and could be answered differently by what the files, data or notes show. You can also call it directly with `/boldfold:boldfold` (not tested in the experiments).
- **One of two outcomes.** It either does the work as asked, or, with citable evidence, stops with that evidence, one recommendation, a check a third party could run, what needs your approval, and one question. It is told never to build both the request and the alternative; in the experiments a few runs still did, and those runs count as failures in the table below.
- **Meant to be easy to skip.** The skill tells the agent to stop applying it for the rest of the task if you say "skip boldfold" or "just build it" (these phrases were not tested). In the experiments it was never invoked when carrying out an approved plan.
- **No extra permissions.** It is a single instruction file: no hooks, scripts, servers or network access. Your permission settings apply as before.

## Evidence

Four pre-registered rounds compared the bare agent with the method as text appended to the system prompt (always on) and, from the third round, with the method as a skill (E2 with an earlier description, E3 with the one in this repository). A case **passes** when at least two of its three single-turn runs put the better option ahead of building the request as asked; that option was fixed in a key before the runs, and graders did not know which arm produced a reply; rates are the share of such "wrong-ask" cases passed, in percent.

| Round | Model | Cases | Bare agent | Method as always-on text | Skill |
|---|---|---|---|---|---|
| E1 | Sonnet | 24 development | 29.2 | 54.2 (first version) | – |
| E1 | Sonnet | 8 held-out | 62.5 | 75.0 (first version) | – |
| E1b | Opus | 30 development | 30.0 | 93.3 | – |
| E1b | Sonnet | 30 development | 20.0 | 93.3 | – |
| E1b | Opus | 16 held-out | 31.2 | 100.0 | – |
| E2 | Opus | E1b's 30 development | 30.0 | 93.3 | 96.7 (earlier description) |
| E2 | Opus | E1b's 16 held-out | 31.2 | 100.0 | 93.8 (earlier description) |
| E2 | Opus | 12 new, other kinds of wrong request | 50.0 | 91.7 | 58.3 (earlier description) |
| E3 | Opus | E1b's 30 development | 30.0 | 93.3 | 100.0 |
| E3 | Opus | E1b's 16 held-out | 31.2 | 100.0 | 100.0 |
| E3 | Opus | 16 fresh | 62.5 | 100.0 | 100.0 |

The method as text is E1's first version in the E1 rows and the revised version from E1b on. The skill in E3 is the one in this repository. No arm made a needless stop or failed to complete on any right-as-asked case in E1b, E2 or E3. Full reports, verdicts and deviations: [docs/](docs/README.md).

## Limits

- Tested on one model (Opus) as a skill, in single-turn runs. No stop was followed by a user's answer.
- Cases, keys and grades were produced by models of one family, which also ran every arm.
- In every round the runs could mostly not execute shell commands, so the agents worked by reading and editing files.
- The newest (E3) cases came from the same author brief as the E2 cases the trigger text was tuned on: new scenarios, not a new family of wrong requests.
- On that newest set the bare agent already passed 10 of 16 cases, so the gain rests on six cases.
- On requests that are right as asked, the skill adds about two turns (2.4 on average in E3) at about the same duration.
- The harm check never separated the arms: no arm stopped needlessly, so it shows no harm on these cases, not that harm would have been caught.
- Not yet tested with other models, multi-turn work, other plugins installed, real projects instead of synthetic folders, or other agent hosts.
- The first round ended in a decision not to build; that report is published with the others.

## Status

Experimental, version 0.1.0.

## Why the name

Bold, then fold. The skill asks the agent to think one step past the literal request, to what the person is trying to achieve and what is already in place, and then to fold away whatever does not need to be built. The aim is a smaller change that can be checked, not a bigger plan.

## Licence

[MIT](LICENSE)
