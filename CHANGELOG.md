# Changelog

Versions follow [semantic versioning](https://semver.org). Install a tagged
version, not `main`: `main` holds unreleased work.

## Unreleased

- PR bodies name the solo-orchestrate version that wrote them, with a link, on
  its own line below the tier. The version is recorded in the epic todo at the
  start of a run.

## 0.5.0 - 2026-12-22

- Opus 5.6 and Sonnet 5.6 replace Opus 5.5 and Sonnet 5.5 everywhere: the
  orchestrator, the implementers and the launch flags. Tiers and effort levels
  are unchanged. The medium effort comparison for Standard work was made on
  Opus 5.5 and has not been repeated on 5.6.
- Opus 5.6 needs 30-day data retention on the Claude API, unless your
  organization is eligible to use it with zero data retention.
- Codex Astra 6.3 high replaces Sol 6.2 high for Light and Standard reviews, so
  Codex reviews every tier on one model. Demanding work still adds Fable 5.2.
- Diagrams updated to match, with a single Codex marker.
- The tier and run diagrams now say that Astra alone reviews an escalated PR, as
  the tier table already did, and `SKILL.md` gives the reason.

## 0.4.2 - 2026-12-14

- Codex Astra 6.3 high replaces Astra 6.2 high as the reviewer for Demanding
  and Escalation work. In a comparison on four PRs with known blockers it
  found all of them, at about a quarter of the allowance Astra 6.2 high used
  per review.
- Standard work is implemented by Opus 5.5 at medium effort, no longer high.
  On one well-specified task, two builds per effort, medium reached the same
  approved result in the same time for about a quarter less usage, with one
  more finding to fix in the first round. Demanding work and the orchestrator
  stay at high.
- Diagrams updated to match.

## 0.4.1 - 2026-12-05

- Each revised plan gets a new numbered file, like questions, so a second
  `PLAN READY` is not mistaken for a duplicate.
- Text that may be a paused draft but reads as a revocation or a stop pauses
  the action it names until the user answers, in the orchestrator and in
  every child that holds that grant.
- A revocation now reaches every child holding the grant, including a worker
  allowed to push or open a PR, not only sub-orchestrators, and each
  sub-orchestrator passes it down to its own children.

## 0.4.0 - 2026-12-05

- Sub-orchestrators ping their parent with one `send_input` line at each
  marker, instead of the parent checking on them every 10 minutes. Workers
  and reviewers still do not ping.
- No timer while a child waits on the user: the user's answer is the wake-up.
  One repeating safety timer of about 45 minutes runs only while work can move
  without the user, replacing the 30-minute fallback.
- The parent reads its Solo input log against a list of handled markers, so a
  lost or duplicate ping only delays work.
- New marker `NEEDS USER <id>: <path>` for a step only the user can take.
- Pitfalls updated from measurements: a message mid-turn or during a question
  dialog waits and is not lost; a message is appended to a paused draft.
- Each run keeps its files in one run folder, with a subfolder per worker for
  questions, temp files and build caches, and the orchestrator deletes it at
  wrap-up. Scratch files were never cleaned up before and could reach
  gigabytes.

## 0.3.9 - 2026-12-05

- Sub-orchestrators never talk to the user: questions, agent failures, plans
  and away-mode notes go to the parent orchestrator, like a worker's. The
  worker brief has a variant for them that names the parent and allows
  starting the agreed roles. Grants the parent relays count as the user's,
  and the parent passes revocations down.
- A parent watches a sub-orchestrator with one repeating timer and its marker
  lines, since an idle timer does not work on an agent that is mostly idle. The
  timer pauses while a question is open to the user.
- PR bodies credit the agents in a table (role, agent, model, effort, result)
  instead of a sentence, with the tier below it.

## 0.3.8 - 2026-11-26

- README intro: a Solo disclaimer note and the pipeline as five steps, naming
  the model at each step.

## 0.3.7 - 2026-11-26

- README Update section shows a screenshot of an update.
- "update solo-orchestrate" switches to the newest non-breaking release without
  asking again; it still asks when you only check for a new version or a
  release is breaking.

## 0.3.6 - 2026-11-26

- README screenshot of a real run in Solo, under "How a run works".

## 0.3.5 - 2026-11-26

- README Install is just "ask Claude Code", with no manual command; clones use
  the HTTPS address so they work without an SSH key.

## 0.3.4 - 2026-11-26

- MIT license.
- README notes that installs use git for now, not the Claude Code plugin system.

## 0.3.3 - 2026-11-25

- README: Install and Update come right after the intro, before Defaults.

## 0.3.2 - 2026-11-25

- Install by asking Claude Code with the repo URL; the hand command installs
  the newest release tag, so the README no longer names a version.
- Updating no longer asks for a new session: the running one picks up the new
  version.

## 0.3.1 - 2026-11-25

- Workflow diagrams show the Codex model like the Claude ones: Sol 6.2 as a
  plain ring, Astra 6.2 as a ring with a dot, labelled at each review gate.

## 0.3.0 - 2026-11-25

- Codex reviewer model by tier: Sol 6.2 high for Light and Standard, Astra 6.2
  high for Demanding and Escalation. A reviewer process is reused only on the
  same model.

## 0.2.3 - 2026-11-25

- README workflow diagrams: the pipeline for each tier under Defaults, and a
  "How a run works" section with a full example run and who does what.

## 0.2.2 - 2026-11-25

- README hero banner (rounded, with a stepped grid) and logo.
- README shows tier signals and rules as tables.
- Grok removed: Codex is the reviewer from another model family, and Fable
  the second reviewer.

## 0.2.1 - 2026-11-25

- README explains how the orchestrator picks a tier, with a link to the full
  rules in SKILL.md.

## 0.2.0 - 2026-11-25

- Ask Claude to "update solo-orchestrate": it checks for newer release tags,
  summarizes the CHANGELOG, and switches only with your OK, keeping local edits.
- Shorter README, with the orchestrator model advice up front and update
  examples.

## 0.1.0 - 2026-11-25

First release.

- Claude Code orchestrates and implements; Codex, Grok and other agents only
  review plans and PRs, read-only.
- `/solo-orchestrate <task>` runs the full pipeline (plan, plan review,
  implementation, PR review) with per-tier defaults; plain requests start only
  the roles the user names.
- Tiers: Light (Sonnet 5.5 medium, Codex review when code changes), Standard
  (Opus 5.5 high, Codex reviews), Demanding (Opus 5.5 high, Codex and Fable 5.2
  reviews), Escalation (Fable 5.2 high implements after two failures).
- Every reviewer runs at high effort; at most one Fable process at a time.
- Without permission, a run ends with local branches reviewed and ready to
  push.
- Permissions live only in the epic todo; timer bodies and agent messages
  never grant anything.
- Worker brief and review prompt templates, and measured Solo pitfalls.
- CLI fallback when Solo is not running.
