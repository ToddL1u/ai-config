---
name: review-request
description: Draft a Slack review request for an open pull request once CI and the Copilot review finish. Use after creating a PR, or when asked to request review, ping reviewers, or ask for review on Slack.
---

# Review Request

Prepare the Slack message that asks teammates to review an open pull request.
The message lands as a **draft** in the review channel and Slack opens on it;
the user presses Enter to send. Review channels are Slack Connect channels,
where the Slack connector can draft but not post.

## Inputs

- **PR**: a number or URL from the caller, else `gh pr view --json number,url,state`
  for the current branch. The PR must be `OPEN`; report and stop otherwise.
- **Roster**: `~/.config/ai-config/slack-reviewers.json`, outside every
  repository, with `channel` (channel name), `defaultReviewers` (roster keys),
  and `members` (roster key → Slack member ID). A missing roster or Slack
  connector ends the skill: name the missing piece.

## Workflow

### 1. Choose reviewers

Ask whom to tag. Offer `defaultReviewers` as the recommended option and a
second option to pick others; for others, accept roster keys or names and
match them against `members`. A name outside the roster ends the step: report
it and ask again. Done when every chosen reviewer has a member ID.

### 2. Wait for CI

Run `gh pr checks <number> --watch --interval 30`. "No checks reported" means
the repository has no CI; continue. A failed or aborted check ends the skill:
list the failing checks and their links, and tell the user to rerun
`/review-request` once CI is green.

### 3. Wait for Copilot

Poll `gh pr view <number> --json reviewRequests,reviews` every 60 seconds for
up to 15 minutes until a review by `copilot-pull-request-reviewer` appears.
When Copilot was never requested, skip the wait and say so. On timeout, report
it and ask whether to continue. Count Copilot's review comments with
`gh api repos/{owner}/{repo}/pulls/<number>/comments`.

### 4. Draft and open

1. Resolve `channel` to its ID with `slack_search_channels`.
2. Compose the message exactly, with `<@ID>` mentions and the PR URL on the
   word `PR`:

   ```text
   Hi <@ID1> <@ID2> please help to review this [PR](<PR_URL>) when you’re available, cheers
   ```

3. Show the channel, reviewer names, message, CI result, and Copilot comment
   count, then create the draft with `slack_send_message_draft`. On
   `attached_draft_exists`, tell the user to send or delete the existing draft
   in that channel, then retry.
4. Run `open "<channel_link>"` with the link the draft tool returns.

Done when the draft exists and Slack is open on the channel. Report the channel
and remind the user to press Enter; attach PR screenshots first if the PR still
lacks them.
