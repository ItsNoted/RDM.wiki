# Adding sources

**Add** puts the source in your setup. **Scan** finds available issues. **Download** saves the files you select. Those are separate steps.

## Add from the Source Catalog

1. Open **Source Catalog** in the sidebar or **Admin → Sources → Browse source catalog**.
2. Pick **Magazines** or **Comics**. Search for a title, filter by category, or switch to **List** to see more results at once.
3. Read the description and issue count. Choose **Add**, or **Add multiple** and then **Add selected** to bring in several runs.
4. Follow the first scan in **Sources** or the top-bar **Activity** menu. Once the issues are indexed, open the publication in **Discover**.

**Check for updates** refreshes optional listings. It doesn't add, scan, or download anything. **New** identifies the latest catalog batch. If the update host is unreachable, RDM keeps its last good catalog or falls back to the bundled one.

Descriptions tell you what part of a run is available. A title can have missing years or issues. Verified links aren't proof that the publication is public domain.

## Add your own magazine by URL

Go to **Admin → Sources → Add source**. Enter the name and category, then paste the archive page, not the publisher's front page. Pick the matching type:

| Type | Use for |
| --- | --- |
| Publisher archive | A page with direct links to whole-issue PDFs |
| Publisher issue pages | An index that links to a separate page for each issue |
| RSS | A publisher feed with issue entries |
| Direct PDF | One authorized issue file, not a page listing multiple issues |

Save the source. RDM queues an initial scan for eligible archives and feeds. A single direct PDF is listed without a scan. Catalog-only sources may require a manual check and do not necessarily offer downloadable files. RDM doesn't bypass sign-ins, borrowing restrictions, or paywalls.

## Scan and manage sources

In **Sources**, use **Scan** to refresh one source or **Scan all** for enabled, eligible sources. Scheduled magazine scans ordinarily run at 3 a.m., 9 a.m., 3 p.m., and 9 p.m. U.S. Eastern. Disabling a source skips future scheduled scans without deleting your saved files.

If a scan finds no issues, check that the archive actually offers a complete downloadable PDF. A preview, individual article, or bibliographic listing isn't a full issue. See [Configuration and troubleshooting](https://github.com/ItsNoted/RDM/wiki/Configuration-and-troubleshooting) if the link works in your browser but not in RDM.