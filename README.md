# releases

Distribution channel for **The Desk UAE** desktop app.

This repository holds **no source code**. It exists only so that built installers can
be downloaded publicly while the application source stays private — GitHub ties release
asset visibility to repository visibility, so public downloads require a public repo.

Binaries are attached to tagged [Releases](../../releases). They are **not** committed
to git history.

## Asset naming

Filenames are kept **stable across versions** so that permanent download links work.
Since in-app updates shipped in v0.3.0, a release needs four assets:

| Asset | Purpose |
| --- | --- |
| `The-Desk-UAE-macos-arm64.dmg` | Installer. The website Install page links to it. |
| `The-Desk-UAE-macos-arm64.app.tar.gz` | Update payload the updater downloads. |
| `The-Desk-UAE-macos-arm64.app.tar.gz.sig` | Minisign signature for the payload. |
| `latest.json` | Update manifest the updater polls. |

These make the following URLs always resolve to the newest build:

```
https://github.com/deskcx/releases/releases/latest/download/The-Desk-UAE-macos-arm64.dmg
https://github.com/deskcx/releases/releases/latest/download/latest.json
```

A per-version URL works the same way:

```
https://github.com/deskcx/releases/releases/download/v0.3.0/The-Desk-UAE-macos-arm64.dmg
```

### Rename the files before uploading

**GitHub derives an asset's name from the uploaded file's basename**, replacing spaces
with dots. `tauri build` writes names like `The Desk UAE_0.3.0_aarch64.dmg`, so uploading
a build artifact as-is produces `The.Desk.UAE_0.3.0_aarch64.dmg`.

The `file#text` syntax in `gh release create` does **not** rename anything — it sets the
asset's *display label*, which is cosmetic. Publishing v0.3.0 with

```bash
# Wrong. Uploads as The.Desk.UAE_0.3.0_aarch64.dmg
gh release create v0.3.0 --repo deskcx/releases \
  "The Desk UAE_0.3.0_aarch64.dmg#The-Desk-UAE-macos-arm64.dmg"
```

produced `The.Desk.UAE_0.3.0_aarch64.dmg` and `The.Desk.UAE.app.tar.gz`, and every
permanent link 404'd until the assets were renamed after the fact.

Copy the artifacts to their stable names first, then upload the copies. The steps below
do that. If a release is already published under wrong names, rename each asset in place
rather than reuploading:

```bash
gh api --method PATCH /repos/deskcx/releases/releases/assets/<id> -f name=<stable-name>
```

## Publishing a release

Build on a Mac from `deskcx/frontend`. Bump `version` in both `package.json` and
`src-tauri/tauri.conf.json` first — the updater compares the running app's version
against `latest.json`.

### 1. Build with the signing key in the environment

`tauri build` only emits `.app.tar.gz.sig` when the signing key is present. Without it
the build still succeeds and still produces a tarball, but there is no signature, and
the updater rejects an unsigned payload against the `pubkey` in `tauri.conf.json`.

| Variable | Value |
| --- | --- |
| `TAURI_SIGNING_PRIVATE_KEY` | Path to `~/.tauri/desk-updater.key` |
| `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` | Empty string — this key has no password |

```bash
export TAURI_SIGNING_PRIVATE_KEY="$HOME/.tauri/desk-updater.key"
export TAURI_SIGNING_PRIVATE_KEY_PASSWORD=""
npm run tauri build
```

`createUpdaterArtifacts: true` in `tauri.conf.json` is what produces the tarball and the
`.sig` alongside the `.dmg`. It does **not** produce `latest.json`.

Confirm all three artifacts exist before continuing:

```
src-tauri/target/release/bundle/dmg/The Desk UAE_<version>_aarch64.dmg
src-tauri/target/release/bundle/macos/The Desk UAE.app.tar.gz
src-tauri/target/release/bundle/macos/The Desk UAE.app.tar.gz.sig
```

### 2. Stage the artifacts under their stable names

```bash
VERSION=0.3.0
BUNDLE=~/projects/desk/frontend/src-tauri/target/release/bundle
STAGE=$(mktemp -d)

cp "$BUNDLE/dmg/The Desk UAE_${VERSION}_aarch64.dmg" \
   "$STAGE/The-Desk-UAE-macos-arm64.dmg"
cp "$BUNDLE/macos/The Desk UAE.app.tar.gz" \
   "$STAGE/The-Desk-UAE-macos-arm64.app.tar.gz"
cp "$BUNDLE/macos/The Desk UAE.app.tar.gz.sig" \
   "$STAGE/The-Desk-UAE-macos-arm64.app.tar.gz.sig"
```

### 3. Write latest.json

See [The update manifest](#the-update-manifest) below for what goes in each field. Write
the file into the staging directory so it uploads with the rest:

```bash
cat > "$STAGE/latest.json" <<JSON
{
  "version": "$VERSION",
  "pub_date": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
  "notes": "First line of notes.\n\nSecond paragraph.",
  "platforms": {
    "darwin-aarch64": {
      "signature": "$(cat "$STAGE/The-Desk-UAE-macos-arm64.app.tar.gz.sig")",
      "url": "https://github.com/deskcx/releases/releases/download/v$VERSION/The-Desk-UAE-macos-arm64.app.tar.gz"
    }
  }
}
JSON
```

### 4. Create the release

```bash
gh release create "v$VERSION" --repo deskcx/releases \
  --title "v$VERSION — short headline" \
  --notes-file NOTES.md \
  "$STAGE/The-Desk-UAE-macos-arm64.dmg" \
  "$STAGE/The-Desk-UAE-macos-arm64.app.tar.gz" \
  "$STAGE/The-Desk-UAE-macos-arm64.app.tar.gz.sig" \
  "$STAGE/latest.json"
```

### 5. Verify

```bash
gh release view "v$VERSION" --repo deskcx/releases --json assets \
  --jq '.assets[].name'
```

All four names must match the table above exactly. Then check that the updater's endpoint
resolves and that its `url` points at a file that exists:

```bash
curl -sL https://github.com/deskcx/releases/releases/latest/download/latest.json
curl -sIL "$(curl -sL https://github.com/deskcx/releases/releases/latest/download/latest.json \
  | jq -r '.platforms."darwin-aarch64".url')" | grep -i '^HTTP'
```

[v0.3.0](https://github.com/deskcx/releases/releases/tag/v0.3.0) is the reference for
what a correct release looks like.

## The update manifest

`latest.json` is **not generated by `tauri build`**. It is hand-written — or scripted, as
in step 3 — and uploaded as a release asset like any other. The app polls it at the
`latest/download/latest.json` URL configured under `plugins.updater.endpoints`.

| Field | Value |
| --- | --- |
| `version` | The new version, with no `v` prefix. Must match `tauri.conf.json`. |
| `pub_date` | RFC 3339 timestamp. |
| `notes` | Release notes shown in the app. Plain text — see below. |
| `platforms."darwin-aarch64".signature` | The **verbatim contents** of the `.sig` file, as one JSON string. |
| `platforms."darwin-aarch64".url` | The **versioned** tarball URL, not the `latest/download` one. |

The `signature` value is the whole `.sig` file copied in as-is — it is already a
single-line base64 blob, so it needs no further encoding. Do not paste in the public key
or a hash; the updater verifies the payload against the `pubkey` baked into
`tauri.conf.json` and refuses the update if they disagree.

The `url` must be the per-version URL, so that a client already downloading an update is
not silently redirected to a newer one mid-release.

### Notes must be plain text

`ReleaseNotesDialog` in the app renders `notes` as preformatted text, with no Markdown
parsing. Headings, bold markers and bullet syntax show up literally as `##` and `**`.
Write `notes` as plain sentences and separate paragraphs with `\n\n`.

This is the opposite of the GitHub release body, which **is** rendered as Markdown. The
two are written separately and neither is derived from the other — the release body can
be as rich as it likes.

## Signing status

Builds are currently **ad-hoc signed only**. They run on the machine that built them but
are blocked by Gatekeeper elsewhere. Distributable builds require an Apple Developer ID
certificate and notarization.

Updater signing is separate and unrelated to Gatekeeper. The minisign keypair at
`~/.tauri/desk-updater.key` only proves an update payload came from us; it does nothing
for the first install, which still goes through the right-click-to-open prompt. Installs
applied by the updater skip that prompt, because the updater writes the bundle directly
and macOS never applies the quarantine flag.
