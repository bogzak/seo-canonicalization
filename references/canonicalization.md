# Decide what a URL can replace

Topic `canonicalization.variants`. Google and Yandex web search, reviewed 2026-12-27. Use with [evidence and acceptance](evidence.md).

## Inspect declarations before grouping

Keep every occurrence, location and target. Inspect the initial HTML head, HTTP `Link` headers (also for PDFs) and rendered head if scripts can change the value. Resolve relative references against the applicable base. Keep the raw value. Check malformed URLs, targets outside the agreed host set and conflicting signals without silently normalizing application parameters or slashes.

Check identical literals in different contexts. At `https://shop.example/books/guide`, an effective `<base href="/library/">` makes HTML `href="item"` resolve to `/library/item`. An HTTP `Link: <item>; rel="canonical"` on the same response resolves to `/books/item`. For HTML inspect [the document base](https://html.spec.whatwg.org/multipage/urls-and-fetching.html#document-base-urls), including the first applicable base href. For [HTTP Link](https://www.rfc-editor.org/rfc/rfc8288.html#section-3.1) use the response URI. HTML base does not apply to a header. Review any `anchor` context override separately. This identifies a conflict even when the strings match. Verify both destinations and publish one absolute URL for the intended equivalent.

| Observation | Interpretation |
|---|---|
| No inspected response, incomplete parse or no raw fields | Unknown. A blank summary alone cannot distinguish absence from conflict. |
| No valid declaration in the inspected sources | Report scope. A unique page can be valid without an explicit declaration. Check the template requirement before raising an issue. |
| Several applicable occurrences, one verified destination before crawler normalization | Repeated signal. Verify the destination. A single maintained producer is a simplification option. Repetition alone does not require a fix. |
| One stored target after a crawler transformation | Check the original references and their base URLs. Without them the number of distinct declared destinations is unknown. |
| Multiple distinct destinations | Conflict. Show each source and target. Check the intended equivalent before choosing one. Keep this branch ambiguous even if destinations later converge. |
| A representative points to itself | A normal terminal declaration. It cannot confirm engine selection. |

[Google's canonical guidance](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls?hl=en) recommends choosing one declaration method. Use one consistent absolute target across the page, internal links and sitemap where appropriate. A sitemap is a weaker signal. Do not prescribe `robots.txt` or `noindex` to select a preferred copy. If the owner wants exclusion, establish that goal separately.

A conflict in the extracted links can also depend on an attribute the crawler did not retain. Inspect each original `rel`, `media`, `hreflang`, `type` and `lang` before applying the engine's rules. Keep inapplicable annotations separate from declarations that disagree.

## Follow directed links

Keep declarations and actual HTTP redirects as distinct edges. For each source follow an unambiguous target until a self-reference, no further declaration, unresolved target, conflict, failed request or repeated URL. Record every step and its type. In a chain, test each intermediate page before proposing a direct destination. If a target is unreachable, mark equivalence unknown.

A repeated URL within the current path closes a cycle. Report only the repeating segment as members. For `/x → /a → /b → /a`, `/x` enters the cycle and remains a dependent source. Count that cycle once regardless of starting URL. When multiple targets conflict, inspect all branches separately and leave the source unresolved. A chain of declarations alone does not establish transitive equivalence.

## Decide per group

1. Compare the main content and actual actions on similar snapshots. Establish what another page lacks. A selected SKU, regional availability, distinct list items or a different service can outweigh identical boilerplate. When redirects hide a former page, use reliable earlier content or the migration map.
2. Check each potential representative's actual access, response, restrictions and own declarations. For an intended public destination verify substantive content, usable final response and no applicable exclusion. A blank page with HTTP 200 is insufficient. Verify the engine's robot can read the relevant signals. Check the other URL's purpose before removing any intentional restriction.
3. Choose an outcome.
   - **Keep separate** when the user would lose a meaningful result and independent search entries are intended. Correct misleading declarations while preserving distinct destinations.
   - **Keep accessible copies** when equivalent variants must work directly. Point agreed copies to the preferred, eligible URL. Preserve required selection and tracking state.
   - **Redirect a retired equivalent** only when direct use of the former address may end and the destination preserves the user's task. Verify the old and new behavior, including parameters and locale. [Google distinguishes permanent from temporary moves](https://developers.google.com/search/docs/crawling-indexing/301-redirects).
   - **Defer the change** if the group, goal or scope is uncertain. Name the missing comparison and show which decision it would change.
4. Check for other signals before blaming one tag. [Google groups similar main content and selects a representative](https://developers.google.com/search/docs/crawling-indexing/canonicalization). [Yandex may disregard a declaration](https://yandex.ru/support/webmaster/ru/robot-workings/canonical) when the pages differ materially, the target redirects or is excluded, the target belongs to another domain or subdomain, or declarations conflict or form a chain. Keep engine-specific expectations separate.
5. Retest each changed source, the final target, an independent counterexample and at least one path a visitor uses. Confirm the intended content and state remain available. Record subsequent search observations separately.
