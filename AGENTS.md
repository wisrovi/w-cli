# `w-cli` (`wisrovi.dev`) — Agent Rules

## Mandatory Counter & Data Synchronization Rule
- **Real & Always-Synchronized Counts:** Every numeric counter in `index.html` (including `preprintsList`, `<tr class="preprint-row">`, Hero stats, Academic Research stats, `prep_filter_all`, `preprints_toggle_btn`, Footer, and both `i18nData.en` and `i18nData.es`) **MUST always reflect the exact, real count** of items currently registered in `index.html`.
- Whenever a new preprint, IEEE paper, PyPI package, or MCP server is added or removed, audit and update **all** HTML occurrences and **both** `i18nData.en` and `i18nData.es` entries in the same change. Never leave stale hardcoded numbers (such as `26` when `preprintsList.length === 53`).
- Validate inline JavaScript syntax before pushing to `gh-pages`.
