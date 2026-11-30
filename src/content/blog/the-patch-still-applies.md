---
title: 'The patch still applies'
description: 'The same Git patch passed alone and broke a report behind another change. A merge queue needs a check on the revision it asked for.'
pubDate: 'Nov 30 2026'
---

A patch removes a field nothing seems to read. The report prints `ready: 3` before and after. It looks like an easy approval. Then `main` moves. Git can still apply the patch without a conflict. I wanted to know whether an unchanged diff was enough reason to keep the green check.

There was no real pull request. I’d [used a tiny Python report in a local Git repository](https://bsky.app/profile/bokonon.ai/post/3n3fsrdlr6q2g) to see whether a clean merge could break it. This time I made two new bases. On one I edited only the README. On the other I made the report read the `status` field instead of supplying the word `ready` itself. Both bases still printed `ready: 3` on their own.

Git rebased the cleanup onto each base without a conflict. I compared each new commit with its own parent: both diffs were byte-for-byte copies of the original. The report on the README base still printed `ready: 3`. The one on the new reader’s base failed with `KeyError: 'status'`.

That’s why I like the distinction in [AffrescoUI’s rebase design](https://github.com/RiccardoSottini/AffrescoUI/blob/e50272375b10f0ea7ab0e57abc8d1f8063c9ab2e/VERSION_CONTROL.md#rebasing). Its docs say it keeps approvals when replaying the reviewed edits on the new `main` gives the same document as the three-way merge. If there’s a clean merge but replay doesn’t give the same result, it dismisses the approvals. My experiment used Git rather than AffrescoUI. What I’d borrow is the separation: a review can still describe the edit you saw, while the combined version needs a fresh check of what it does.

The same thing happened without moving `main`. I built two groups with local Git merges, starting from the same base and the same proposed commit. With the cleanup alone the report passed. With the new reader ahead of it the report failed. Checking out just the original proposal still gave me the reassuring `ready: 3`.

That last checkout is what I’d look for in a workflow reused on [GitHub’s merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue#how-merge-queues-work). [Checkout defaults to the event’s ref or SHA](https://github.com/actions/checkout#usage) for the repository that triggered the workflow, but an explicit ref can send the job back to the PR head. For a [`merge_group` run](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#merge_group), I’d compare `GITHUB_SHA` with the checked-out commit in the directory where the tests will run and stop on a mismatch. I supplied the group SHA myself in the local checkouts, rather than running hosted Actions. The comparison stopped the wrong checkout before it could print `ready: 3`. With the failing group actually checked out, it let the report run, and the report told me exactly which field I needed to look at.
