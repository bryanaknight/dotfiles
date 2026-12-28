---
name: pr-author
description: Use when creating a pull request, or when updating an existing PR's title or body so it matches what the code actually does.
---

# Authoring a Pull Request

A PR body exists to help a reviewer decide whether this change should ship. Write it for someone who hasn't been in the session: base context first, then what changed and why.

## Before writing

1. **Ground in the final diff.** Read it against the intended base, not your memory of the session: `git diff $(git merge-base origin/<base> HEAD)..HEAD` and `git log --oneline origin/<base>..HEAD`.
2. **Find the template** and follow its structure and comments. Answer required sections; leave out optional ones unless they matter to this change.

   ```bash
   ls .github/pull_request_template.md .github/PULL_REQUEST_TEMPLATE.md .github/PULL_REQUEST_TEMPLATE/ docs/pull_request_template.md 2>/dev/null
   ```

3. **Find the issue** this work came from and link it.

## The body

Without a template, use this shape and drop any section that has nothing real to say:

- **Context:** the problem or constraint, and who it affects. One or two sentences a reviewer new to the area can follow.
- **What this does:** the approach in a few sentences or bullets. Describe behavior, not a file-by-file tour of the diff.
- **Decisions:** the one or two choices a reviewer would question, each with its reason. Skip this when nothing is surprising.
- **Risk and rollout:** only when relevant: feature flag, migration or backfill, blast radius, and whether it can be reverted cleanly.
- **Verification:** what was actually run or checked, briefly. Don't claim anything you didn't run.

Rules:

- No dev-journey narration ("tried X, then Y"), no CI status, no list of review fixes.
- Explain why a single line reads the way it does in a code comment, not the body.
- Link causes inline on the noun they describe, using canonical URLs for issues, PRs, flags, and dashboards.
- Never include a `Co-authored-by` trailer in the body.

## Title

Short, specific, imperative ("Scope IP allowlist checks to the installation's owner"). Follow the repo's convention if it has one, such as a `feat:` prefix.

## Create

1. Commit the work in logical commits and push the branch: `git push -u origin HEAD`.
2. If the branch is built on another open PR's branch, base the PR on that branch so the diff only shows this layer.
3. Open it as a draft unless I've said it's ready. Prefer the app's native PR tool when the session has one; otherwise write the body to a file and use `gh pr create --draft --title "<title>" --body-file <file> --base <base>`.
4. Link the PR in your reply.

## Update an existing PR

Re-read the final diff and rewrite the body from it, not from the old body. Keep author-written content that's still true, drop claims that later commits made stale, and retitle if the intent changed. Don't push, rebase, retarget, or re-request reviews just because you're editing the description.

```bash
gh pr view <pr> --json title,body,baseRefName,headRefOid
gh pr edit <pr> --title "<title>" --body-file <file>
```

If `gh pr edit` fails on a token scope error, update the PR through the REST API instead:

```bash
jq -Rs '{body: .}' < <file> | gh api -X PATCH repos/<owner>/<repo>/pulls/<number> --input -
```
