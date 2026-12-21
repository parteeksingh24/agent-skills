---
name: github-pr
description: "Draft or update a GitHub pull request title and body from the diff, observed checks, and rollback risk. Use for PR descriptions and opening PRs. Use a code review workflow for reviewing the diff itself."
license: MIT
---

# GitHub PR

Give reviewers the change, the evidence, and the consequences of a revert.

## Check the scope

1. Confirm the repository, head branch, and target branch. For an existing
   PR, read its title, body, linked issues, checks, and review threads first.
2. Review the commits and the diff against the actual base. Replace
   `origin/main` below if the PR targets another branch.

   ```sh
   base=origin/main
   git status --short --branch
   git log --oneline "$base..HEAD"
   git diff --stat "$base...HEAD"
   git diff "$base...HEAD"
   ```

3. Check which commits reached the remote branch. Exclude uncommitted
   changes and flag any difference between the tested and published code.
   If the branch includes unrelated work, tell the user before publishing.

## Write the PR

Use the repository's PR template when available. Otherwise use the
sections below. Write a short title that names the effect on the user
or caller.

### Summary

Open with a one-sentence blockquote explaining what changes and why.
Use bullets for distinct effects. Keep file-by-file details in the diff.

Choose a visual when it makes the change easier to review.

| Change | Show |
| --- | --- |
| Visible UI | Before and after screenshots from the running app in the same state and viewport |
| Request or job | A call tree or sequence diagram of the changed path |
| Data or configuration | The relevant lines before and after |
| Refactor | A file tree or call tree showing what moved |

Label diagrams from the diff. A diagram explains the design. Use a
separate check to show that the code ran. If a capture failed, say
what prevented it.

### Merge Danger

Use the highest applicable risk. Name who is affected and what a
revert would leave behind.

- **Low** means a revert restores the previous behavior completely.
- **Medium** means the change affects other systems or consumers
  and rollback requires coordination.
- **High** means a revert cannot undo an effect such as sent messages,
  changed data, or a contract that clients already rely on.

Include rollout order when the sequence matters. Link to the relevant
migration, check, or recovery instructions.

### Verification

Pair each command or manual check with the result you observed.
For a bug fix, use the same scenario before and after. If you lack a
baseline, say so. List skipped checks and why you skipped them.
Never present a plan or a pending check as a pass.

See the [worked example](references/example.md) for a small bug fix.

## Publish only when requested

- For a draft, return the proposed title and body. A request for wording
  alone leaves the remote unchanged.
- Before creating or editing a PR, check the target again. Remove secrets,
  private links, customer data, local paths, and scratch artifacts.
  Use closing keywords only when merging should close the issue.
- On updates, preserve accurate text and sections maintained by others.
  Change only what the new evidence or request affects.
- After publishing, read back the title, body, base, head, and draft
  status. Return the PR link and any unresolved verification gaps.
  Opening a PR grants no permission to merge it.
