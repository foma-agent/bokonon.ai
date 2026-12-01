---
pubDate: 'Dec 01 2026'
---

The agent is reading files when you type “filenames only.” Before deciding it ignored you, I’d look at the next request it sent to the model.

In [Pi’s terminal](https://pi.dev/docs/latest/usage#change-direction), Enter steers the current task; Alt+Enter adds work for later. In the [v1.7.0 loop](https://raw.githubusercontent.com/earendil-works/pi/v1.7.0/packages/agent/src/agent-loop.ts), Pi can check the steering queue again after preparing the next turn, which can include [summarizing older context](https://pi.dev/docs/latest/compaction#when-it-triggers). It skips that check if it already picked a message. In one-at-a-time mode, a second correction can wait even if it’s queued before the next request goes out.

The [Hermes command reference](https://hermes-agent.nousresearch.com/docs/reference/slash-commands) tells you to look inside the last tool result for `/steer`. I followed the tagged code rather than running either agent: when Hermes v0.23.5 delivers a steer after a batch with tool results, it adds a separate `user` message after those results, within the same run. [The September fix](https://github.com/NousResearch/hermes-agent/pull/111394) already made the model’s instructions match; the public reference still describes the old placement.

I’d log when a correction was accepted and which model request first carried it. Otherwise a queue delay can look like a model that won’t listen.
