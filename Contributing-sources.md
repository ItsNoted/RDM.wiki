# Contributing sources

Start with the repository's [contribution checklist](https://github.com/ItsNoted/RDM/blob/main/CONTRIBUTING.md). Submit source metadata and links, not issue files.

## Check a source before proposing it

1. Look for the same title, edition, and run in the existing catalog. Reuse stable IDs when expanding a listing.
2. Open distinct, complete issues. Don't count previews, duplicates, article PDFs, access-gated files, or a volume bundle as individual issues.
3. Record the exact available release span and gaps. A small verification sample is not a reason to cut off an otherwise verified run.
4. Distinguish public access from permission to redistribute or public-domain status. Use a default cover if art reuse isn't verified. Existing credits are in the [magazine credits](https://github.com/ItsNoted/RDM/blob/main/docs/magazine-cover-credits.md) and [comic credits](https://github.com/ItsNoted/RDM/blob/main/docs/comic-cover-credits.md).

## Optional magazine feeds (maintainers)

The public `catalog-feed` branch carries cumulative snapshots: `app/source_catalog_feed.json` (v1) and `app/source_catalog_feed_v2.json` (v2). Each has its own increasing revision and last-good cache. Keep the original batch timestamp when extending an existing listing; assign a new UTC timestamp to each new group of sources.

- For a same-host publisher archive using `direct-publisher-pdf-v1`, test at least five distinct, complete publisher-authorized issue PDFs. Link the publisher's archive rather than rehosting files.
- For `publisher-issue-index-v1` in schema v2, include 5–500 distinct complete issue URLs, an exact issue count, and the matching latest year. Dates use `YYYY`, `YYYY-MM`, or `YYYY-MM-DD` from 2000 onward. Only use direct public HTTPS PDFs that don't need sign-in, redirects, queries, or tokens. For an approved CDN use up to eight exact PDF hosts. The existing Railway Modeller Australia public Drive allowance is narrowly scoped; it isn't a general Drive rule.
- Feed updates are metadata only. Don't include scanner code, custom rules, preview files, or cover downloads. The whole v2 feed is limited to 2 MiB and 10,000 indexed PDFs.

Checking for updates doesn't add or download anything. Once a reader adds a source, scan and reconciliation use the last good feed snapshot. A curated feed doesn't discover additional issues from the publisher by itself. Removing a link does not delete any saved copy.

## Comics

Put optional comic metadata in [app/comic-catalog.json](https://github.com/ItsNoted/RDM/blob/main/app/comic-catalog.json). Use a new stable catalog ID, include the available run with at least three complete verified direct issues, and preserve existing issue numbers and storage names. Use a small WebP if there is a reuse-cleared cover.

The daily comic link check is advisory. Once a maintainer confirms a persistent problem, add it to `app/comic-download-notices.json` under the existing slug. Use `{"issues":[2]}` for an affected issue or `{"source":true}` only for a source-wide problem. Remove the notice when the link is confirmed working. Notices don't remove the listing or change saved comics.