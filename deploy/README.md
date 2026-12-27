# Install OpenGPS

The installation guide is in the documentation, in [English](../docs/en/install/before.md) and in [Spanish](../docs/es/install/before.md). It can also be read at [opengps.dev](https://opengps.dev/en/docs/install/before/).

| Page | What it has |
|---|---|
| [Before installing](../docs/en/install/before.md) | The ways to install, the files, the containers, the databases and what you need |
| [Prepare the server](../docs/en/install/server.md) | A new Ubuntu server and the domain |
| [The variables](../docs/en/install/variables.md) | The required ones and the optional ones |
| [The ways to install](../docs/en/install/methods.md) | With Docker Compose on a port of the server, with Caddy, with a Cloudflare tunnel, with Dokploy or with Coolify |
| [After installing](../docs/en/install/after.md) | The first account, setting it up from the console, connecting the GPS devices and trying it without devices |
| [Updating](../docs/en/install/update.md) | Installing a new version, building from the code and moving from git to images |
| [Backups and restoring](../docs/en/install/backups.md) | The backups, and restoring from the console or by hand |
| [Move an installation](../docs/en/install/migrate.md) | Taking a platform that already works to a new server |
| [If something does not work](../docs/en/install/troubleshooting.md) | What to check, and what is worth knowing |

This folder has the installation files: one folder for each way to install (`docker-compose/`, `caddy/`, `cloudflare/`, `dokploy/` and `coolify/`), the variables (`.env.example`, with `generate-env.sh`) and the recipes of the images.

<!-- The consoles installed before 0.20.0 link to #instalar-una-versión-nueva: keep this anchor. -->
<a id="instalar-una-versión-nueva"></a>

## Install a new version

It is in [Updating](../docs/en/install/update.md#install-a-new-version) ([in Spanish](../docs/es/install/update.md#instalar-una-versión-nueva)): from the console, with Dokploy or Coolify, or by hand.
