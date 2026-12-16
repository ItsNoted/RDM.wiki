# Configuration and troubleshooting

Edit container settings in Compose and run `docker compose up -d` in the same project directory. Keep the account database and media mounts when you upgrade.

| Setting | What it changes |
| --- | --- |
| `RDM_INITIAL_PASSWORD` | Optional strong password for first launch only |
| `RDM_GENERATE_INITIAL_PASSWORD` | Generate a first-run password, enabled by the prebuilt examples |
| `RDM_SECURE_COOKIE` | Set to `on` when an HTTPS reverse proxy terminates TLS |
| `MDM_TRUSTED_HOSTS` | Optional comma-separated allowed hostnames; not authentication |
| `MDM_DATA` | Catalog and settings path, normally `/data` |
| `MDM_STORAGE_ROOT` | Magazine path, normally `/magazines` |
| `RDM_COMICS_ROOT` | Comic path, normally `/comics` |
| `MDM_DAILY_SCAN` | Set to `off` to turn off scheduled source scans |
| `RDM_CATALOG_AUTO_CHECK` | Set to `0` to disable automatic checks; manual checks still work |
| `RDM_ZIP_MAX_BYTES` | ZIP upload limit; 10,000,000,000 bytes by default |
| `TMPDIR` | Writable scratch directory for large imports |
| `MDM_OCR_PAGES` | Maximum pages to try for OCR on eligible public-domain PDFs; default 20 |

## Common problems

- **Can't open RDM.** Run `docker compose ps`. Check the host-side port and the Docker host address. See startup messages with `docker compose logs --tail=100 rdm`.
- **No first-run password file.** RDM removes it after a password change. It may also not exist if you explicitly set the first password. Use the password you chose; changing the Compose variable does not reset an account.
- **Login loops behind a proxy.** Check that your browser uses HTTPS and that the proxy preserves the Host header. Secure cookies aren't sent over ordinary HTTP.
- **A source returns 403, 429, or 5xx.** Check whether the publisher is down, blocking automated access, or requiring an account. Don't bypass the restriction or force repeated scans. An error doesn't delete previously saved files.
- **The archive shows up but won't download.** Check whether the item is a full PDF, not a reader preview, article, or login page. Verify writable storage and free space.
- **A large import fails.** Check RDM's upload limit, proxy size and timeout settings, and room for the ZIP, scratch files, and final copies. RDM keeps at least 4 GiB free on storage it uses.
- **A cover is missing.** RDM uses publisher art first, then a saved PDF's first page where available, then a default cover. Missing art doesn't necessarily mean the file is unavailable.

## Back up and restore

Wait for scans and transfers to finish and stop RDM before copying its SQLite database. Keep `/data`, `/magazines`, and `/comics` in the backup. Restore them to their original mappings, then check both the account and saved issues. See [Installation](https://github.com/ItsNoted/RDM/wiki/Installation) for safe upgrade and migration steps.

## Local development

With Python 3.12, install `requirements.txt` and run `uvicorn --app-dir app app:app --host 127.0.0.1 --port 8080`. To run tests, install `requirements-dev.txt` and use:

~~~sh
MDM_DAILY_SCAN=off PYTHONPATH=app python -m unittest discover -s tests -v
~~~