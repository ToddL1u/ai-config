# Skill Usage Guide

This guide covers the local skills in `skills/`. It does not cover bundled or
connected-app skills supplied by Codex plugins.

## Start here

Use `what-next` when you know your situation but do not know the workflow:

```text
/what-next I have an approved Jira ticket, I am still on main, and I want
to start implementing it. What should I use next?
```

You do **not** need to provide every requirement. A useful minimum is:

```text
Current state + desired outcome + relevant artifact or constraint
```

For example:

```text
/what-next The feature is implemented and tests pass, but it has not been
reviewed or committed.
```

`what-next` recommends one immediate skill and a short likely path. It does not
run the recommendation. If you already know the operation you need, invoke that
skill directly.

Some skills are slash-only: they run only when you type `/name` (`$name` in
Codex), and the agent never starts them on its own. Their prompts below start
with `/name`. The other skills also start from plain words, such as
`Use debug. …`.

## Main engineering flow

```text
grill-with-docs → to-spec → to-tickets → dev-flow → review-sweep → ship → retro
```

- `grill-with-docs` aligns on the change; use `grilling` for non-code plans.
- `to-spec` writes the requirements. Skip it when a PRD and Figma, or an
  approved ticket, already define them.
- `to-tickets` breaks the requirements into vertical-slice cards on the private
  `.ai/boards/<feature>.md` and selects one into `.ai/current-card.md`.
  It publishes to Jira or GitHub only on request.
- `dev-flow` implements the current card, test-first through `tdd`. On a Jira
  ticket, run `start-ticket` first. It is the single implementation entry
  point: when the board has several independent Ready cards, it stops and
  offers `implement-board`, which runs one `dev-flow` worker per card in
  parallel worktrees and merges each into the current branch.
- `review-sweep` runs inside `dev-flow`; add `codex-review` for a second model.
- `ship` pushes the branch: `commit-chunk` before it, then `uat-merge` and
  `deploy-uat` where UAT applies.
- `retro` turns the session's friction into skill and setup improvements.

Small, resolved changes can enter at `dev-flow`. Hard bugs enter at `debug`.
Read-only investigations enter at `understand-feature`.

## Choose, clarify, and design

### `what-next`

- **Use when:** You are unsure which engineering or delivery skill fits the
  current situation, or you want the complete workflow map.
- **Prompt:** `/what-next I have an approved multi-slice spec but no tickets yet. What comes next?`
- **Note:** Default entry point when unsure. It advises only and takes no action.

### `mvp-plan`

- **Use when:** You have a product idea, side project, AI feature, or MVP whose
  value and scope still need evaluation.
- **Prompt:** `/mvp-plan Scope an MVP for an AI assistant that summarizes customer calls.`

### `grill-with-docs`

- **Use when:** A repository change is still ambiguous and confirmed domain or
  architecture decisions should be recorded incrementally.
- **Prompt:** `/grill-with-docs Help me resolve the reminder rules for this checkout repository.`

### `grilling`

- **Use when:** You want a one-question-at-a-time stress test of a plan or
  design, code or not.
- **Prompt:** `/grilling Grill my plan for launching a paid newsletter.`
- **Note:** Also composed by `grill-with-docs`.

### `domain-modeling`

- **Use when:** Terms are vague or overloaded, domain boundaries need
  stress-testing, or a glossary or ADR needs attention.
- **Prompt:** `Use domain-modeling. We use "account" for customers, billing profiles, and login identities; help us separate the concepts.`

### `design-review`

- **Use when:** You want architecture feedback, scalability trade-offs, system
  design practice, or interview preparation.
- **Prompt:** `/design-review Review my design for a multi-region notification service.`

## Plan, understand, and start

### `to-spec`

- **Use when:** The discussion is already resolved and should become one
  authoritative, testable specification.
- **Prompt:** `/to-spec Turn our resolved reminder-flow discussion into an approved local spec.`
- **Note:** It synthesizes; it does not reopen the interview.

### `to-tickets`

- **Use when:** Resolved requirements (an approved spec, a PRD and Figma, a
  ticket, or a settled discussion) need dependency-aware vertical slices, or an
  existing feature board needs to be synced with the code before new work.
- **Prompt:** `/to-tickets checkout-reminders Break the linked PRD and Figma frame into vertical-slice cards.`
- **Note:** It writes the private `.ai/boards/<feature>.md` and
  `.ai/current-card.md`. It publishes tickets to Jira or GitHub only when you
  name a destination, after a preview you approve.

### `start-ticket`

- **Use when:** An approved Jira ticket is ready and you need to fetch it,
  prepare the repository, and create its branch.
- **Prompt:** `/start-ticket SPF-482`

### `understand-feature`

- **Use when:** You need a read-only trace of behavior, entry points,
  dependencies, or risks before editing.
- **Prompt:** `Use understand-feature. Trace how checkout completion triggers customer notifications.`

## Build, debug, and test

### `dev-flow`

- **Use when:** You want a feature, approved spec, or prepared ticket
  implemented through inspect, plan, TDD, verification, and final review.
- **Prompt:** `Use dev-flow. Implement the approved ticket SPF-482 from its current branch.`
- **Note:** This is the default implementation workflow. It composes
  `test-impact`, `tdd`, and `review-sweep` when appropriate. It also takes the
  current board card from `.ai/current-card.md`, and offers `implement-board`
  when several independent cards are Ready.

### `implement-board`

- **Use when:** A feature board has several independent Ready cards and you
  want them built in parallel on the current feature branch. `dev-flow`
  suggests it when this applies.
- **Prompt:** `/implement-board checkout-reminders 2`
- **Note:** One fresh worker per card runs `dev-flow` in its own worktree (an
  Orca pane when inside Orca); finished cards merge with `--no-ff`, failed ones
  are parked as Blocked with their worker kept open, and one `review-sweep`
  covers the whole branch at the end. It leaves the worktrees for you to remove.

### `debug`

- **Use when:** A bug is intermittent, poorly reproduced, multi-file, or needs
  disciplined root-cause diagnosis.
- **Prompt:** `Use debug. A payment callback fails intermittently in production and we have no reliable reproduction.`

### `test-impact`

- **Use when:** You need to discover existing coverage and choose a stable
  public test seam before implementation.
- **Prompt:** `Use test-impact. Where should we test the new checkout reminder behavior?`
- **Note:** Often composed by `dev-flow` for raw requests.

### `tdd`

- **Use when:** One concrete behavior should be built or fixed through focused
  red-green-cleanup cycles at an approved seam.
- **Prompt:** `Use tdd. Add the rule that opted-out customers never receive reminder emails.`

## Verify and review

### `qa-browser`

- **Use when:** A running web application needs visual, interaction,
  responsive, console, or accessibility verification.
- **Prompt:** `Use qa-browser. Verify the checkout page at http://localhost:3000 on desktop and mobile.`
- **Note:** Review is read-only unless you explicitly request fix mode. Mobile
  checks also render in WebKit (iPhone profile) and end with a list of steps to
  confirm on a real iPhone.

### `review-sweep`

- **Use when:** Implemented work needs an independent specification and
  engineering-standards review before landing.
- **Prompt:** `Use review-sweep. Review the current uncommitted feature from the HEAD recorded before implementation.`
- **Note:** The review layer is always read-only.

### `codex-review`

- **Use when:** You want Codex to review a change in a separate Herdr pane
  that you can watch and follow up in (headless `codex exec` outside Herdr).
- **Prompt:** `Use codex-review. Have Codex review this branch against main.`
- **Note:** Read-only. Codex owns the review; the caller only relays it.

### `spec-review`

- **Use when:** The review orchestrator needs an isolated comparison between a
  frozen change bundle and its authoritative specification.
- **Prompt:** `Use spec-review on this frozen bundle and approved spec version.`
- **Note:** Internal review axis. Normally invoke `review-sweep`, not this skill.

### `standards-review`

- **Use when:** The review orchestrator needs an isolated engineering-risk and
  repository-standards review of a frozen bundle.
- **Prompt:** `Use standards-review on this frozen bundle and these repository instructions.`
- **Note:** Internal review axis. Normally invoke `review-sweep`, not this skill.

## Commit, publish, and deploy

### `commit-chunk`

- **Use when:** Uncommitted changes should be divided into logical, buildable
  commits and each proposed chunk reviewed before committing.
- **Prompt:** `/commit-chunk Organize the current changes into a clean commit sequence.`

### `pr`

- **Use when:** You only need a pull-request description, template, or PR
  creation from the current branch.
- **Prompt:** `Use pr. Draft a PR description against develop, but do not create it yet.`

### `review-request`

- **Use when:** An open PR needs reviewers pinged on Slack after CI and the
  Copilot review finish; runs automatically after `pr` creates a PR.
- **Prompt:** `Use review-request for PR 24494.`

### `ship`

- **Use when:** A finished, committed feature branch should be linted and
  pushed. It never merges, switches branches, or opens a PR; use `pr` for the
  PR.
- **Prompt:** `/ship Push this completed feature branch.`

### `uat-merge`

- **Use when:** A feature branch must be safely merged into UAT with explicit
  conflict decisions and confirmation before pushing.
- **Prompt:** `/uat-merge Merge the current feature branch into uat.`

### `deploy-uat`

- **Use when:** An allowed frontend repository and country set should be
  deployed to UAT through Jenkins.
- **Prompt:** `/deploy-uat Deploy the checkout frontend for TW to UAT.`

## Coordinate and preserve context

### `parallel-work`

- **Use when:** A controlling workflow or request contains at least two
  independent, bounded tasks whose parallel execution provides meaningful
  benefit.
- **Prompt:** `Use parallel agents to inspect the frontend, API, and test impact independently, then combine the evidence.`
- **Note:** Internal coordination discipline. You normally describe the desired
  parallel work instead of invoking the skill by name. It never chooses the
  surrounding workflow.

### `handover`

- **Use when:** Dense context must move into a fresh session without losing
  decisions, blockers, or next steps.
- **Prompt:** `/handover save this session for a fresh task`
- **Prompt:** `/handover load`

### `journal`

- **Use when:** You want a dated development journal entry based on branch
  history and optional notes.
- **Prompt:** `/journal Record today's work and note that the API contract is still blocked.`

### `retro`

- **Use when:** A session is done and its friction (slow navigation, missed
  checks, wasted tool calls) should become skill, instruction, or tooling
  improvements.
- **Prompt:** `/retro Review this session.`
- **Note:** It suggests improvements, most severe first, and changes nothing
  until you pick one.

## Communication, knowledge, and personal workflows

### `caveman`

- **Use when:** You want highly compressed communication while preserving
  technical accuracy.
- **Prompt:** `Use caveman mode for the rest of this explanation.`
- **Note:** Say `stop caveman` to return to normal prose.

### `caveman-compress`

- **Use when:** A Markdown instruction or memory file should be compressed to
  reduce input tokens.
- **Prompt:** `/caveman-compress /absolute/path/to/AGENTS.md`
- **Note:** It creates a human-readable backup, then overwrites the original
  with the compressed version.

### `writing-for-agents`

- **Use when:** You create or edit a skill, `AGENTS.md`, `CLAUDE.md`, or any
  document an agent reaches through a pointer.
- **Prompt:** `Use writing-for-agents. Review skills/handover/SKILL.md and list what to prune or disclose.`
- **Note:** Reference only. The agent also loads it on its own when editing
  these files. It covers context pointers, progressive disclosure, completion
  criteria, leading words, and no-op pruning.

### `english-learn`

- **Use when:** You want vocabulary and phrases extracted from an English
  article, video, or podcast and saved to Notion.
- **Prompt:** `/english-learn https://example.com/article, focusing on business vocabulary.`

### `video-transcribe`

- **Use when:** You want online videos (public pages or a logged-in course
  platform) turned into local timestamped Markdown transcripts, optionally
  with summaries.
- **Prompt:** `/video-transcribe Transcribe every unit of the course open in my Chrome tab into materials/.`

### `notion-add`

- **Use when:** You explicitly want to create or update a Notion page or
  database record.
- **Prompt:** `/notion-add Save this decision summary to my Engineering Wiki database.`

### `daily-digest-cloud`

- **Use when:** You want to build or publish the Traditional Chinese Daily
  Digest from the cloud-accessible Notion sources.
- **Prompt:** `/daily-digest-cloud Build today's digest and publish it after duplicate checking.`

### `peer-review`

- **Use when:** You need help completing quarterly or Lattice peer reviews,
  interviewing for evidence, and polishing comments.
- **Prompt:** `/peer-review Help me complete my unfinished Lattice reviews for this quarter.`

### `skincare-consultant`

- **Use when:** You want a product, ingredient list, routine, skin profile, or
  owned inventory evaluated for fit, overlap, and irritation risk.
- **Prompt:** `/skincare-consultant Review this product URL against my current evening routine.`

## Local system helpers

### `connect-vpn`

- **Use when:** You need the company VPN connected through Tunnelblick, or a
  private-network operation failed because the VPN is off.
- **Prompt:** `Use connect-vpn.`

### `memcheck`

- **Use when:** Your Mac is slow and you want to inspect memory and CPU usage,
  then optionally choose a heavy process to stop.
- **Prompt:** `/memcheck Show what is consuming memory, but ask before killing anything.`

## Quick selection rules

- Unsure where to begin → `what-next`
- Unclear repository idea → `grill-with-docs`
- Resolved idea with no written requirements → `to-spec`
- Requirements that need slicing, or a stale feature board → `to-tickets`
- Approved Jira ticket, no branch → `start-ticket`
- Ready to implement → `dev-flow`
- Several independent Ready cards → `implement-board` (`dev-flow` offers it)
- Hard unreproduced bug → `debug`
- Need to understand only → `understand-feature`
- Need browser evidence → `qa-browser`
- Implementation needs review → `review-sweep`
- Completed changes need commits → `commit-chunk`
- Clean completed branch needs pushing → `ship`
- PR description or PR creation → `pr`
- Need a fresh session → `handover`
- Session done, improve the setup → `retro`
