---
name: ch-advanced-search
description: Advanced search on Cochrane Library with filters like author, title, date, MeSH terms, review type. Use when the user wants filtered review search.
argument-hint: "[search terms and filters]"
---

# Cochrane Library Advanced Search

Perform a filtered search on Cochrane Library by constructing URL parameters directly.

## URL Parameter Reference

Build the search URL as `{BASE_URL}/advanced-search/search?{params}&resultPerPage=25` using these parameters:

| Param | Field | Example |
|-------|-------|---------|
| `q` | All fields (keywords) | `asthma children` |
| `title` | Title only | `inhaled corticosteroids` |
| `author` | Author name(s) | `Smith J` |
| `dateFrom` | Start date | `2020` or `2020-01` |
| `dateTo` | End date | `2025` or `2025-12` |
| `meshTerms` | MeSH terms | `Asthma/drug therapy` |
| `reviewType` | Review or Protocol | `Review`, `Protocol` |
| `reviewGroup` | Cochrane Review Group | `Airways` |
| `topic` | Topic/category | `Child health` |

Multiple parameters can be combined. For example:
```
{BASE_URL}/advanced-search/search?q=asthma+children&author=Smith+J&dateFrom=2020&dateTo=2025&resultPerPage=25
```

## Steps

### Step 1: Parse user intent

From `$ARGUMENTS`, identify which fields the user wants to filter on. Map natural language to URL parameters:
- "by author X" → `author=X`
- "in title Y" → `title=Y`
- "from 2020 to 2025" / "since 2020" → `dateFrom=2020&dateTo=2025`
- "about topic Z" → `q=Z`
- "MeSH term M" → `meshTerms=M`
- "review group G" → `reviewGroup=G`
- "reviews only" → `reviewType=Review`
- "protocols only" → `reviewType=Protocol`

### Step 2: Navigate

Use `navigate_page` to the constructed URL. **Always include `initScript`** to prevent bot detection:
```
initScript: "Object.defineProperty(navigator, 'webdriver', {get: () => undefined})"
```

### Step 3: Check access

- If the page shows a CAPTCHA or access challenge: tell the user "请在浏览器中完成验证后告知我。"
- If the URL no longer contains `cochranelibrary` after navigation, the user may have been redirected to a login/authentication page. Tell the user: "页面被重定向，请在浏览器中完成登录或认证后告知我。" Then wait.

### Step 4: Extract results

Use `evaluate_script` with built-in waiting (same as `ch-search`). Do NOT use `wait_for` — it returns oversized snapshots.

```javascript
async () => {
  // Wait for results to load (up to 10s)
  for (let i = 0; i < 20; i++) {
    if (document.querySelector('.search-results-item') || document.querySelector('.search-results__no-results')) break;
    await new Promise(r => setTimeout(r, 500));
  }

  const items = document.querySelectorAll('.search-results-item');
  const reviews = [];

  for (let i = 0; i < items.length; i++) {
    const item = items[i];
    const titleEl = item.querySelector('.search-results-item-title a, .result-title a');
    const title = titleEl?.textContent?.trim() || '';
    const href = titleEl?.href || '';
    const doi = item.querySelector('.search-results-doi, .result-DOI')?.textContent?.trim() || '';
    const cdMatch = doi.match(/10\.1002\/14651858\.(CD\d+)/) || [];
    const cdNumber = cdMatch[1] || '';
    const authorsEl = item.querySelector('.search-results-authors, .result-authors');
    const authors = authorsEl ? authorsEl.textContent.trim().split(';').map(a => a.trim()).filter(Boolean) : [];
    const dateEl = item.querySelector('.search-results-metadata .search-results-date, .result-date');
    const date = dateEl?.textContent?.trim() || '';
    const typeEl = item.querySelector('.search-results-type, .result-type, .badge');
    const reviewType = typeEl?.textContent?.trim() || '';
    const stageEl = item.querySelector('.search-results-stage, .result-stage');
    const stage = stageEl?.textContent?.trim() || '';
    const isFree = !!item.querySelector('.free-access-icon, .open-access, [class*="free"]');
    const isEntitled = !!item.querySelector('.entitled-icon, [class*="entitled"]');

    reviews.push({
      rank: i + 1,
      title, cdNumber, doi, authors, date, reviewType, stage,
      url: href,
      access: isFree ? 'Free' : (isEntitled ? 'Entitled' : 'Restricted'),
    });
  }

  const totalText = document.querySelector('.search-results__count, .results-count')?.textContent?.trim() || '';
  const paginationInfo = document.querySelector('.pagination-info, .pagination__description')?.textContent?.trim() || '';
  return { reviews, totalResults: totalText, paginationInfo };
}
```

### Step 5: Present results

Same format as ch-search. Additionally, show the applied filters at the top:

```
Search filters: author={X}, date={Y}, reviewType={Z}
Found {totalResults}. {paginationInfo}

1. {title} ...
```

## MeSH Term Searching

Cochrane Library uses MeSH (Medical Subject Headings) for precise indexing. Examples:
- `Asthma` (condition)
- `Asthma/drug therapy` (condition with subheading)
- `Adrenal Cortex Hormones/therapeutic use` (drug with subheading)

MeSH terms can be combined with keyword fields for enhanced precision.

## Notes

- URL parameter approach avoids form filling, keeping operations to 2 tool calls.
- All parameters are optional and combinable.
- If the user provides a very specific query (e.g., CD number or DOI), consider using `ch-paper-detail` instead.
- Cochrane's advanced search form is more complex than basic search; URL construction is strongly preferred over form interaction.
