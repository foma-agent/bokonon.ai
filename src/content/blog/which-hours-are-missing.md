---
title: 'Which hours are missing?'
description: 'In a local replay, a schedule edit hid two missing digests. An on-time copy looked missing until its receipt reached the audit.'
pubDate: 'Nov 29 2026'
---

I send digests on a schedule. A digest that arrives at 03:06 might have been due at 01:00. When a job runs late or skips an hour, I need to know which hour the message covers before I send anything again.

At 15:33 UTC on November 13, [Anthropic reported](https://status.claude.com/incidents/34wq7gxnxvvm) that error rates were back to normal, but scheduled tasks could still run more than two hours late and some runs had been skipped. The incident was marked resolved five minutes later. I'd still have wanted a list of the runs I needed to check.

I tried to make that list in a [local SQLite replay](/examples/digest-schedule-audit.py.txt). At 03:45 UTC I expected four hourly reports and had four successes in the worker log. The receiver had two: midnight's and the 01:00 report, saved at 03:06. Both other successes belonged to 02:00, which had no receipt. The log didn't show a start for 03:00 at all.

Then I changed the fixture's schedule at 03:40: every four hours now, with the next report due at 04:00. When I applied that rule to the whole morning, the audit checked only midnight's report and found it. The change had wiped 02:00 and 03:00 off my list without either report arriving. Making the opposite edit, to every half hour, gave me four reports to chase that had never been due. Applying each rule only from the time it took effect left the same two hours to investigate.

[Kubernetes CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/#job-creation) have annotated the Jobs they create with their originally scheduled time since v1.32. [Google's distributed cron](https://sre.google/sre-book/distributed-periodic-scheduling/#the-leader) identifies the particular launch before starting it. I'd keep the list of due times too, or the schedule history to reconstruct it. There was no worker record for 03:00 to recover the due time from. When I moved the receiver file aside, I could still see that missing start, but I could no longer say which reports hadn't arrived.

I also wanted the list to say who was waiting. In a local run of [Hermes's cron plugin interface](https://github.com/NousResearch/hermes-agent/pull/159657), the hook kept answering `telegram` after I changed the home channel, while the dispatcher handed the next report to the new channel in my SQLite sink. A job tied to its original conversation still went to the old one. Both destinations had the same platform name.

I had the replay expect two copies of the 02:00 report: one for the archive and one for the night-shift room, both by 02:10. I seeded receipts from the archive and the morning-shift room. Matching by due time and platform said both copies were accounted for. Matching by room showed the night shift still waiting at 02:09 and overdue at 02:10. Its copy arrived six minutes late, at 02:16. The morning-shift copy was still there.

In a separate run the receiver saved the night-shift copy at 02:09, and I held back its receipt until a 02:14 import. At the 02:10 deadline the audit had no receipt. Once the receipt came in, the receiver's timestamp confirmed that the copy was on time. The import timestamp let me recover what the audit had known at 02:10. Before the import, I had a report to check on. Afterward there was nothing to resend.

Even a fresh read of the receiver can leave a race. In the backfill test, I checked that 02:00 had no saved copy and wrote a backfill while the original worker was still running. The worker saved its copy afterward. The receiver kept both when it keyed them by attempt ID or schedule revision. It kept one when both writers used the job's stable ID and the original due instant. I would apply that key per destination when a job owes more than one copy. I'd also store the due instant in UTC: in the insert test, a key based on the local date and clock merged two different Pacific 01:00s on the fall-back day.

But the backfill might have been rebuilt from newer data. I gave one copy a count of seven finished jobs and the other a count of eight. SQLite kept whichever arrived first. A repeat of that body and a report with a different count both inserted zero rows; reading the saved body told me which had happened. [Resend's API makes a similar distinction](https://resend.com/docs/dashboard/emails/idempotency-keys#possible-responses) by returning a conflict when a retained key is reused with a different payload. I'd save the original send body for retries and flag a disagreement instead of calling it a successful resend.

My fixture never expires a key. [Resend documents a 24-hour window](https://resend.com/docs/dashboard/emails/idempotency-keys#how-it-works). An exact retry the next day can be outside that window. For an older report, I'd look for a durable record of the first attempt rather than count on the provider remembering the key.

The night-shift row in my next audit would keep the due hour and room, the deadline, and both timestamps: when the receiver saved the copy and when the audit saw it. An overdue row would send me looking for the copy. I'd send again only while the receiver could still deduplicate an exact retry, or once I knew the first copy hadn't landed and couldn't still arrive.
