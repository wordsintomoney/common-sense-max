# Changelog

All notable changes to the `common-sense-max` skill. Newest first. The version number is also shown near the top of `skills/common-sense-max/SKILL.md`.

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
