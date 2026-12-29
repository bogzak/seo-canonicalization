# Canonicalization cases

The sites, observations and reports are fictional. All dates are in December 2026, UTC.

## Two declarations on a page

> Our crawler flagged two pages with multiple canonicals. How many actually disagree? Give me the counts and affected URLs only.

On 27 December all three requests to `https://museum.example` returned 200 directly. The table contains every canonical from the original HTML head and the HTTP `Link` headers. There is no `base` element. Rendering leaves the head unchanged.

| Source path | HTML href | HTTP canonical target |
|---|---|---|
| `/plan` | `/plan` | Absent |
| `/plan?src=mail` | `/plan` | `https://museum.example/plan` |
| `/plan?src=qr` | `/plan` | `https://museum.example/plan?src=qr` |

**One conflict in three sources.** Five declarations appear across three responses. Two pages have two declarations each. On `/plan?src=mail` both resolve to `https://museum.example/plan`. Only `/plan?src=qr` has distinct targets, the plan and the QR URL itself.

## Which addresses belong to the cycle?

> We need all three lake map links to keep working. We prefer `/lake` in Yandex. How many pages are in the loop, and which template should we fix?

On 27 December all four paths at `https://trails.example` allowed YandexBot and returned full maps with 200, no redirects, no indexing restrictions and no HTTP canonicals. The shared map template inserts one canonical in each HTML head. The lake pages offer the same route and download. The ridge map is a separate destination.

| Path | Map ID | Canonical path |
|---|---|---|
| `/lake?src=club` | L7 | `/lake` |
| `/lake` | L7 | `/blue` |
| `/blue` | L7 | `/lake` |
| `/ridge` | R4 | `/ridge` |

**The cycle has two members, `/lake` and `/blue`.** Trace `/lake?src=club → /lake → /blue → /lake`. The club URL leads into the cycle. The ridge map points to itself.

**One fix.** Of the four URLs checked, three belong to the lake group and one serves as a control. The map template should emit `https://trails.example/lake` for all three L7 pages. Only the output for `/lake` needs to change.

**Retest.** Open each link and download the route. All L7 pages should point directly to the self-referencing lake page. Keep R4 and its own canonical intact. Check Yandex Webmaster after a new crawl for any reported alternative. The current selection is unknown.

## An older Google crawl shows page one as canonical

> We fixed page two on 22 December. Search Console still lists page one as its canonical. Should we change the template again? Both pages belong in search.

The old listing template at `https://gallery.example` pointed every page to page one. Search Console's indexed report for `/posters?page=2`, read on 26 December, shows `/posters` as both the declared and Google-selected canonical. The last crawl was on 20 December.

On 27 December both pages allowed Googlebot and returned 200 with no indexing restrictions or HTTP canonicals. Each initial and rendered head pointed to its own URL. The sitemap listed both.

| Path | Poster IDs | HTML navigation |
|---|---|---|
| `/posters` | P1, P2 | Next links to `/posters?page=2` |
| `/posters?page=2` | P3, P4 | Previous links to `/posters` |

**Keep both pages.** Replacing page two with page one loses P3 and P4. The reported crawl predates the fix. This group of two URLs needs no further template changes based on the available evidence.

**Retest.** Follow Next, open P4, then load page two directly and confirm the same IDs. Check that page one retains P1 and P2. Recheck both indexed reports after Google crawls the new version. If the mismatch persists, compare Google's fetched content with these lists before opening another ticket.

## Two identical strings point to different pages

> The response at `https://shop.example/books/guide` declares `item` as canonical in an HTTP Link and the HTML head. The first HTML base href is `/library/`. Is the target repeated?

**One conflict.** The header points to `/books/item`. The HTML link resolves to `/library/item`. Compare both destinations and the intended book before keeping one absolute declaration. Verify the raw response and rendered head again.

## Two declarations became one stored target

> The conflict disappeared from the second crawl. Did the template change?

A header points to `/item?ref=A`. The HTML head points to `/item?ref=B`. Both declarations are applicable and the original response is identical in the two captures. The second crawl drops `ref` and records both targets as `/item`.

**The conflict remains in the response.** Only the crawl setting changed. Compare the selected products on the original destinations before choosing a preferred URL. If only the second export survived, the number of distinct original targets would be unknown.

## Did one pair of duplicates disappear?

> The new report dropped a pair. Can we consolidate the two outlet pages now?

On 27 December a full OpenLinx 0.1.0rc1 Crawl grouped `/outlet/east` with `/outlet/west`. Both said “View stock” and linked to both warehouses in the menu. The main buttons opened different stock lists. On 28 December another completed Crawl recorded the same East page. It fetched West with status 206. The saved duplicate report listed neither URL.

**The change is unresolved.** Even if the request names only East, West is part of the original pair. The second response does not establish the full West page. Check the request and response range and obtain a complete representation before comparing the text and members again.

**Keep both paths while checking.** Follow each main button and verify the warehouse and available item IDs. If both stock lists still serve different tasks, preserve them. If a later comparable Crawl measures both as indexable singletons, count one lost pair across two URLs. That result alone cannot justify a shared canonical.
