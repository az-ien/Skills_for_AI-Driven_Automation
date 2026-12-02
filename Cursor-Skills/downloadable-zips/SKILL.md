---
name: downloadable-zips
description: "Serve a zip the user can right-click and save. Use whenever the user asks for a zip, a downloadable folder, or a download link."
---

# Downloadable zip files

When the user asks for a zip, a downloadable folder, or a download link, give them one public `https` link they can right-click and save. Do not tell them to open the Files tab or the Artifacts tab.

A `http://127.0.0.1` link does not open in the user's browser. The Artifacts tab lists zip files but does not offer Download. Do not put the zip only in `/opt/cursor/artifacts`. Do not upload it to Litterbox, tmpfiles.org, or any other file host. Do not give a relative markdown link, a `file://` path, an artifacts path, or Files-tab instructions as the download.

## Build the zip

1. Pack the archive with the `zip` command. Keep the folders at the root of the zip.
2. Save it in the workspace under a folder of the same name, for example `Structural-Monitoring-Image-Spacing/Structural-Monitoring-Image-Spacing.zip`.
3. Run `unzip -t` on that zip. It must report no errors. Confirm `file` reports a Zip archive.

## Serve it on this agent

Serve that exact file with a small Python HTTP server. Leave the server running in tmux for the rest of the agent session.

- Session name: `zip-download`. Start it with `tmux -f /exec-daemon/tmux.portal.conf`. If that config path is missing, use tmux without `-f`.
- Bind `0.0.0.0` on an uncommon port. Do not use 3000, 5173, 8080, or 26000–26999. Reuse the port already in use by `zip-download` when that server is already running. If you restart it, keep every zip from this session on the new server.
- Support `GET` and `HEAD`. A `HEAD` response must be `200` with `Content-Type: application/zip`, `Content-Length`, and `Content-Disposition: attachment; filename="<zip name>"`.
- The local path is the zip file name, for example `http://127.0.0.1:47631/Structural-Monitoring-Image-Spacing.zip`.

## Publish a link the user can open

`127.0.0.1` is this agent machine. Publish the local server with a Cloudflare quick tunnel and give the user that hostname.

1. If `/tmp/cloudflared` is missing, download `https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64` to `/tmp/cloudflared` and mark it executable.
2. Run it in tmux session `zip-tunnel`: `/tmp/cloudflared tunnel --url http://127.0.0.1:<port> --no-autoupdate`. Reuse the existing tunnel when it already points at this server.
3. Read the `https://<name>.trycloudflare.com` URL from the tunnel log.
4. Download `https://<name>.trycloudflare.com/<zip name>` with curl. The bytes must match the workspace zip, and `file` must report a Zip archive. If the hostname does not resolve on the first try, wait and retry before sending the link.

## What to tell the user

Reply with one markdown link whose title is the zip file name and whose URL is the public `https` tunnel URL, including the zip file name. Tell them to right-click that link and choose **Save link as**. Name what is inside the zip. Say the link stays available while this agent is still running. Do not send the `127.0.0.1` address.
