# Installation

## Start with Docker Compose

Use a Linux x86-64 Docker host with Docker Compose. Save the [root Compose file](https://github.com/ItsNoted/RDM/blob/main/compose.yaml) as `compose.yaml` in a new directory, then run from that directory:

~~~sh
docker compose up -d
docker compose ps
~~~

Open `http://<server-ip>:8080` and sign in as `admin`. Get the one-time password on the Docker host:

~~~sh
docker compose exec rdm cat /data/first-run-password
~~~

Set a new password when prompted. RDM removes the first-run password file after you change it. Existing installs keep their current password. If port 8080 is occupied, change the left side to, for example, `"8090:8080"` and open port 8090. Leave the container port at 8080.

## First time in RDM

Open **Discover**. In **Start here**, choose **Scan starter sources** to populate Discover, or **Browse Source Catalog** to choose your own. You can dismiss the guide, then run a scan later under **Admin → Sources**. If a scan has already run and the guide is not visible, go straight to Sources. A scan finds issue listings. It does not begin saving PDFs unless you explicitly configured automatic downloads.

## Choose where files go

The default uses named Docker volumes: `/data` stores the account, catalog, settings, history, and covers; `/magazines` stores magazine PDFs; `/comics` stores comics. To pick host folders for a new install, start with the [host-folder Compose example](https://github.com/ItsNoted/RDM/blob/main/examples/compose.yaml). Edit the paths on the left side, not the paths inside the container:

~~~yaml
volumes:
  - /files/RDM/data:/data
  - /files/RDM/magazines:/magazines
  - /files/RDM/comics:/comics
~~~

Create the folders on the Docker host first. The container runs as UID/GID 1000 by default and needs write access to those three folders. For new local directories at the example paths:

~~~sh
sudo install -d -m 0755 -o 1000 -g 1000 /files/RDM/data /files/RDM/magazines /files/RDM/comics
~~~

If the paths live on a NAS, verify that the share is mounted before RDM starts. Don't recursively change permissions on the entire share.

## Keep access private

The default port mapping listens on all host interfaces. Use it on a trusted network; don't forward plain HTTP to the internet. For remote access, use a trusted private network or an HTTPS reverse proxy. Preserve the Host header and set `RDM_SECURE_COOKIE=on` if the proxy terminates HTTPS.

## Upgrade or move an existing install

1. Back up all three storage locations. Let scans and downloads finish first.
2. Keep the Compose project name and the same mounts. Don't replace `/data` with an empty folder.
3. Run `docker compose pull rdm`, then `docker compose up -d`.
4. Sign in with your existing password. Verify that a saved magazine and comic still open.

To move only media, stop RDM, copy the saved files into their new writable folders, and change only the media mounts. Never use `docker compose down -v` during an upgrade or migration, and never run two containers against the same live data.

For a local build, run `docker compose -f compose.build.yaml up -d --build` from a checkout. That stack binds to localhost. A fresh local build without a configured password uses `admin` / `admin` on localhost and asks you to replace it.