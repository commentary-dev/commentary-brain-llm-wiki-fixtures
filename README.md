# LLM Wiki Source-To-Wiki Refresh Fixture

This branch changes a raw source, updates compiled wiki pages, and refreshes an output brief.

Expected Commentary outcomes:
- Brain mode is available automatically and can also be forced with `brain=1`.
- The PR summary reports changed source, wiki, output, and control files.
- Source-to-wiki review offers `raw/customer-atlas-call.md` beside `wiki/Customer Atlas.md`.
- Wikilinks resolve for `[[Billing Sync]]`, `[[Onboarding Flow]]`, and `[[Customer Atlas]]`.
- Basic health flags `[[Escalation Matrix]]` as a missing target until the page is added.

Suggested route after publishing:

```text
/review/github/commentary-dev/commentary-brain-llm-wiki-fixtures/pull/<pr-number>?brain=1&file=wiki%2FCustomer%20Atlas.md
```
