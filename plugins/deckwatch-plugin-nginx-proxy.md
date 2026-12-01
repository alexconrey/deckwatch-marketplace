# deckwatch-plugin-nginx-proxy

Adds an Nginx reverse proxy sidecar. Configurable port (80, 443, 8080).

## Installation

Install via the deckwatch Marketplace page, or add to your plugin settings manually:

```json
{
  "name": "nginx-proxy",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-nginx-proxy",
    "ref": "v0.1.0",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [],
  "sha256": "cbc8ecdecb75b36dbc1689f660de10abcdfa50318192e506a589b2923064c3dd"
}
```

`sha256` pins the `plugin.wasm` asset of the v0.1.0 release: deckwatch checks the
download against it and refuses to load a binary that doesn't match. The
Marketplace install sets it for you. The plugin makes no outbound HTTP calls, so
`allowed_hosts` stays empty.

## Usage

Associate the plugin with an application, then open the **Infrastructure** tab and click **+ Add Nginx Proxy**.

## Source

[github.com/alexconrey/deckwatch-plugin-nginx-proxy](https://github.com/alexconrey/deckwatch-plugin-nginx-proxy)
