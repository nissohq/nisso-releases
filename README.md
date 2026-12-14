# Download Nisso for Mac: free, open-source AI agent app

Installers and engine packs for [Nisso](https://nisso.app), a self-hosted AI agent app for macOS: a team of AI bots that works on your own Mac and asks you when something needs your decision.

**[Download the latest release (.dmg, about 124 MB)](https://github.com/nissohq/nisso-releases/releases/latest)**

Requires macOS 13 or later on Apple silicon. There is no Intel, Windows or Linux version of the app.

## Install

1. Download `Nisso-<version>-arm64.dmg` from the [latest release](https://github.com/nissohq/nisso-releases/releases/latest), open it and drag Nisso into Applications.
2. Open Nisso. macOS refuses the first time, because the app is not notarized by Apple. Allow it once: [step-by-step guide](https://nisso.app/install).
3. Check the download. Each release contains `latest-nisso.json` with the SHA-256 of the `.dmg`. It must match the output of `shasum -a 256 Nisso-<version>-arm64.dmg`.

After the first start Nisso updates itself from this repository. It checks every update before installing it and asks before it restarts.

## What is in a release

| File | What it is |
|---|---|
| `Nisso-<version>-arm64.dmg` | The installer for Apple silicon Macs |
| `latest-nisso.json` | Version and SHA-256 of the installer; the app reads it to check for updates |

Releases named `engine-v...` and `server-v...` hold the parts that Nisso downloads and checks by itself. You do not need to download them by hand.

## Not sure yet?

- What Nisso does, with screenshots: https://github.com/nissohq/nisso
- Website, FAQ and install guide: https://nisso.app
- What is experimental: running the bots on your own server (VPS) and sharing a bot with another person. See the [README](https://github.com/nissohq/nisso#what-is-experimental).
- Coming from Hermes Agent or OpenClaw? Nisso can import your agents, skills, MCP servers, memories and conversations, and leaves the old install unchanged.

## Source and licence

The source code and the issue tracker are at [github.com/nissohq/nisso](https://github.com/nissohq/nisso). Nisso is licensed under the Apache License 2.0. Please open issues there, not here.
