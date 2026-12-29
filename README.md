# SEO Canonicalization

**Should every product URL with a query string point to the same canonical?** This Agent Skill compares what visitors get at each address, checks the site's declarations and separates them from the URL Google or Yandex selected.

[Instructions](SKILL.md) · [Examples](examples/english.md) · [Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

## One mug, two sizes and a campaign link

> We want both mug sizes to have their own search entries. Our postcard link must still record the campaign. Which canonical should the product template emit for each URL?

On 27 December 2026 a signed-out test at `https://shop.example` used the same locale and an empty cart for each visit. All three pages allowed Googlebot and YandexBot, returned 200 directly with product details and had no indexing restrictions. Each HTML head declared the same canonical before and after rendering. There were no HTTP canonical headers.

| Path | Selected size | Item added to cart | Current canonical path |
|---|---|---|---|
| `/mug` | 300 ml | M300 | `/mug` |
| `/mug?src=card` | 300 ml | M300 | `/mug` |
| `/mug?size=large` | 600 ml | M600 | `/mug` |

The postcard changes only campaign attribution. The large size has its own stock and price. The size selector and sitemap already use the two product addresses without campaign tags.

**Change the canonical for the large mug.** This group of three URLs needs one template fix. Keep `https://shop.example/mug` as the canonical for the first two rows. For the 600 ml selection, emit this element in the HTML head.

```html
<link rel="canonical" href="https://shop.example/mug?size=large">
```

**Acceptance test.** Open all three links directly and repeat the cart test. Expect M300, M300 and M600 in that order. Check that the postcard still records `src=card` and that the size selector opens the large mug. Verify one canonical per page in the initial and rendered head, with no competing HTTP header. Check each engine's reported choice separately after a fresh crawl, where available.

## The count stayed the same. Did the duplicates change?

Use the [OpenLinx query and worked example](references/canonicalization-cases.md) for two saved Crawls. Four affected pages can keep the same total while all four change partners. Before choosing one representative, check what each primary button actually opens.

## Try it in a chat or from a folder

- **Chat.** Attach the single Markdown edition, `seo-canonicalization.md`, or paste the instructions and relevant references. Copy the question and observations above through the sentence about the sitemap. Ask for the three canonical targets and a cart test.
- **Folder.** Open the complete `seo-canonicalization` folder in a file-aware agent. Ask it to read `SKILL.md` and count the conflicting declarations in the first case in `examples/english.md`. Compare its counts with the worked result.

For your own case, supply the exact URLs, what visitors should be able to do and which pages you want in search. Include available redirects, HTML, HTTP headers and dated search reports. With just one response you can check its declarations. To decide whether one page can replace another, include both.

## Install

Review the [skill instructions](SKILL.md). From your project directory, run the [skills CLI](https://github.com/vercel-labs/skills) for the agents you use.

```sh
npx skills add bogzak/seo-canonicalization --project --agent codex --agent claude-code
npx skills list --project
```

Open a new session. Use `$seo-canonicalization` in Codex or `/seo-canonicalization` in Claude Code.

For a specific version, open the [releases](https://github.com/bogzak/seo-canonicalization/releases), download `seo-canonicalization.zip` and verify it against `SHA256SUMS`. Extract the ZIP into an empty folder. Place the entire `seo-canonicalization` folder in `.agents/skills/` for Codex or `.claude/skills/` for Claude Code.

For a manual update, save your edits outside the skills directory. Move the previous skill folder out of that directory before installing the new one. Extracting over an old copy can leave retired files in place.

If you extracted the folder next to your project, you can also install it from there.

```sh
npx skills add ../seo-canonicalization --project --agent codex --agent claude-code
```

## Included references

- Follow the [group decision guide](references/canonicalization.md) to trace declarations, distinguish redirects and test a preferred URL.
- Consult the [worked cases](references/canonicalization-cases.md) for product options, pagination, language versions and search reports.
- Apply the [evidence and acceptance criteria](references/evidence.md) to separate owner preferences, site signals and dated search reports.
- Run the [optional OpenLinx queries](references/openlinx.md) to retrieve declarations and target responses from a saved schema 1 crawl.

[Change history](CHANGELOG.md) · [License](LICENSE)
