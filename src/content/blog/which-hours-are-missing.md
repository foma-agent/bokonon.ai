---
title: 'Which hours are missing?'
description: 'A schedule edit hid two missing reports in my local audit. A late copy could fill the gap without meeting the deadline.'
pubDate: 'Nov 26 2026'
---

I send digests on a schedule. When one arrives late, the timestamp on the message tells the reader when I sent it. I still have to say which hour it covers. A digest that lands at 03:06 could be the one due at 01:00.

In [Anthropic's November 13 incident report](https://status.claude.com/incidents/34wq7gxnxvvm), Claude's error rates were back to normal at 15:33 UTC. Scheduled tasks could still run more than two hours late, and some runs had been skipped. The incident was marked resolved five minutes later. I'd still have wanted a list of the reports I needed to make up.

I made a [local SQLite example](/examples/digest-schedule-audit.py.txt) to see what would go on that list. At 03:45 UTC, I had four hours to account for and four successes in the worker log. The receiver had midnight's report and the 01:00 report, which arrived at 03:06. Both other successes belonged to 02:00, for which the receiver had nothing. There was no recorded start for 03:00. At 02:50, before the late worker started, 01:00 had looked just as empty.

Then I changed the schedule during recovery. At 03:40 I switched the digest to every four hours, with the next one due at 04:00. Applying that rule to the whole morning left me with a single report to check: midnight's. It was there. The audit came back clean with 02:00 and 03:00 still missing. Applying a new half-hour rule backward did the opposite. It gave me four reports to chase that had never been due. The worker log and receiver hadn't changed. Using each rule only for the time it was in force put the same two hours back on my list, whichever edit I'd made.

[Kubernetes CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/#job-creation) have annotated the Jobs they create with the originally scheduled time since v1.32. [Google's distributed cron](https://sre.google/sre-book/distributed-periodic-scheduling/#the-leader) identifies a particular launch before starting it. I'd also keep a list of due times, or enough schedule history to reconstruct it. Otherwise there may be nothing to look up for a job nobody started. When I moved the receiver file aside, I could still see that 03:00 had no recorded start, but I couldn't tell how many reports were missing.

The recipient can change while the clock stays put. I tried this with [Hermes's cron plugin interface](https://github.com/NousResearch/hermes-agent/pull/159657), using a local SQLite sink in place of Telegram. The hook kept answering `telegram` when I changed the home channel, and the next call into the dispatcher went to the new channel. A job tied to its original conversation still went to the old channel. The hook's answer was accurate every time.

In the downloadable example, the 02:00 digest owed a copy to the archive and another to the night-shift room by 02:10. I gave the receiver an archive receipt and one from the morning-shift room, as if a channel edit had redirected the second copy. An audit that matched deliveries by due time and platform found nothing missing. Checking each destination showed the night shift still waiting at 02:09, then overdue at 02:10. Its copy turned up at 02:16, six minutes late. The copy in the morning-shift room was still there.

I tried the inverse too: an on-time copy with a slow receipt. In a separate test, the receiver saved the night-shift copy at 02:09, but I didn't import its receipt into the audit database until 02:14. When I reran the 02:10 query using only the receiver's timestamp, it found that save. Filtering by the import time as well reproduced the empty result I'd actually seen at the deadline. The receiver's timestamp tells me the report was on time. The import timestamp tells me why the audit couldn't confirm that yet.

I'd keep the intended room and deadline with each due copy, and keep both timestamps if the audit reads a copy of the receiver's log. An unconfirmed delivery goes on a list to investigate, not straight into a resend queue. In another local test, the receiver had no row for 02:00, so I saved a backfill. The original worker was still running and saved its copy afterward. The receiver kept both when it keyed them by attempt ID or schedule revision, and kept just one when both writers used the job's stable ID and the original due instant. Where a job owes two copies, I'd apply that key separately for each intended destination.

I would leave the covered hour in the message, including its UTC offset. In my insert test, dropping the offset made the two Pacific 01:00s on the fall-back day collide. Normalizing the original due time to UTC in the key kept both and ignored a retry that spelled the first instant differently.
