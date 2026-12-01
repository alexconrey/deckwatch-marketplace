# deckwatch-plugin-redis

Adds a Redis sidecar to all application deployments. Injects REDIS_URL.

## Installation

Install via the deckwatch Marketplace page, or add to your plugin settings manually:

```json
{
  "name": "redis",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-redis",
    "ref": "v0.1.0",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [],
  "sha256": "1fa7995865c387313b31a5e8d8e5324c39698272491228a4015a6a70d7e3ad2d"
}
```

`sha256` pins the `plugin.wasm` asset of the v0.1.0 release: deckwatch checks the
download against it and refuses to load a binary that doesn't match. The
Marketplace install sets it for you. The plugin makes no outbound HTTP calls, so
`allowed_hosts` stays empty.

## Usage

Associate the plugin with an application, then open the **Infrastructure** tab and click **+ Add Redis Cache**.

## Source

[github.com/alexconrey/deckwatch-plugin-redis](https://github.com/alexconrey/deckwatch-plugin-redis)
