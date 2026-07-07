# Linksafe Acceptance Tracking

This repository is used to track acceptance findings for the Linksafe / 連特國際 website and WebAdmin verification.

## Current Context

- Site: https://linksafe.iware.com.tw/
- Admin: https://linksafe.iware.com.tw/WebAdmin/login.php
- Acceptance date: 2026-07-07
- Scope: first-stage WebAdmin and frontend verification for Chinese and English pages.

## Confirmed Findings

### Latest News

1. Homepage news cards generate 404 links.
   - Current homepage URL pattern: `/news-detail/{slug}`
   - Working detail URL pattern: `/news_detail/{slug}`
   - Affected languages: Chinese and English.

2. Category pagination page size is abnormal.
   - After adding 7 News-category records, each category page still showed only 1 article.
   - Expected behavior should be confirmed, for example 6 articles on page 1 and the 7th on page 2.

### Product Admin

3. Product add page shows a Select2 loading error.
   - Console error: `$(...).select2 is not a function`
   - Native select still displays options, but searchable Select2 behavior may be broken.

### Content Routing To Confirm

4. About page default route still points to old content.
   - New About record is available at `/about/5` and `/en/about/5`.
   - `/about/` still defaults to an older record and needs product/engineering confirmation.

## Tested Data Notes

Acceptance test records were created in WebAdmin using titles prefixed with `[驗收測試]` or `[Acceptance Test]` so they can be identified and cleaned up later.
