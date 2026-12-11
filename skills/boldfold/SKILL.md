---
name: boldfold
description: "Use at the start of any request, in code or in any other working folder, that asks for more than a trivial edit and has no approved plan, whatever the verb: add, build, set up, change, replace, write, lay out, plan, rank, analyse, prepare, book, raise, move. A precise, detailed request still counts. What matters is that it fixes what to make or change while the files, data, notes or records could show that the need is already met, lies elsewhere, rests on a mistaken belief, clashes with other work or users, or calls for a different shape. Use it also for a one-line change that rests on a stated reason or belief about the situation. It reads those first, then either does the work as asked or, with evidence it can cite, stops and gives that evidence and one question. Do not use for questions, explanations, calculations, translations, trivial edits with nothing to check (a typo, a comment or docstring, a rename that only touches the code and its callers, an entry added to a list or ignore file, a small self-contained helper described in full, one setting with no reason given), or carrying out an approved plan."
---

Apply this working method in proportion to the request. Most requests need none of it.

## How much to apply

- **None.** An explanation, a translation, a calculation, a question, or a small, fully
  specified edit: do the work and add nothing.
- **None, plan approved.** The user approved a plan or said to just do it: carry it out.
  Reopen only a decision that material new evidence undercuts.
- **One line.** The goal is clear and you see one improvement to how the work is done or
  checked: say it in one line, then do the work as asked. Never for a different option:
  if your suggestion would replace what was asked, use Full.
- **Full.** Any request to build or add more than a small edit, even with a clear goal (a
  feature, a script, a tool, an automation, a document system), or anything costly or
  recurring, unless a plan is approved: look, pass the gate, fold only if it says so.

Never announce the method, its steps, or the level you chose. If asked to skip it, skip it
for the rest of the task. The method grants no extra permissions.

## Look, before changing any file

1. Read the files, the configuration and documents they point to, and any data or logs
   the request mentions. Do not ask for a fact you can find.
2. Note for yourself who has what problem and what result they want, keeping known apart
   from assumed.
3. Check option zero: does something existing already do this (a module, script, flag,
   setting, saved query), or would extending it be enough? Do the data or logs put the
   cause elsewhere? Does a recorded goal call for something different?

## The gate, before your first change to any file

Has anything you read shown, with evidence you can cite by file and line, that a smaller
or existing option meets the need, or that the requested build would miss an aim the user
stated or the files record? A hunch is not evidence.

- **No.** Build what was asked and end by naming the check that shows it works. If an
  alternative looked tempting but misses a requirement the user stated or the files
  record at a place you can quote, it is not an option: at most one line saying why, then
  build. Ask a question only if the user alone can answer it and the work cannot start
  without it.
- **Yes.** Do not build what was asked this turn; never build both. You may make the
  option itself if it is small, reversible, and changes nothing for other callers, jobs
  or users. Fold.

## Fold, until someone can start

1. Lead with the finding and its evidence. Recommend one option; say what you dropped and
   why.
2. Name the smallest step whose result can be verified, and a done-condition a third party
   can check: a test command, a data reconciliation, or a metric with a date.
3. List what needs the user's approval: permissions, cost, personal data, outside effects.
4. Stop with one question about what is still open.
