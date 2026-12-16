# Using RDM

## What each section does

| Section | Use it to |
| --- | --- |
| **Discover** | Browse cataloged publications and open an issue list. Switch between magazines and comics. |
| **Source Catalog** | Find optional archives and add the runs you want. |
| **Indexer** | Search cataloged issues and text extracted from saved PDFs. Remote results can include metadata without a downloadable file. |
| **Public Domain** | Browse eligible public-domain issues by title and decade. Freely readable does not always mean public domain. |
| **My Library** | Find the magazines and comics you've actually saved. |
| **What's New** | See recent additions to the library. |
| **Files** | Inspect saved files and remove individual copies. |
| **Insights** | See catalog and saved counts, storage use, and download reliability. |
| **Downloads** | Monitor active and queued transfers, retry failures, and clear history. |
| **Sources** | Manage configured archives, scans, and enable/disable controls. |
| **Settings** | Set account, download, and application preferences. |
| **About** | Read about RDM. |
| **Activity** | See live scans, transfers, imports, and catalog refreshes from the top bar. |

## From Discover to your library

Open a title and choose **Download** on an issue. Where available, **Download all** queues missing issues. The download appears in **Downloads**. When it is finished, choose **Read** from the listing or open it in **My Library**. For a dedicated reader, try [Okular](https://okular.kde.org/) or [Komga](https://komga.org/).

Use **Pause queue** to stop new transfers from starting without canceling the one already in progress. **Stop and clear queue** cancels active and waiting transfers and removes their partial files, not completed files. **Retry failed** retries failures. **Clear failed** clears failed history, and **Clear history** clears finished or interrupted entries without removing downloaded files.

In **Settings → Downloads**, set between one and three simultaneous transfers or enable automatic cleanup of completed history. Automatic downloading is off by default. If you enable it, review which sources it applies to.

## Add files you already have

Choose **My Library → Import ZIP** for a collection of PDFs. Select or enter a magazine, review the proposed issue numbers and dates, and then save. Filenames and readable first-page text help RDM identify issues. Review image-only or uncertain matches by hand.

For one PDF, open a magazine and select **Add missing issue**. Use **Organize Files** to preview file names or year folders; it does not overwrite an existing destination. **Delete PDF** in Files deletes the saved copy after confirmation, but keeps the issue listing.

Magazine PDFs normally save under `/magazines/<publication>/<year>/`. A missing year goes into `Unknown year`. Comics are separate under `/comics`. See [Configuration and troubleshooting](https://github.com/ItsNoted/RDM/wiki/Configuration-and-troubleshooting) for large imports and storage support.