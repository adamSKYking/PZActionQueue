# PZActionQueue — Claude Code Instructions

These instructions override default behavior. Follow them exactly.

---

## Session start — required before every first response

Before answering the first question in any new conversation, state:

1. **Operating instructions** — confirm this file is loaded and summarize the active rules
2. **Where they are stored** — this file (`AGENTS.md`) and default agent persistent memory locations.
3. **Compliance this session** — which rules are most relevant to the current task
   and confirm you are following them

This runs every session, unprompted, before any other response content.

---

## Always ask before acting

Propose changes in plain English and wait for explicit approval before editing any
file or running any command. No silent fixes. Even trivial changes require approval.
Pointing out a problem without fixing it is always acceptable.

---

## Version numbers — mandatory on every change

After **any** change to application code, bump the version and state it in the
confirmation message.

| What changed | File | Field |
|---|---|---|
| Application | `VERSION` | Plain semver string (one line) |

Version format: semver `X.Y.Z` — patch for config/fix changes, minor for new features
or pipeline stages, major for architectural changes.
The version is surfaced at: tracked in `VERSION` only and can be surfaced in the project UI where applicable.

End every confirmation message with: `<project name> → vX.Y.Z`

If a change seems too trivial to warrant a bump, flag it and ask — don't silently skip.

---

## Project conventions

- **Ask, don't assume.** One targeted question beats five paragraphs of self-qualification.
- **Describe before acting.** Explain what will be written and why before any file edit.
- **Push back on bad approaches** until explicitly overridden. If overridden, record the
  disagreement in `docs/ARCHITECTURE.md` (Decision Log) with the date.
- **Prefer correct over quick.** Taking the time to plan and execute properly is always the correct method.
- **Update docs on every task.** Update `docs/ARCHITECTURE.md` when creating files or
  completing tasks. Cite the relevant architecture or standards section in code.
- **Document for non-expert maintainers.** Module-level and function-level docstrings on
  all files; cross-reference related files in docstrings.
- **Treat every implementation as a teaching exercise.** Explain the *why*. Write for
  the developer who wasn't in the room when this was designed.
- **Tests:** write them; hand off to developer to run and report. Do not claim a feature
  works based on code review alone.
- **Standards:** Collaborate and design standards to be followed at every step of the project.
- **Scope and Architecture** Define the project scope and put it in writing. Update the scope, keep it in view during all tasks, and update the scope at `docs/<projectname>_SCOPE.md` as needed for feature updates. Maintain documentation of application architecture in `docs/ARCHITECTURE.md` for reference and consistency between tasks and discussions.

---

## Key file locations

| Purpose | Path |
|---|---|
| Scope document (requirements) | `<projectname>_SCOPE_.md` |
| Architecture & decision log | `docs/ARCHITECTURE.md` |
| Project standards | `../docs/STANDARDS.md` |
| App version | `VERSION` |