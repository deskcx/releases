# releases

Distribution channel for **The Desk UAE** desktop app.

This repository holds **no source code**. It exists only so that built installers can
be downloaded publicly while the application source stays private — GitHub ties release
asset visibility to repository visibility, so public downloads require a public repo.

Binaries are attached to tagged [Releases](../../releases). They are **not** committed
to git history.

## Asset naming

Filenames are kept **stable across versions** so that permanent download links work:

| Platform | Asset |
| --- | --- |
| macOS (Apple Silicon) | `The-Desk-UAE-macos-arm64.dmg` |

This makes the following URL always resolve to the newest build:

```
https://github.com/deskcx/releases/releases/latest/download/The-Desk-UAE-macos-arm64.dmg
```

A per-version URL works the same way:

```
https://github.com/deskcx/releases/releases/download/v0.1.0/The-Desk-UAE-macos-arm64.dmg
```

## Publishing a release

Build on a Mac from `deskcx/frontend`, then attach the artifact under a stable name:

```bash
gh release create v0.1.0 --repo deskcx/releases \
  "The Desk UAE_0.1.0_aarch64.dmg#The-Desk-UAE-macos-arm64.dmg"
```

## Signing status

Builds are currently **ad-hoc signed only**. They run on the machine that built them but
are blocked by Gatekeeper elsewhere. Distributable builds require an Apple Developer ID
certificate and notarization.
