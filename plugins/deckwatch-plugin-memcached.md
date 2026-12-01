# deckwatch-plugin-memcached

Adds a Memcached sidecar to all application deployments. Injects MEMCACHED_URL.

## Installation

Install via the deckwatch Marketplace page, or add to your plugin settings manually:

```json
{
  "name": "memcached",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-memcached",
    "ref": "v0.1.0",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [],
  "sha256": "b342e0cffce3e0b53796a1f0108c1d52c3cc4d04f4e28b67bcbcc5aa773c62d5"
}
```

`sha256` pins the `plugin.wasm` asset of the v0.1.0 release: deckwatch checks the
download against it and refuses to load a binary that doesn't match. The
Marketplace install sets it for you. The plugin makes no outbound HTTP calls, so
`allowed_hosts` stays empty.

## Usage

Associate the plugin with an application, then open the **Infrastructure** tab and click **+ Add Memcached**.

## Source

[github.com/alexconrey/deckwatch-plugin-memcached](https://github.com/alexconrey/deckwatch-plugin-memcached)
