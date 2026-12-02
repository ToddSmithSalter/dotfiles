---
name: to-spec-for-people
description: "Write an outcome-only PRD (user story, description, acceptance criteria) for developers and publish it as a GitLab issue. Use when asked for a PRD, a product requirements doc, or a ticket for developers, or when the user wants requirements with no implementation details."
---

The developers who build from this PRD decide *how* to build it. The PRD tells them only *what* done looks like. Write every line as an **outcome**: something a user or a stakeholder can see, do, or measure when the work ships.

## Process

1. Gather the outcome from the current conversation first. Ask the user only for what is still missing: who the user is, what they want to do, why, and how you will know it works. Ask at most one round of questions.
2. Draft the PRD with the template below.
3. Run the outcome check on the draft (see **Outcome check**). Rewrite every line that fails.
4. Show the user the title, the body, and the label. Wait for approval or edits.
5. Publish it as a GitLab issue (see **GitLab**) and report the issue URL.

The step is done when the issue exists, the user approved its text, and every line passed the outcome check.

## Template

```markdown
## User Story
As a <role>, I want <capability>, so that <benefit>.

## Description
<One or two short paragraphs. The problem from the user's point of view, and what the experience is when the work ships. Write it so a reader with no context understands the goal.>

## Acceptance Criteria
- [ ] <Observable outcome>
- [ ] <Observable outcome>
```

Use one user story. If the work needs more than one, it is probably more than one PRD: tell the user and offer to split it.

Write three to eight acceptance criteria. Each one is a single observable outcome that a developer or a tester can verify by using the product. Given/When/Then phrasing is fine when it makes the outcome clearer.

## Outcome check

Every line describes behaviour the user sees, not the machinery behind it. Translate each technical detail into the outcome it serves, or cut it:

| Technical detail (rewrite it)                     | Outcome (keep it)                                             |
| ------------------------------------------------- | ------------------------------------------------------------- |
| "Add a `last_seen_at` column to the users table"  | "An admin can see when each user last signed in"              |
| "Dispatch a queued job to send the email"         | "The customer receives the confirmation email within a minute" |
| "Build a Vue modal with a confirm button"         | "The user must confirm before the device is deleted"          |
| "Cache the report in Redis"                       | "The report opens in under two seconds"                       |

Keep a constraint only when it is a business requirement the user stated: a deadline, a performance target, a compliance rule, a platform the product must support. State it as the outcome, never as the mechanism.

Strip these entirely: file paths, class, model, or table names, libraries and frameworks, API endpoints, database changes, test plans, UI component choices, and "Technical Notes" or "Implementation" sections. If the conversation settled a technical decision, leave it out of the PRD and tell the user it was left out, so they can pass it on to the developers in person if it matters.

## GitLab

Use the `glab` CLI from inside the project clone. For anything beyond the commands here, call the Skill tool with "gitlab-cli-skills".

Apply exactly one type label, written exactly as shown: `Feature`, `Refactor`, `Bug`, or `Idea`. On a `Bug`, also apply exactly one of `High Priority`, `Medium Priority`, or `Low Priority`. Use only labels that already exist in the project. Never apply `To Do`.

```bash
glab issue create \
  --title "<short outcome, e.g. Admins can see when users last signed in>" \
  --label "Feature" \
  --description "$(cat <<'EOF'
## User Story
...
EOF
)"
```

Write the title as the outcome, in plain language. Keep the issue free of any mention of Claude Code.
