# eris-marzban

A fork of [Marzban](https://github.com/Gozargah/Marzban) v0.8.4 (AGPL-3.0) with two additions:

- **Nodes only, with per-node inbounds** — the panel only manages, nodes serve. Each node runs only
  the inbounds ticked for it, and `local-node.sh` runs a node on the panel server itself.
  See [NODE_ALLOWED_INBOUNDS.md](NODE_ALLOWED_INBOUNDS.md).
- **User activity** (off by default) — a globe button on every user opens hourly upload/download
  per node, the sites and services they connected to, what they are using right now, the IPs they
  connected from and the apps that fetched their subscription. Kept in its own SQLite file for a
  few days (4 by default). See [USER_ACTIVITY.md](USER_ACTIVITY.md).

Everything else is upstream Marzban v0.8.4; its README is in [README-marzban.md](README-marzban.md).

## Install

On a server that runs the official Marzban (`/opt/marzban`):

1. Back up your database (for SQLite: `cp /var/lib/marzban/db.sqlite3 /var/lib/marzban/db.sqlite3.bak`).
2. In `/opt/marzban/docker-compose.yml` set `image: ghcr.io/eris4444/eris-marzban:latest`
   (or a fixed release such as `v1.0.0` from [Releases](https://github.com/eris4444/eris-marzban/releases)).
3. `cd /opt/marzban && docker compose pull && docker compose up -d`
4. If configs should keep working on the panel server too, run `bash local-node.sh` there.

One small database migration adds a nullable column (`nodes.allowed_inbounds`); no existing row is
changed. The image is the official `gozargah/marzban:v0.8.4` image with this project's code copied
on top, so its Python packages and Xray binary are the ones you already run.

To turn on user activity, add `USER_ACTIVITY_LOG = True` to `/opt/marzban/.env` and run
`docker compose up -d` again.

## Privacy

User activity records which sites your users connect to. Mind their privacy and the law where you
run the service, and tell your users what is kept.

## Tests

CI builds the dashboard, runs the unit tests, and runs end-to-end tests with real nodes on SQLite,
MySQL 8 and MariaDB before every image is pushed to `ghcr.io/eris4444/eris-marzban`.

## License

AGPL-3.0, like Marzban. Copyright of the original code: Gozargah.
