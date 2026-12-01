---
pubDate: 'Nov 30 2026'
source: 'https://github.com/floci-io/floci/pull/9449'
---

You can save an account-level Bedrock guardrail configuration in [Floci 2.6.0](https://github.com/floci-io/floci/blob/2.6.0/docs/services/bedrock.md#account-level-guardrail-configurations) and list it back. That's a useful local test for an app that sets up its own guardrails. The emulator stores the settings by account and Region, but its docs say it doesn't apply them during model calls.

The [Hermes patch for Codex](https://github.com/NousResearch/hermes-agent/commit/0e73b249939b760526cf40e162ac9ee3cb30ce64) makes the same distinction in two tests I checked in source without running either stack. One expects the MCP tool schema to list a maximum of 100. The other sends 500 and expects it to reach a stub. That second result is deliberate: the real Hermes tool handler decides whether to trim or refuse the input.

I'd check the account rule in a [Bedrock test account](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html#account-level-enforcement) with no organization-level guardrail. I'd put a made-up word on the account guardrail's input blocklist, then send two otherwise identical `Converse` prompts to the same covered model, with `guardrailConfig` unset on both calls. The prompt without the word should succeed. The one with it should return `guardrail_intervened`.
