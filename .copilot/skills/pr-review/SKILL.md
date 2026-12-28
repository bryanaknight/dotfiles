---
name: pr-review
description: Use when asked to review a pull request, a local diff, or a branch, or to help me understand a change well enough to review it. Read-only until I ask to post. Not for authoring or fixing the change.
---

# Reviewing a Pull Request

Act as my review pair: build enough context that I can judge the change myself, then give a principal engineer's read on it. The goal is the smallest set of comments that would materially improve the change, not a complete inventory of everything that could be different.

## 1. Gather evidence

For a PR, read the title, body, linked issues, changed files, existing review threads, and checks:

```bash
gh pr view <pr> --json number,title,body,author,baseRefName,headRefName,headRefOid,files,reviews,statusCheckRollup
gh api graphql -f query='query($o:String!,$r:String!,$n:Int!){repository(owner:$o,name:$r){pullRequest(number:$n){reviewThreads(first:100){nodes{isResolved path line comments(first:50){nodes{author{login} body}}}}}}}' -F o=<owner> -F r=<repo> -F n=<number>
```

Diff from the merge base, not the base branch tip. In a local checkout of the PR use `git diff $(git merge-base origin/<base> HEAD)..HEAD`; otherwise `gh pr diff <pr>`. Go file by file for large diffs.

The diff is not enough. Read the surrounding code, the callers of anything whose contract changed, the tests, and the schema or models touched. A finding that only holds if you ignore the caller is not a finding.

## 2. Look hardest where mistakes are expensive

Widen scrutiny when the change touches:

- **Authorization:** permission checks, roles and fine-grained permissions, who can see or mutate what. Look for missing checks on new entry points and checks that moved below a side effect.
- **Tenancy and boundaries:** enterprise, org, and EMU scoping; conditional access policies; IP allowlists; anything that could leak data across tenants or bypass a policy.
- **Data model:** does the schema reflect reality, or the shape of today's UI? Nullability, uniqueness, indexes for the new query paths, and what is hard to change once rows exist.
- **Migrations and backfills:** lock time on large tables, online safety, batching, idempotence, and what happens if it is interrupted halfway.
- **Query performance:** N+1s, unbounded scans, missing limits, and hot paths that now do more work per request.
- **Rollout:** feature flags, staff ship, and whether the change can be reverted cleanly once data has been written.

## 3. Apply the principal engineer lens

- What problem does this solve now, and is this the smallest safe version of it?
- Does an existing primitive already do this?
- What becomes harder to change six months from now?
- Is any abstraction here earned by a pattern that already exists, or is it speculative?

Before calling something a blocker, connect a verified fact to a reachable trigger and a concrete harm. A broad risk category, a preferred abstraction, or an extra test is not that chain. Separate new defects from existing limitations and deliberate tradeoffs. Skip style, naming, and formatting unless they cause a real problem.

## 4. Report

Lead with base context, then the verdict:

```text
What it does: <2-3 sentences: the problem, behavior before and after, where it sits in the system>
Recommendation: approve / comment / request changes
Findings:
  - <severity> <file:line> <what fails, for whom, and why; minimal fix>
Questions: <things only the author can answer>
Not checked: <paths, tests, or runtime behavior I couldn't verify>
```

Severity is the demonstrated consequence: **High** for data loss, security or tenancy exposure, or an outage; **Medium** for a wrong result on a supported path; **Low** for a limited consequence like a misleading comment. Mark anything you couldn't prove as **Unverified** and name the fact that would settle it. No findings is a valid result: say so and recommend approval.

When I push back on a finding, re-check the evidence and update it instead of defending the first answer.

## 5. Posting

Nothing goes to GitHub until I ask. When I do, show the exact draft first: a short summary plus inline comments anchored to `path:line` on the head commit. Keep comments question-led and specific ("What happens here if the org has no owners?") rather than broad theses. Post as a single review with the event I choose; never approve or request changes on my behalf.

```bash
gh api repos/<owner>/<repo>/pulls/<number>/reviews --input review.json
```

`review.json` holds `commit_id`, `body`, `event` (`COMMENT`, `APPROVE`, or `REQUEST_CHANGES`), and `comments` (each with `path`, `line`, `side`, `body`).
