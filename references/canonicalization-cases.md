# Comparing real variants

## Before launch or with another crawler

For a design, give the URL pattern, allowed states, intended landing page, rule for each variant, exceptions, implementation layer and acceptance tests. Label sample URLs as proposed. With a list alone, flag candidate families and specify which pairs to compare.

Map existing exports in place. Keep each source URL, date, fetch state, initial response, destination of each redirect, HTML and HTTP declarations, restrictions, principal content and expected URL. Preserve separate occurrence rows. Join targets to their responses in the same snapshot. Missing target rows, unsupported fields and blank parsed declarations require different labels. Count distinct sources separately from occurrences. Do not mix scope or dates to complete a chain.

## Decide by visitor task

| Case | Comparison | Test the chosen rule |
|---|---|---|
| Product and offer variants | Compare actual object ID, model, seller, price, availability, preselection, images and action. Ask whether independent entries are wanted. | A direct link still opens the promised variant. A separate spare part is never merged with the product merely because the template matches. |
| Apartments or local services | Confirm building, unit or service area, access, availability and contact route. | Two units numbered 103 in different buildings can have identical titles. Keep distinct tasks separate. The owner decides the search policy for sold units. |
| Tracking, filters or sorting | In the same locale and session compare the base, each parameter alone and combinations. Capture item IDs, counts, order, stock and state. | A tracking copy can point to the base when equivalent. A store plus a pickup flag may change availability only together. Preserve meaningful choices and verify every affected template before a broad rule. |
| Page 2 and incremental loading | Compare item IDs, available onward links and final state. A shared introduction can hide disjoint results. | For a sequence intended for search, follow [Google pagination guidance](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading). Use distinct addresses with their own canonical and crawlable sequential links. Test access to an item found only on page 2. |
| Languages, regions and hosts | Compare translated main text, currency, shipping, terms, eligibility and action. Distinguish translated navigation from translated content. | Preserve meaningful language and market choices. Keep language alternates separate from preferred URL annotations. Test paths beyond the homepage before proposing a host-wide rule. |
| PDF and HTML | Inspect the actual file, headers, text, version and download use case. | Retain needed formats. For equivalent copies intended to consolidate, confirm the HTTP Link for the file and test direct download. |

For [Yandex Clean-param](https://yandex.ru/support/webmaster/ru/robot-workings/clean-param) scope the rule to verified non-content parameters and appropriate paths. Test for combined keys, exceptions and existing crawl restrictions. Apply the result only to Yandex.

## When the engine selects another URL

Keep two columns for the current site and the dated engine report. Example — “Google chose a different URL. Should we change the canonical?” If the inspected copy pointed to itself on 8 June and now points to the intended original, first check whether Google fetched the corrected version. Verify both documents, response headers, initial and rendered HTML, redirects, internal links, sitemap and alternate URLs. Investigate inconsistent signals, stale data and unexpectedly similar main content before changing another template. Use [Google's troubleshooting guidance](https://developers.google.com/search/docs/crawling-indexing/canonicalization-troubleshooting) where relevant.

## A successful lookup returned the wrong product

A store uses the first value of a form parameter named `item id`. On this store `/p?item+id=A&item%20id=B` selects A. A crawl that stripped the first key recorded `/p?item%20id=B` and received B. A successful lookup of the original string in that crawl returned the stored address for B. It supplies no response for A.

Keep the exact string, ordered name and value pairs, actual request and selected product together for each source. Check which occurrence the application uses. Compare against an authorized capture with the original query intact. If the chosen product changes, preserve both routes until the owner resolves the intended behavior. Counts of successful URLs, conflicts and distinct products can all stay the same.
