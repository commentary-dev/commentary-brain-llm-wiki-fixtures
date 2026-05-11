# LLM Wiki Knowledge Brain Fixture

Feature surface:
- `brain.basic`
- `brain.workspace`
- `brain.wikilinks`
- `brain.backlinks`
- `brain.basic_review_summary`
- `brain.basic_health`
- `brain.source_review`
- `brain.templates`

Intended Commentary URLs after publishing:
- PR review: `/review/github/commentary-dev/commentary-brain-llm-wiki-fixtures/pull/<pr-number>?brain=1`
- Direct document: `/review/github/commentary-dev/commentary-brain-llm-wiki-fixtures/document?branch=main&file=index.md&brain=1`
- Public reader: `/brain/github/commentary-dev/commentary-brain-llm-wiki-fixtures?file=index.md`

Expected baseline outcomes:
- Commentary detects this as a Knowledge Brain from `raw/`, `wiki/`, `outputs/`, `index.md`, `CLAUDE.md`, and `AGENTS.md`.
- The workspace groups raw notes as sources, wiki pages as wiki, generated briefs as outputs, and control files separately.
- Wikilinks from `index.md` resolve to wiki pages.
- Basic health has no critical broken-link findings in the baseline.
