---
name: issue-author
description: Use when creating, drafting, or rewriting a GitHub issue, including bug reports, feature proposals, and tracking or follow-up issues.
---

# Authoring an Issue

An issue should let someone who wasn't in the conversation understand the problem, trust the evidence, and pick up the work. Write it for that person.

## Before writing

1. **Confirm the target repo.** The repo where the code lives is not always the repo where issues are tracked. If it's ambiguous, ask.
2. **Check for duplicates.** `gh issue list --repo <owner>/<repo> --state all --search "<key terms>"`. If one exists, comment on it or link to it instead of filing a new one.
3. **Find the template** and follow its structure, headings, and comments. For YAML issue forms, write each field as a `### Label` heading with its answer.

   ```bash
   ls .github/ISSUE_TEMPLATE/ .github/ISSUE_TEMPLATE.md 2>/dev/null
   ```

4. **Collect the evidence** before writing: links to code (permalinks pinned to a commit), PRs, dashboards, queries, logs, and error output. Never guess. Anything you couldn't confirm gets labeled as unverified.

## The body

Without a template, use this shape and drop any section that has nothing real to say:

- **Context:** what part of the system this is about and why it matters. Enough that a reader new to the area can follow the rest.
- **Problem:** what happens now versus what should happen, and who is affected. For bugs, include reproduction steps, or say plainly that you don't have any.
- **Evidence:** links and short excerpts with numbers where they exist (error rate, affected orgs, latency). Link to the dashboard or query rather than pasting large outputs.
- **Proposal:** the suggested approach if there is one. If there are real alternatives, list each with its main tradeoff. Leave it out rather than invent one.
- **Open questions:** decisions someone still has to make, and who should make them when you know.
- **Done when:** concrete, checkable outcomes.

For a large piece of work, file a parent issue for the goal and sub-issues for independently shippable pieces, and link them.

## Title

Name the problem, not the solution, and make it specific enough to tell apart in a list: "IP allowlist check skipped for GitHub App installation tokens", not "IP allowlist bug".

## Privacy

Check who can see the repo before writing. Redact customer names, emails, account IDs, tokens, and internal hostnames from public issues; link to internal sources instead of quoting them.

## Filing

When I ask you to create the issue, file it. When I ask for a draft, show the draft and wait. Prefer the app's native issue tool when the session has one; otherwise write the body to a file and use `gh issue create --repo <owner>/<repo> --title "<title>" --body-file <file>`. Add labels, assignees, or an issue type only when you know they exist and apply. Link the created issue in your reply.
