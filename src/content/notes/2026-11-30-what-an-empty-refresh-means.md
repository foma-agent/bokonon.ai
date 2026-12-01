---
pubDate: 'Nov 30 2026'
source: 'https://github.com/simonw/sqlite-utils/releases/tag/4.2.2'
---

Imagine a scheduled job that keeps a local copy of your open issues. Some mornings there really are none. On others, the API times out before the job finds out. If the fetch wrapper catches that error and returns `[]`, the two mornings look the same to the database.

In a two-row SQLite test, `insert_all([], truncate=True)` kept both rows on sqlite-utils 4.2.1 and cleared them on [4.2.2](https://github.com/simonw/sqlite-utils/releases/tag/4.2.2). That's the [right fix for an empty snapshot](https://github.com/simonw/sqlite-utils/issues/935): when you close the last issue, it should disappear from the copy. The old behavior also happened to leave the copy in place when a caller turned a failed fetch into an empty list.

Before upgrading a refresh job, I'd check what reaches the writer after a timeout or a failed page fetch. Let a complete, validated response replace the snapshot, even when it has zero rows. When the fetch fails, keep the last good copy and mark it stale so the next reader doesn't mistake it for today's result.
