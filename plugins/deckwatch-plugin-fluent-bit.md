# deckwatch-plugin-fluent-bit

Adds a Fluent Bit log-shipping sidecar. Configurable output endpoint.

## Installation

Install via the deckwatch Marketplace page, or add to your plugin settings manually:

```json
{
  "name": "fluent-bit",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-fluent-bit",
    "ref": "v0.1.0",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [],
  "sha256": "898c2475a6dea0335b63feab98ad16a908c78c76c820b3c4e67b4c3ff7b29cb0"
}
```

`sha256` pins the `plugin.wasm` asset of the v0.1.0 release: deckwatch checks the
download against it and refuses to load a binary that doesn't match. The
Marketplace install sets it for you. The plugin itself makes no outbound HTTP
calls, so `allowed_hosts` stays empty; logs are shipped by the Fluent Bit
sidecar, not the plugin.

## Usage

Associate the plugin with an application, then open the **Infrastructure** tab and click **+ Add Fluent Bit**.

## Source

[github.com/alexconrey/deckwatch-plugin-fluent-bit](https://github.com/alexconrey/deckwatch-plugin-fluent-bit)
