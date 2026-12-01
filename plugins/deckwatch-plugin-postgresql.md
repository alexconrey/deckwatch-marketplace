# deckwatch-plugin-postgresql

Adds a PostgreSQL sidecar with PVC. Injects PG_HOST, POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD, PGDATA.

## Installation

Install via the deckwatch Marketplace page, or add to your plugin settings manually:

```json
{
  "name": "postgresql",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-postgresql",
    "ref": "v0.1.0",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [],
  "sha256": "30d8fb1cef417854275b64c81b5b6aec1ec818af3be0ec3ad3d2c9943f122370"
}
```

`sha256` pins the `plugin.wasm` asset of the v0.1.0 release: deckwatch checks the
download against it and refuses to load a binary that doesn't match. The
Marketplace install sets it for you. The plugin makes no outbound HTTP calls, so
`allowed_hosts` stays empty.

## Usage

Associate the plugin with an application, then open the **Infrastructure** tab and click **+ Add PostgreSQL Database**.

## Source

[github.com/alexconrey/deckwatch-plugin-postgresql](https://github.com/alexconrey/deckwatch-plugin-postgresql)
