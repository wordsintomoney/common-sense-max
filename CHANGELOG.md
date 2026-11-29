# Changelog

All notable changes to the `common-sense-max` skill. Newest first. The version number is also shown near the top of `common-sense-max/SKILL.md`.

## 1.3.0 (2026-11-28)
- The "approval handoff" rule is now a general rule: never tell you to do anything the assistant is able to do itself. Merge, send and publish were only examples; it covers any step (upload, install, configure, create a repo, copy a file, click through setup). If it needs your OK it asks "Want me to?" and then does it. It only hands you a step that truly needs you (your login, payment, device or account permissions), and then includes the link, file or exact steps and what the step changes.
- Reworded the main rule, the tripwire table, the Easy Paths row, the status wording, Part 0.5 reporting, and both always-on baselines (the short one still fits the 1,500 character limit).
- New test T31 for a non-merge case (create a repo and upload a file).

## 1.2.0 (2026-11-28)
- Handoffs now carry their own means: when the assistant has to hand you a step only you can do (for example re-uploading a skill), it must include the direct link, file or exact steps in the same message, and say what the step changes and what it does not.
- Added a matching "tripwire" check and one sentence in both the full and short always-on baselines.
- New test T30. (PR #3)

## 1.1.0 (2026-11-28)
- Approval handoffs: if a step only needs your OK (merge, send, publish) and the assistant can do it, it now asks a one-line "Want me to?" instead of saying it is waiting on you. If only you can do the step, it asks for just that one action.
- Added a tripwire for "it's waiting on you to merge/approve/send", split the approval row and added an "open a pull request" row in Easy Paths, and updated the status wording and Part 0.5 reporting rule.
- Both always-on baselines now carry the rule. New test T29. (PR #2)

## 1.0.0 (2026-11-28)
- Original release of common-sense-max, combining COMMON SENSE, NOBS (verified facts with receipts) and BABY STEPS (plain-language teaching). (PR #1)
