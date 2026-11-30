# Changelog

All notable, user-facing changes to the **auspex-distribution** surface — the
`span-auspex` Dev Container Feature and the `curl | bash` / MDM installers — are
recorded here. This repo is **public**, so this file is simply the durable "what
changed" for the things customers install from it.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## How to maintain this

- **Every user-facing change** adds a bullet to `## [Unreleased]` under one of the
  categories below, in the same PR as the change (reviewed in the diff).
- Write for **users**, not for the git log: describe the observable change and why
  it matters, not the implementation.
- This repo ships **two independently-versioned artifacts** (the Dev Container
  Feature, versioned in `src/span-auspex/devcontainer-feature.json`; and the
  installer scripts, cut as a GitHub Release), so sections are **date-stamped**
  rather than carrying one repo version.
- **Component versions go in a short list under the date**, not in the heading —
  keep the heading a bare `## [YYYY-MM-DD]`, then list the moved components as
  bullets (`- **span-auspex Feature** — 0.5.0`, `- **Install surface** —
  installers-v0.1.0`). Omit a component the release didn't move.
- **Each change bullet leads with a bold component tag** so the reader can see at
  a glance what it touches — one of **Feature**, **Installers**, or **Shared**
  (the verify recipe / trust anchor / cross-cutting docs, or a capability that
  lands in both). Format: `- **<tag>** · **<change name>** — <description>`,
  e.g. `- **Installers** · **Bootstrap installer** — …`.
- **Publishing** (a Feature `workflow_dispatch`, or an installer Release) rolls the
  relevant `## [Unreleased]` bullets into a new dated `## [YYYY-MM-DD]` section.
- Categories are fixed: **Added**, **Changed**, **Fixed**, **Security**,
  **Removed**, **Deprecated**. `validate-changelog` (a light structural guard —
  no private-repo leak-check, no release tag-gate) keeps the shape, dates, and
  ordering honest.

## [Unreleased]

## [2026-11-30]

Published components:

- **Install surface** — `installers-v0.1.7` (GitHub Release; the MDM gate fetches a release's installer by
  version, keeps the file already at `--out` when a run fails, exits with its documented codes, and downloads
  cosign from 32-bit PowerShell)

### Added

- **Installers** · **Fetch a release's installer by version with the MDM gate** — `auspex-verify-gate.sh
  --base-url <host> --version v1.2.3` downloads that release's macOS `.pkg`, or with `--os windows` its `.msi`,
  and verifies it, so you no longer build the URL yourself. `auspex-verify-gate.ps1 -BaseUrl <host> -Version
  v1.2.3` does the same for the `.msi` that matches the device's CPU. Both require that release's own
  signature, so a genuine older installer served at the release's URL is refused, and both fall back to
  `AUSPEX_BASE_URL` for the host.
- **Installers** · **Save the gate's download under its published name** — `--out-dir` (`-OutDir`) saves the
  verified installer in a directory under its published name, such as `auspex_1.2.3_darwin_universal.pkg`.
  With `--version` and no `--out`, it goes to the current directory, ready to upload to an MDM that hosts
  packages itself.

### Changed

- **Installers** · **A failed gate run keeps the file already at `--out`** — the gate now downloads beside
  the destination and replaces it only once the new file verifies. Before, a run that failed deleted whatever
  was already at `--out` (`-Out`).

### Fixed

- **Installers** · **The MDM gates exit with their documented codes** — `auspex-verify-gate.ps1` exited 1 on
  every refusal, and `auspex-verify-gate.sh --url` exited with the download tool's code, such as 22, when the
  installer itself couldn't be downloaded. Both now exit 2 for bad arguments, 11 for a failed download and 13
  for a bad signature, so a wrapper can tell the failures apart.
- **Installers** · **The Windows MDM gate downloads cosign from 32-bit PowerShell** — Intune runs scripts in
  32-bit PowerShell by default, where `auspex-verify-gate.ps1` saw an x86 CPU and exited 16 unless cosign was
  already installed. It now reads the device's real CPU, as `auspex-scheduled-update.ps1` does.

## [2026-11-19]

Published components:

- **Install surface** — `installers-v0.1.6` (GitHub Release; adds the Windows scheduled update script and its
  loader, caches the macOS script in its loader, and fixes cosign checks under Windows PowerShell 5.1)

### Added

- **Installers** · **Keep Windows fleets on a release channel** — `auspex-scheduled-update.ps1` lets an MDM
  keep Windows devices on auspex's `stable` (or `latest`) channel without approving each release. Paste its
  short loader, `auspex-scheduled-update-loader.ps1`, into an Intune Remediation's detection script that runs
  as SYSTEM, and set your download host and channel in its first lines. Each run verifies the signed channel
  document and that release's `.msi` before `msiexec` installs it, and a failed run reports as an issue in
  Intune. See `mdm/README.md`.

### Changed

- **Installers** · **The scheduled update loader caches the script** — `auspex-scheduled-update-loader.sh`
  keeps the script it checked in its root-only state directory and runs that copy while it matches the
  loader's pinned SHA-256, so a Mac downloads the script from GitHub once per loader, not on every run. Paste
  this release's loader to get it. `mdm/README.md` now suggests running it every 12 hours.

### Fixed

- **Installers** · **Windows PowerShell 5.1 no longer fails a verified install** — cosign reports `Verified OK` on
  stderr, which Windows PowerShell 5.1 turned into a fatal error, so `auspex-install.ps1` failed every install it
  verified with cosign (the default) and every `-Channel` lookup, and `auspex-verify-gate.ps1` refused every
  installer. Both now judge cosign by its exit code alone. PowerShell 7 was not affected.

## [2026-11-12]

Published components:

- **Install surface** — `installers-v0.1.5` (GitHub Release; adds `--channel`, and the macOS scheduled
  update script and its loader)

### Added

- **Installers** · **Follow the `stable` channel** — `--channel stable` (macOS / Linux installer), `-Channel
  stable` (Windows installer) and `AUSPEX_CHANNEL=stable` (the installers and the Claude and Cursor cloud
  recipes) install the release Span has promoted after its soak period, instead of the newest one. It needs
  `--verify cosign`, the default.
- **Installers** · **Keep macOS fleets on a release channel** — `auspex-scheduled-update.sh` lets an MDM
  keep Macs on auspex's `stable` (or `latest`) channel without approving each release. Paste its short
  loader, `auspex-scheduled-update-loader.sh`, into a schedule that runs as root, such as a Mosyle Custom
  Command. The loader runs the script only when it matches the SHA-256 the release pinned. Each run checks
  the signed channel document, and installs the channel's `.pkg` (verified like the MDM gate) only when it
  is newer than what's installed. It also does a first install. Exit codes are documented in `mdm/README.md`.

### Changed

- **Installers** · **Unpinned installs read the signed channel document** — without `--version`, the
  installers now take the release from the download host's signed `releases/channels.json`, checked against
  its own pinned signer, instead of the unsigned `releases/latest/VERSION` marker. The default channel is
  still `latest`, so an unpinned install gets the same release as before. They refuse a channel that names
  no release, a pre-release on `stable`, or a release below the document's minimum. `--verify checksum` and
  `none`, which run no cosign, keep reading the marker.

## [2026-11-11]

Published components:

- **span-auspex Feature** — `0.7.0` (GHCR OCI tag/digest)
- **Install surface** — `installers-v0.1.4` (GitHub Release; from auspex 0.13.0 the macOS / Linux installer
  also places `auspex-capture`, one manifest digest pins every binary of a release, and a default Windows
  install places `auspexw.exe`)

### Added

- **Shared** · **`auspex-capture` beside `auspex` (auspex 0.13.0 and later)** — the macOS / Linux installer
  and the Feature now also download, verify (same mode as `auspex`, fail-closed) and place `auspex-capture`
  beside `auspex`: the small capture-only program coding tools run on every event, which starts in about
  half the time. From auspex 0.13.0 on it is required, and a missing or unverifiable one fails the install
  with neither binary placed. A release before 0.13.0 installs `auspex` alone, as before. The Claude and
  Cursor cloud recipes get it through the installer, and the examples now pin auspex v0.13.0.
- **Shared** · **Pin the capture binary by digest** — a digest pin names one file, so `--capture-digest`
  (macOS / Linux installer), `-CaptureDigest` (Windows installer, for `auspexw.exe`) and the Feature's
  `captureDigest` pin the hook binary beside it, self-verified the same way and before either binary is
  placed. Without it, a digest pin installs `auspex` alone, as before.
- **Shared** · **Pin a whole release with one digest** — `--manifest-digest` (macOS / Linux installer),
  `-ManifestDigest` (Windows installer) and the Feature's `manifestDigest` take the sha256 of a release's
  `manifest.json`. The install fetches that manifest by digest from your download host, checks it against
  the pin, and installs every binary it lists for the platform: `auspex`, plus `auspex-capture` on macOS
  and Linux or `auspexw.exe` on Windows. One pin covers every binary on every platform, needs no cosign, and
  places nothing unless every binary checks out. It works for auspex releases published since the download
  host stores each manifest by digest; for earlier releases, keep the per-binary `--digest` pins.
- **Shared** · **A cosign install prints the manifest pin** — after the signature check, a default install
  prints `manifest digest sha256:… pins every binary of <tag>`, ready to use as the pin.

### Fixed

- **Installers** · **Windows installer places auspexw.exe and finishes cleanly** — a default (cosign)
  install now places `auspexw.exe` beside `auspex.exe` for auspex 0.10.0 and later. Before, it placed
  `auspex.exe` alone, and `auspex install` then failed because it copies `auspexw.exe` from beside
  `auspex.exe`. The installer also no longer fails at the end, after placing the binaries, when its
  install folder isn't on `PATH` yet, as on a first install; it prints the `setx PATH` hint instead.

## [2026-10-30]

Published components:

- **Install surface** — `installers-v0.1.3` (GitHub Release; the Windows installer also places
  `auspexw.exe`, and both installers resolve `latest` more strictly; the first installers release
  published as an immutable GitHub Release)

### Added

- **Installers** · **Windows installs `auspexw.exe`** — the PowerShell installer now also downloads,
  verifies (same `-Verify` mode as `auspex.exe`, fail-closed) and places `auspexw.exe` beside `auspex.exe`:
  the windowless build Windows coding tools run on every event, which makes each hook about a third faster.
  From auspex 0.10.0 on it is required (a missing or unverifiable `auspexw.exe` fails the install, like
  `auspex.exe`); a release before 0.10.0 installs `auspex.exe` alone as before. A `-Digest` pin installs
  `auspex.exe` only, so for 0.10.0 and later put `auspexw.exe` beside it before running `auspex install`.
- **Installers** · **Verifying the installer before you run it** — the README now gives the exact `cosign
  verify-blob` command (identity and issuer) for checking an installer or MDM gate script's own signature,
  and recommends keeping a verified copy for scheduled jobs instead of piping a fresh download each run.

### Security

- **Installers** · **Stricter `latest` lookup** — with no `--version`, the macOS / Linux installer now
  fetches the unsigned `releases/latest/VERSION` pointer like every other download: HTTPS only, no redirect
  to plain HTTP, with the same time and size limits. Both installers now accept only a full release tag
  from it (`vX.Y.Z` or `vX.Y.Z-<pre>`), so a tampered pointer can't smuggle a path into the download URL.

## [2026-09-01]

Published components:

- **Install surface** — `installers-v0.1.2` (GitHub Release; adds the Claude cloud
  recipe scripts alongside the existing `curl | bash` / PowerShell bootstrap, MDM
  verify-gate, and Cursor cloud recipe)

### Added

- **Installers** · **Claude cloud capture recipe** — a `claude-cloud/` recipe
  (`install.sh` setup script + `session-start.sh` `SessionStart` launcher +
  `preflight.sh`) that captures **Claude Code cloud agents** (Claude Code on the
  web / `claude --cloud` / tag / routines). The environment setup script fetches +
  cosign-verifies the signed binary, places one **managed** hook tier
  (`/etc/claude-code/managed-settings.d/`), **provisions the org token into
  auspex's identity file** (`auspex auth set`), and wires a `SessionStart` hook
  that launches the supervised daemon in-session (which enrolls from that identity
  file). Claude cloud injects **no session secrets** and doesn't support committing
  setup to the repo, so config is supplied inline in the setup script of a
  **default cloud environment**; the org token is a **low-privilege OTel token**
  (a leak only permits posting telemetry and reading — not modifying — the capture
  config, never captured data — bounded blast radius; rotate on leak).
  Attribution resolves Claude's per-session `CLAUDE_CODE_USER_EMAIL` (then
  `git config user.email`, then a baked `AUSPEX_CLOUD_WORK_EMAIL` fallback). Token
  usage / turn enrichment / sub-agent metrics ride along via auspex's built-in
  tailer. Scripts are cosign-signed Release assets
  (`claude-cloud-install/session-start/preflight.sh`) consumed from
  `releases/latest/download/`. See `examples/claude-cloud/README.md`.

## [2026-08-31]

Published components:

- **span-auspex Feature** — `0.5.0` (GHCR OCI tag/digest)
- **Install surface** — `installers-v0.1.1` (GitHub Release; `curl | bash` / PowerShell bootstrap, MDM verify-gate, Cursor cloud recipe scripts) — supersedes same-day `installers-v0.1.0`

### Added

- **Shared** · **Pin-by-digest install** — a `digest` option (`--digest` /
  `-Digest` for the bootstrap) that pins the **exact artifact by content**: the
  install fetches it straight from the version-free content-addressed blob store
  (`<host>/blobs/sha256/<digest>`) and self-verifies `sha256(bytes)==digest`,
  bypassing version→manifest resolution. A digest is a version-free address (the
  `@sha256:…`-style pin) that survives a re-tag and needs no cosign/jq — the
  strongest supply-chain pin for a lockfile or fleet baseline. `version`/`verify`
  are not consulted for a pinned digest, and a byte mismatch, missing blob, or
  malformed digest fails closed. Obtain the digest via the by-hand two-hop
  verification or your org's published pin.
- **Installers** · **Bootstrap installer** — a piped `curl … | bash`
  (macOS/Linux) and `irm … | iex` (PowerShell, Windows) installer that fetches
  the auspex binary for the detected OS/arch from the release CDN, **verifies it
  fail-closed** (default `verify: cosign` against auspex's pinned release
  identity; `checksum` and `none` opt-downs), and installs it. Published from
  this repo's **GitHub Releases** — a second origin, independent of the artifact
  CDN — and cosign-signed.
- **Installers** · **MDM verify-gate** — a verify-before-install gate
  (`mdm/verify-gate.sh` / `.ps1`) for managed installs (macOS Mosyle `.pkg`,
  Windows Intune `.msi`): the fleet runner verifies the installer and its
  per-artifact cosign bundle fail-closed against the pinned release identity and
  **does not install on a verification failure**. Ships with Mosyle / Intune
  wiring recipes (`mdm/README.md`).
- **Shared** · **Networking guide** (`docs/networking.md`) — the exact host
  allow-list each acquisition path needs, the zero-Sigstore-egress verification
  invariant, and internal-mirror base-URL overrides (`AUSPEX_BASE_URL` /
  `AUSPEX_COSIGN_BASE_URL`) for egress-restricted / air-gapped fleets.
- **Installers** · **Cursor cloud agent recipe** — capture coding-agent activity
  from **Cursor cloud agents** (Cursor-managed Linux VMs). The recipe places one
  Cursor hook tier, runs the supervised daemon, and enrolls with Span using a
  team-scoped org token; the engineer's work email is auto-discovered from Cursor's
  agent metadata socket, so no per-user secret is needed. The scripts
  (`cursor-cloud-install.sh` / `-start.sh` / `-preflight.sh`, sourced from
  `cursor-cloud/`) are **cosign-signed and published as GitHub Release assets**,
  consumed from `releases/latest/download/` — the same trust posture as the Dev
  Container Feature. A consumer example (team-level and per-repository, plus a
  custom-image Dockerfile variant) lives in `examples/cursor-cloud/`.

### Changed

- **Installers** · **Default to `latest`** — the `curl | bash` / PowerShell bootstrap (and the Cursor cloud
  recipe) now install the **newest signed release by default**: when no `--version` / `-Version` (and no
  `--url` / `--digest`) is given, the installer resolves the download host's `latest` pointer
  (`releases/latest/VERSION`) to a concrete tag and verifies against **that** tag, so `verify: cosign` stays
  fail-closed (tag-bound — a bare `latest` can't satisfy the signed manifest's version-annotation check).
  Previously `--version` was mandatory. Pass `--version` / `AUSPEX_VERSION` to pin a release, or `--digest`
  to pin exact bytes.
- **Shared** · **Repo renamed to `auspex-distribution`** — broadened from
  `auspex-devcontainer-features` into the public distribution / trust-surface
  repo. The Feature's OCI namespace and keyless-signing identity re-anchor to
  `ghcr.io/attuned-corp/auspex-distribution/span-auspex`; old URLs redirect, but
  the new coordinates are canonical.
- **Feature** · **Shared verify recipe** — `install.sh` now sources **one shared
  verify recipe** (`src/span-auspex/verify-lib.sh`, also used by the bootstrap
  and the MDM gate) instead of carrying its own copy of the identity regex / OIDC
  issuer / cosign pins / trusted root, so there is a single source of trust
  material. Download verification behavior is at parity (still fail-closed).
- **Shared** · **Verify recipe: install by signed digest** — `verify: cosign`
  now **resolves a cosign-signed `version→digest` manifest and installs the
  artifact by digest** from the content-addressed blob store
  (`blobs/sha256/<digest>`), self-verifying `sha256(bytes)` against the signed
  digest — replacing the previous check of the binary's digest against a signed
  `checksums.txt`. The Feature, the `curl | sh` + PowerShell installers, and the
  MDM gate move together (one recipe). The bash tiers auto-provision a pinned,
  hash-checked **jq** to parse the manifest (the PowerShell installer uses native
  JSON, no jq); `AUSPEX_JQ_BASE_URL` mirrors it for air-gapped fleets.
  `verify: checksum` and `none` are unchanged.

### Security

- **Shared** · **Version-substitution gap closed in `verify: cosign`** —
  verification is now bound to the requested release tag: the signed manifest's
  version annotation must equal the tag in the install URL, and the bytes are
  fetched by the manifest's signed digest — so one release's artifact can no
  longer be served under a different version's path and pass verification. (The
  previous digest-membership check against a signed `checksums.txt` was
  tag-agnostic.)

## [2026-08-19]

Published components:

- **span-auspex Feature** — `0.3.0` (GHCR OCI tag/digest)

Initial public availability of the auspex distribution surface.

### Added

- **Feature** · **Dev Container Feature `span-auspex`** — a [Dev Container Feature](https://containers.dev/implementors/features/)
  that installs the auspex capture agent into a dev container or cloud agent and
  runs it under the auspex-owned supervisor (the posture for ephemeral
  environments with no OS service manager). Pluggable binary source (`binaryUri`)
  with fail-closed download verification — default `verify: cosign` keyless-verifies
  auspex's signed `checksums.txt` against a pinned release identity, fully offline
  via a bundled `trusted_root.json` (`checksum` and `none` tiers also available);
  user- or system-scope hook placement; and environment-driven Span enrollment.
  Published as an OCI artifact to GitHub Container Registry and cosign-signed by
  digest.
