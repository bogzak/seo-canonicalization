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

## Compare saved duplicate groups

A store reports four affected URLs and two groups in both exports. First A and B share text, as do C and D. Later A pairs with C and B with D. All four changed partners. Separately, a wording change on both A and B can change their hashes together while the pair stays intact.

For OpenLinx 0.1.0rc1, run the following query once per [consistent snapshot](openlinx.md). Read every batch before filtering. Keep raw results private. The first row includes the saved Rule text for inspection as data only. Never run SQL taken from a Crawl.

```sql
WITH members AS (
  SELECT row_number() OVER (ORDER BY u.url) AS row_number, u.url, u.in_scope,
         u.fetch_state, u.status_code, u.parsed, u.parse_error IS NULL AS parse_ok,
         u.body_truncated, p.indexability, p.indexability_status, p.content_hash,
         a.url_id IS NOT NULL AS saved_hit, a.detail AS hit_detail
  FROM urls u
  LEFT JOIN pages p ON p.url_id = u.id
  LEFT JOIN affected_urls a ON a.url_id = u.id AND a.rule_id = 'exact-duplicate'
  WHERE u.is_internal = 1
)
SELECT c.id AS crawl_id, c.state AS crawl_state, c.health_calculated_at,
       (SELECT count(*) FROM urls WHERE is_internal = 1) AS internal_count,
       (SELECT count(*) FROM affected_urls WHERE rule_id = 'exact-duplicate') AS stored_hits,
       r.enabled, r.applies_to, r.thresholds,
       CASE WHEN m.row_number = 1 THEN r.reproduce_sql END AS rule_text,
       CASE WHEN m.row_number = 1 AND json_valid(c.config)
              AND json_type(c.config, '$.content_area') = 'object'
              AND (SELECT count(*) FROM json_each(c.config) WHERE key = 'content_area') = 1
            THEN json_extract(c.config, '$.content_area') END AS content_area,
       m.*
FROM members m CROSS JOIN crawl c
LEFT JOIN rules r ON r.id = 'exact-duplicate'
ORDER BY m.url
```

1. Require distinct completed Crawls, a recorded Health calculation, `enabled=1`, `applies_to=internal_pages` and an empty thresholds object. In a verified rc1 file the SHA-256 of the UTF-8 bytes of `rule_text`, without adding a newline, was `94f591933f8ddb522a9f365df7fe8486be112ac685750496f6ba894567d1cefe`. Review any different definition before proceeding. Check Scope, URL handling, robot and request settings and Content Area selectors. If `content_area` is missing, ambiguous or different, stop the comparison. Changing the extraction method can change the groups on identical HTML.
2. Check contiguous row numbers, distinct URLs, the internal total and the sum of `saved_hit` against `stored_hits`. In each file group parsed, indexable Pages by non-null Content Area hash. Expect one hit per member of each group of two or more, and zero for singletons. Decode `hit_detail` as JSON with unique keys. Verify `content_hash` and integer `pages` against the full group. An unknown indexability value for another Page with the same hash can hide a member. Leave a group unresolved if a row is missing, eligibility is unclear, counts disagree or the export is partial.
3. For each expected URL compare the **sets of full addresses** in its saved groups. Include peers outside the request. Require a fetched, parsed, in-scope 200 without errors or truncation, a measured hash and indexable status for every peer on both sides. A missing partner, a 206 or a partner now marked `noindex` can hide a former group. Report the gap separately.
4. Count distinct transitions with at least one group. When A and B become two measured singletons, both URLs share one transition from {A, B} to an empty set. When A switches partners from B to C and only A was requested, report one change of membership. Keep text changes separate.
5. Before proposing a shared canonical, compare the primary action on each page. A shared menu can link to both products while the two main buttons select different SKUs. Confirm the selected item after redirects and in the cart. Keep separate routes when merging would lose that choice. Check search engine selection independently.

Report three totals separately. Count recorded hits in each file, flag changes on addresses present in both, and membership changes among fully comparable URLs. Split unresolved URLs into those lacking their own measurement and those missing evidence for a peer. If none qualify, say how many were checked and why none could be compared.

For example, A, B and C first share text. In a later Crawl, C gains `noindex`. A and B keep their hits. If only A and B were requested, both still depend on C. Report two hits in each file, zero comparable addresses and two unresolved because their peer is no longer eligible.
