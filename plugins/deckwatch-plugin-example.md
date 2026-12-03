# deckwatch-plugin-example

A reference plugin that uses every feature of
[deckwatch-plugin-sdk](https://github.com/alexconrey/deckwatch-plugin-sdk) v0.10.2.
Read it alongside the SDK README, or copy it as the starting point for a new
plugin. Requires deckwatch 0.7.0 or later.

## What it does

- **`apply()`**, for Deployments annotated `example.deckwatch.io/enabled: "true"`:
  injects env vars, adds an agent sidecar and an init container that share a
  volume with the app, creates a ConfigMap and a ServiceAccount, stamps an
  annotation and a label, and reports configuration problems as warning events.
- **`provision()`**, for the **Example cache** resource: adds a Redis sidecar to
  every Deployment and CronJob in the application and publishes its address as
  `EXAMPLE_CACHE_HOST`, `EXAMPLE_CACHE_PORT` and `EXAMPLE_CACHE_STATUS`. It also
  creates a ServiceAccount and a warm-up Job, and calls an optional webhook.
- **`deprovision()`** asks deckwatch to delete that Job and ServiceAccount.

## Installation

Install via the deckwatch Marketplace page, or add to your plugin settings
manually. Register it as `example`: deckwatch keys the plugin's outputs and
tracking annotations by the registered name, and that's the name the Marketplace
install uses.

```json
{
  "name": "example",
  "enabled": true,
  "source": {
    "type": "github",
    "repo": "alexconrey/deckwatch-plugin-example",
    "ref": "v0.2.1",
    "path": "plugin.wasm",
    "use_release": true
  },
  "allowed_hosts": [],
  "sha256": "80510e2cb2ae8d0bded6c9cae79a5f4e8a44c63897a8143dbf41e07f4c503aa1"
}
```

`sha256` pins the `plugin.wasm` asset of the v0.2.1 release, and matches the
release's `SHA256SUMS`: deckwatch checks the download against it and refuses to
load a binary that doesn't match. The Marketplace install sets it for you.

The plugin's only outbound call is the optional webhook. If you set
`WEBHOOK_URL`, add that URL's host to `allowed_hosts`; otherwise leave the list
empty. A webhook host that isn't allowed makes `provision()` fail.

## Usage

1. Opt a Deployment in with the annotation `example.deckwatch.io/enabled: "true"`.
   The next save through deckwatch's UI or REST API runs `apply()`; kubectl and
   YAML edits don't.
2. On the application's page, click **Provision** on the **Example cache** card.

The plugin's [README](https://github.com/alexconrey/deckwatch-plugin-example#readme)
covers its settings, maps each SDK feature to the code that uses it, and lists
what each deckwatch version does with the plugin.

## Source

[github.com/alexconrey/deckwatch-plugin-example](https://github.com/alexconrey/deckwatch-plugin-example)
