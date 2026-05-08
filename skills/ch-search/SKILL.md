---
name: ch-search
description: Search for Cochrane Reviews on Cochrane Library. Use when the user wants to find reviews by keyword on Cochrane Library.
argument-hint: "[search keywords]"
---

# Cochrane Library Basic Search

Search for Cochrane Reviews on Cochrane Library using Chrome DevTools MCP.

## Important: Determine the Cochrane Library base URL

Before the first operation, check the current browser page URL to determine which Cochrane Library domain the user is accessing. Store it as `BASE_URL`. Common patterns:
- Direct access: `https://www.cochranelibrary.com`
- Institutional proxy: URL containing `cochranelibrary` in the hostname (e.g. WebVPN or EZProxy)

Use whatever origin the user's browser is currently on. If no Cochrane Library page is open, ask the user which URL to use.

## Steps

### Step 1: Navigate to search results

Use `navigate_page` to go to:

```
{BASE_URL}/search?q={QUERY}&resultPerPage=25
```

Where `{QUERY}` is the URL-encoded search keywords from `$ARGUMENTS`.

**Important**: Always include `initScript` to prevent bot detection:
```
initScript: "Object.defineProperty(navigator, 'webdriver', {get: () => undefined})"
```

### Step 2: Check access

After navigation, verify the page loaded correctly:
- If the page shows a CAPTCHA or access challenge: tell the user "请在浏览器中完成验证后告知我。"
- If the URL no longer contains `cochranelibrary` or `search`, the user may have been redirected to a login/authentication page. Tell the user: "页面被重定向，请在浏览器中完成登录或认证后告知我。" Then wait.
- Otherwise, proceed.

### Step 3: Extract search results

Use `evaluate_script` with built-in waiting. Do NOT use `wait_for` — it returns the full page snapshot which can exceed token limits.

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

    // Extract CD number from DOI or URL
    const doi = item.querySelector('.search-results-doi, .result-DOI')?.textContent?.trim() || '';
    const cdMatch = doi.match(/10\.1002\/14651858\.(CD\d+)/) || [];
    const cdNumber = cdMatch[1] || '';

    // Authors
    const authorsEl = item.querySelector('.search-results-authors, .result-authors');
    const authors = authorsEl ? authorsEl.textContent.trim().split(';').map(a => a.trim()).filter(Boolean) : [];

    // Date
    const dateEl = item.querySelector('.search-results-metadata .search-results-date, .result-date');
    const date = dateEl?.textContent?.trim() || '';

    // Review type: "Review" or "Protocol"
    const typeEl = item.querySelector('.search-results-type, .result-type, .badge');
    const reviewType = typeEl?.textContent?.trim() || '';

    // Stage: version/publish stage
    const stageEl = item.querySelector('.search-results-stage, .result-stage');
    const stage = stageEl?.textContent?.trim() || '';

    // Open access indicator
    const isFree = !!item.querySelector('.free-access-icon, .open-access, [class*="free"]');
    const isEntitled = !!item.querySelector('.entitled-icon, [class*="entitled"]');

    reviews.push({
      rank: i + 1,
      title,
      cdNumber,
      doi,
      authors,
      date,
      reviewType,
      stage,
      url: href,
      access: isFree ? 'Free' : (isEntitled ? 'Entitled' : 'Restricted'),
    });
  }

  const totalText = document.querySelector('.search-results__count, .results-count')?.textContent?.trim() || '';
  const paginationInfo = document.querySelector('.pagination-info, .pagination__description')?.textContent?.trim() || '';

  return { reviews, totalResults: totalText, paginationInfo };
}
```

### Step 4: Present results

Format results as a numbered list:

```
Found {totalResults}. {paginationInfo}

1. {title}
   Authors: {authors}
   Date: {date} | Type: {reviewType} | Stage: {stage}
   CD Number: {cdNumber} | DOI: {doi}
   Access: {Free/Entitled/Restricted}

2. ...
```

## Key CSS Selectors

| Element | Selector |
|---------|----------|
| Result items | `.search-results-item` |
| Title link | `.search-results-item-title a, .result-title a` |
| Authors | `.search-results-authors, .result-authors` |
| DOI | `.search-results-doi, .result-DOI` |
| Date | `.search-results-metadata .search-results-date, .result-date` |
| Review type | `.search-results-type, .result-type, .badge` |
| Stage | `.search-results-stage, .result-stage` |
| Free access indicator | `.free-access-icon, .open-access, [class*="free"]` |
| Total results | `.search-results__count, .results-count` |
| Pagination | `.pagination-info, .pagination__description` |

## URL Parameters

| Param | Description | Example |
|-------|-------------|---------|
| `q` | Query string | `asthma+children` |
| `resultPerPage` | Results per page | `25`, `50`, `100` |
| `startPage` | Page number | `1`, `2`, `3` |
| `sortBy` | Sort order | `relevance`, `date` |

## Notes

- Results include CD numbers (e.g., `CD012345`) needed for detail extraction, PDF download, and citation export.
- CD numbers are extracted from the DOI pattern: `10.1002/14651858.CD012345`
- This skill performs at most 2 tool calls: `navigate_page` + `evaluate_script`.
