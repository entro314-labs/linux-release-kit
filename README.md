# linux-release-kit

Shared CI/CD for Linux desktop apps that are **not** Tauri (those have
[tauri-release-kit](../tauri-release-kit)): iced, COSMIC, egui, GTK-rs, C,
Go — anything that compiles to one ELF binary plus a `.desktop` file and an
icon. One reusable release pipeline builds `.deb` + `.rpm` + AppImage +
Arch `.pkg.tar.zst` natively on x86_64 and aarch64 against a pinned glibc
baseline, signs the AppImage, the RPM, the Arch package and a `SHA256SUMS`
manifest with one GPG key, verifies the draft, and publishes it — plus
companion workflows that push the same release onward to **Flathub**, a
**self-hosted pacman repository**, the **AUR**, **Fedora COPR** and the
**Snap Store**, every one of them a repack (or direct re-serve) of the
artifact users already downloaded, never a second build.

Every optional piece degrades gracefully: no credentials means that channel
skips itself with a warning, never a failed release. A *half*-configured one
fails immediately, because that is someone's intent going silently unmet.

The build step is yours (`build_command`). Packaging, signing, verification
and publishing are the kit's.

## What consumers call

| Workflow | Purpose |
| --- | --- |
| `.github/workflows/release.yml` | Tag-triggered release: build → package → sign → checksum → verify → publish |
| `.github/workflows/flatpak.yml` | Repacks the released `.deb` into a Flatpak bundle + Flathub manifest |
| `.github/workflows/arch-repo.yml` | Publishes the released `.pkg.tar.zst` into a self-hosted, Pages-served pacman repository |
| `.github/workflows/aur.yml` | Renders, validates and publishes a `-bin` PKGBUILD to the AUR |
| `.github/workflows/copr.yml` | Repacks the released `.rpm` into an SRPM and submits it to a COPR project |
| `.github/workflows/snap.yml` | Repacks the released `.deb` into a strict snap and uploads it to the Snap Store |

All six are `workflow_call` reusable workflows — fixes land here once and
every app picks them up. The last five chain off `release.yml` with `needs:`
in one caller file; see [`templates/release.yml`](templates/release.yml).

**Caller permissions.** The `release` job must grant `contents: write`,
`id-token: write` and `attestations: write` (as the template does). The
last two feed the attestation job; a caller that grants only
`contents: write` — every caller written before attestations were added —
is rejected by GitHub before any job runs (the nested `attest` job asks
for permissions the caller does not allow). Add the two lines when you bump
the kit reference.

**Pinning.** Reference the kit at a reviewed commit SHA
(`…/release.yml@<sha>`), not `@main`: the workflow runs with
`contents: write` and your signing key. Bump all six references in an app
together.

### Distribution channels

| Channel | Built from | Wired by | Signed by | Prereleases (`v1.2.3-beta.1`) |
| --- | --- | --- | --- | --- |
| Direct download (`.deb` / `.rpm` / AppImage / `.pkg.tar.zst`) | source, on ubuntu-24.04 | `release.yml` | you (GPG) | published, marked prerelease, never `latest` |
| Flathub / Flatpak bundle | the released `.deb` | `flatpak.yml` | Flathub | bundle attached to the (pre)release |
| Self-hosted pacman repository | the released `.pkg.tar.zst`, re-served | `arch-repo.yml` | you (GPG) | **skipped** — stable only |
| Arch User Repository | the released `.deb` | `aur.yml` | — (sha256 pins) | own package, `aur_prerelease_package`; else skipped |
| Fedora COPR | the released `.rpm` | `copr.yml` | COPR | own project, `copr_prerelease_project`; else skipped |
| Snap Store | the released `.deb` | `snap.yml` | Canonical | `candidate` / `beta` / `edge` channel |

A prerelease never reaches a stable user's `pacman -Syu` or `dnf upgrade`:
the channels that feed those commands either carry prereleases under a
separate name users opt into, or skip them with a notice.

Not included, on purpose: a Launchpad PPA (needs full `debian/` source
packaging and vendored dependencies for reach the `.deb` + Flatpak + Snap
already cover) and a self-hosted apt/dnf repository (takes these artifacts as
input; see [docs/SIGNING.md](docs/SIGNING.md)).

### The Arch story

Arch users get three doors, in order of preference:

1. **The pacman repository** (`arch-repo.yml`) — a real repo served by
   GitHub Pages from one shared git repo covering all your apps. Users add
   three lines to `/etc/pacman.conf` once and get installs *and upgrades*
   through plain `pacman -Syu`. No AUR account, no AUR helper, and it keeps
   working when the AUR is not accepting submissions. Hosting-repo setup is
   in the [`arch-repo.yml`](.github/workflows/arch-repo.yml) header.
   Set `r2_bucket` instead of `pages_repo` to host it in a Cloudflare R2
   bucket, which keeps no history of superseded packages.
2. **`pacman -U <release-url>`** — the release carries a native
   `.pkg.tar.zst` (with `arch` in `formats`), so a one-off install needs no
   repo at all and still gets dependency tracking and clean uninstall.
3. **The AUR** (`aur.yml`) — the discovery listing, for when the AUR is
   open. Leave the job wired with `dry_run: true` (or without the SSH key):
   it validates every release and publishes the day you flip it on.
   Prereleases go out as their own package, `aur_prerelease_package`
   (`myapp-beta-bin`): it `provides` the plain name and `conflicts` with the
   stable `-bin` package, so a machine holds one or the other, never both,
   and a stable install is never upgraded to a beta. Without that input a
   prerelease tag skips the AUR with a notice.

One version rule binds all three: Arch forbids `-` in `pkgver`, and the
hyphens are **deleted**, not underscored — `1.2.3-beta.1` becomes
`1.2.3beta.1`, which `vercmp` sorts *before* `1.2.3` (the underscore form
sorts after it, i.e. a beta would out-rank the stable release).

The pacman repository carries **stable releases only** and skips a
prerelease tag with a notice. It cannot serve a beta under a second name
without a second build: `pkgname` is baked into the `.pkg.tar.zst`'s
`.PKGINFO` by nfpm at package time, and rewriting it means re-tarring a file
whose `.sig` and `SHA256SUMS` line cover the original bytes — the "bytes
users get are the bytes on the release" rule would be gone. Under the stable
name it would reach every `pacman -Syu` user. The beta routes for Arch users
are therefore the AUR package above and door 2: `pacman -U <release-url>` of
the prerelease `.pkg.tar.zst` the release still carries, which installs
under the stable `pkgname` at a version `vercmp` puts below the stable
release it precedes, so that release upgrades it normally.

## The glibc rule

The one constraint that shapes this kit: glibc is forward-compatible only.
A binary built on Ubuntu 24.04 dies on 22.04 with `GLIBC_2.39 not found`,
and the AppImage bundles everything *except* glibc. So `release.yml` builds
on **`ubuntu-24.04` / `ubuntu-24.04-arm`** (glibc 2.39 — Ubuntu 24.04+,
Debian 13+, Fedora 40+, RHEL 10+) and exposes that as the `runner_x86_64` /
`runner_aarch64` inputs. Raise the baseline deliberately. Never point them at
`ubuntu-latest`.

The baseline was glibc 2.35 (`ubuntu-22.04`) until GitHub began retiring
that image (deprecation from 2026-09-17, removal 2027-04-17, brownouts
before it). Moving to 24.04 drops Ubuntu 22.04, Debian 12 and RHEL 9 for the
direct downloads, the AUR and COPR packages; Flatpak and Snap users are not
affected. An app that must keep those distros can still pass
`runner_x86_64: ubuntu-22.04` / `runner_aarch64: ubuntu-22.04-arm` until the
image is gone.

Flatpak and Snap are exempt — they link against their own runtime — which is
why those workflows run on newer images. The AUR and COPR repacks inherit
the baseline from the `.deb`/`.rpm`.

## New app checklist

1. **Copy the caller** — `templates/release.yml` →
   `.github/workflows/release.yml` (fill in `app_display_name`,
   `product_name`; for private app repos also `releases_repo` + the
   `RELEASES_TOKEN` secret). Delete the channel jobs you do not ship.

2. **Packaging directory** — `packaging/linux/` with:
   - `nfpm.yaml` from [`templates/nfpm.yaml`](templates/nfpm.yaml) — deb +
     rpm + Arch metadata, runtime dependencies per distro, file layout
     (COSMIC apps/applets: start from
     [`templates/nfpm-cosmic.yaml`](templates/nfpm-cosmic.yaml) instead)
   - `<product_name>.desktop` from
     [`templates/myapp.desktop`](templates/myapp.desktop)
   - `<product_name>.png` — 256×256 icon whose basename equals the desktop
     file's `Icon=` key (the workflow checks)
   - `<app.id>.metainfo.xml` from
     [`templates/metainfo.xml`](templates/metainfo.xml) — needed for Flathub,
     and what GNOME Software / KDE Discover show for the native packages too
   - optional: a full hicolor icon tree (16–512 px + `scalable/`), mapped in
     `nfpm.yaml` with `type: tree`

3. **Build command.** The default is a Rust app at the repo root:
   `cargo build --release --locked --target "$RK_TARGET"`, binary at
   `target/$RK_TARGET/release/$RK_BINARY`, with fmt + clippy gates before
   the build. Anything else: `rust: false` plus your own `build_command` /
   `binary_path`. Build-time `-dev` packages go in `apt_packages`; runtime
   dependencies go in `nfpm.yaml`. The GPG key is imported — and its
   passphrase preset — *before* `build_command` runs, so a bad key fails
   fast; it also means the build and every script it invokes can sign with
   the key, so treat them as trusted release code (see
   [docs/SIGNING.md](docs/SIGNING.md)). These variables are exported to
   `build_command`, `binary_path` and `nfpm.yaml` alike:

   | Variable | x86_64 leg | aarch64 leg |
   | --- | --- | --- |
   | `RK_TARGET` | `x86_64-unknown-linux-gnu` | `aarch64-unknown-linux-gnu` |
   | `RK_ARCH` | `x86_64` | `aarch64` |
   | `RK_DEB_ARCH` | `amd64` | `arm64` |
   | `RK_RPM_ARCH` | `x86_64` | `aarch64` |
   | `RK_VERSION` / `RK_TAG` | `1.2.3` / `v1.2.3` | same |
   | `RK_PRODUCT` / `RK_BINARY` | `product_name` / `binary_name` | same |
   | `RK_BINARY_PATH` | resolved binary (after the build) | same |

4. **CHANGELOG.md** at the repo root. The pipeline refuses to release a tag
   `vX.Y.Z` without a `## [X.Y.Z]` heading, and that section becomes the
   release notes.

5. **Signing (optional)** — `LINUX_GPG_PRIVATE_KEY` (+ `LINUX_GPG_PASSPHRASE`)
   signs the AppImage, the RPM and `SHA256SUMS`. Full setup in
   [docs/SIGNING.md](docs/SIGNING.md). Unset = unsigned, with a notice.

6. **Channel credentials (all optional)**:
   - Flathub: none for the bundle; submitting to Flathub is a manual PR with
     the manifest the workflow emits as an artifact
   - pacman repo: `ARCH_REPO_TOKEN` (fine-grained PAT, Contents:RW on the
     hosting repo) after the one-time hosting-repo setup in the
     [`arch-repo.yml`](.github/workflows/arch-repo.yml) header; stable
     releases only
   - AUR: `AUR_SSH_PRIVATE_KEY` (public half registered on your AUR account);
     to publish prereleases, `aur_prerelease_package` (see "The Arch story")
   - COPR: `COPR_API_CONFIG` (the config file from
     copr.fedorainfracloud.org/api, pasted whole); create the project and
     enable its x86_64/aarch64 chroots first. Prereleases are built in a
     second project, `copr_prerelease_project` (same chroots), that users
     enable separately; the package keeps its name — the project is the
     boundary, since each one is its own repository and a stable user never
     enabled the beta one. Without that input a prerelease tag skips COPR
     with a notice.
   - Snap: `SNAPCRAFT_STORE_CREDENTIALS` (`snapcraft export-login`), after
     `snapcraft register <name>`; plus `snap/snapcraft.yaml` from
     [`templates/snapcraft.yaml`](templates/snapcraft.yaml)

7. **Release ritual** — the tag is the trigger. With
   [`@entro314labs/release-kit`](https://www.npmjs.com/package/@entro314labs/release-kit)
   as the local half (see below):

   ```bash
   pnpm release 0.2.0      # or: patch / minor / major / (infer from commits)
   ```

   Or by hand: bump `Cargo.toml` + `Cargo.lock`, add the CHANGELOG heading,
   commit, `git tag -a v0.2.0 -m "MyApp v0.2.0" && git push origin v0.2.0`.

8. **If a leg fails** — resume, don't recycle. The pipeline reuses an
   existing draft release for the tag, so retry via dispatch with only the
   failed leg (the other leg's assets are already on the draft):

   ```bash
   gh workflow run release.yml --ref v0.2.0 -f tag=v0.2.0 -f build_targets=linux-aarch64
   ```

   `--ref` runs the workflow file as it was at the tag; the pipeline checks the tag out
   regardless of what was dispatched, so the retried leg is built from the same commit
   the other leg was. "Re-run failed jobs" on the original run is the other retry path,
   and the only one once the release is already published.

   A release already PUBLISHED for the tag is never reused — the run fails
   loudly; bump the version instead.

## AppImage self-update (optional)

An AppImage has no package manager behind it; the AppImage update tools
(AppImageUpdate, `appimageupdatetool`, and launchers such as Gear Lever or
AppImageLauncher that use them) read update information embedded in the
file and fetch only the changed blocks via a `.zsync` published next to it.
Turn it on with:

```yaml
appimage_update_info: 'gh-releases-zsync|<owner>|<repo>|latest|<product>_*_$RK_ARCH.AppImage.zsync'
```

- `<owner>|<repo>` is where the assets are **served**: `releases_repo` when
  set, otherwise the app repo. Preflight fails the run if they disagree —
  an updater pointed anywhere else silently never finds an update.
- `$RK_ARCH` is expanded per leg, so one value covers x86_64 and aarch64;
  the file pattern must match the leg's own `<product>_<ver>_<arch>.AppImage.zsync`
  or the leg fails.
- `latest` follows GitHub's latest release, which never points at a
  prerelease or a draft: installs update to the newest stable release.

Each leg checks that `--appimage-updateinformation` returns exactly the
configured string, uploads `<product>_<ver>_<arch>.AppImage.zsync` beside the
AppImage (covered by `SHA256SUMS`), and `verify-release` refuses to publish
without it. Other forms appimagetool accepts (`zsync|<url>`,
`pling-v1-zsync|…`) pass through with a notice, unchecked.

## Smoke test before upload (optional)

`smoke_test: true` makes every build leg exercise its packages on its own
runner before anything is uploaded — the other checks only read metadata, so
a startup panic or an unresolvable library would otherwise ship:

- **`.deb`** — its `Version` must carry the tag (catches an `nfpm.yaml` with
  a hard-coded version); `apt-get install` must resolve every declared
  dependency name on the baseline distro; `ldd` must resolve every library
  the installed `/usr/bin` binaries link. The build's own `-dev` packages are
  on that runner, so a library *missing* from `depends:` still passes — only
  a clean machine catches that.
- **AppImage** — extracted and started under Xvfb with `smoke_args`; it must
  still be running when the 15 s timeout kills it, and its output must not
  contain `panicked at`, `symbol lookup error` or `error while loading shared
  libraries`.

The app therefore has to stay up for 15 s with no GPU and no user input. If
it needs a flag for that (an empty window, no first-run dialog), pass it in
`smoke_args`; a flag that makes it exit (`--version`) fails the test.

## The local half: release-kit

`release.yml` starts at the pushed tag. Everything before it — choosing the
version, writing it into the manifests, rolling `## [Unreleased]` into the
heading the changelog guard checks for, tagging, pushing — is
[release-kit](https://github.com/entro314-labs/release-kit)'s job. For a
Rust app the whole configuration is a `release.config.json` at the repo
root:

```json
{
  "versionFiles": ["Cargo.toml", "Cargo.lock", "packaging/linux/*.metainfo.xml"],
  "publish": null,
  "steps": ["version", "changelog", "tag", "push"]
}
```

and `"release": "release-kit"` in `package.json` scripts (or
`npx @entro314labs/release-kit@<pinned>`). It stops at `push` on purpose: the
tag push triggers this pipeline, and the pipeline owns building, signing and
the GitHub release. Do NOT add `release` to `steps` — both would try to
create it and the second fails. `Cargo.lock` is scoped to the crate named in
the sibling `Cargo.toml`, so dependency versions in it are left alone. A
half-finished run is resumed by re-running it.

The MetaInfo file is in that list because AppStream carries its own copy of
the version, and a `<release>` entry that disagrees with the binary is what
software centres show users. `templates/metainfo.xml` marks the tag with
`<!-- x-release-kit-version-date -->`, which rewrites the version and the date
together on every release; the `<description>` stays yours to write. Needs
release-kit 2.9.0 or newer — before that the marker is inert and the entry
silently goes stale.

This kit has no post-release version-bump job — with release-kit writing
the version *before* the tag there is nothing left to bump afterwards, and
two writers racing on `Cargo.toml` is how the tauri kit grew its
`post_release_bump` switch.

## Asset naming

Every downstream workflow matches on these exact names; they are built from
`product_name` and the bare version, never from what a tool happens to emit:

| Format | x86_64 | aarch64 |
| --- | --- | --- |
| `.deb` | `<product>_<ver>_amd64.deb` | `<product>_<ver>_arm64.deb` |
| `.rpm` | `<product>-<ver>-1.x86_64.rpm` | `<product>-<ver>-1.aarch64.rpm` |
| Arch | `<product>-<pkgver>-1-x86_64.pkg.tar.zst` (+ `.sig`) | `<product>-<pkgver>-1-aarch64.pkg.tar.zst` (+ `.sig`) |
| AppImage | `<product>_<ver>_x86_64.AppImage` | `<product>_<ver>_aarch64.AppImage` |
| AppImage update (`appimage_update_info` only) | `<product>_<ver>_x86_64.AppImage.zsync` | `<product>_<ver>_aarch64.AppImage.zsync` |
| Checksums | `SHA256SUMS`, `SHA256SUMS.asc`, `<FPR>.asc` | |
| SBOM (source-level, one per release) | `<product>_<ver>.spdx.json`, `<product>_<ver>.cdx.json` | |

A prerelease `1.0.0-beta.1` keeps its dash in the `.deb`/AppImage names. The
`.rpm` carries RPM's tilde form in its header (`Version: 1.0.0~beta.1`, which
sorts *before* `1.0.0` as it should), but its filename uses a dot
(`<product>-1.0.0.beta.1-1.x86_64.rpm`): GitHub rewrites `~` in an asset name
to `.`, and the kit names the file the way it will be stored. The Arch `pkgver` deletes the hyphens
(`1.0.0beta.1` — see "The Arch story" for why not underscores), the AUR
follows the same rule under its own package name, the Snap Store channel
maps to `beta`, and GitHub marks the release as a prerelease. Which channels
carry a prerelease at all is in the channel table.

## Nix package updates (optional template)

If the app repo also carries a Nix package that wraps the released binaries
(`nix/package.nix`, e.g. `appimageTools.wrapType2` over the AppImage), copy
[`templates/update-nix.yml`](templates/update-nix.yml) to
`.github/workflows/`. On each stable release it downloads the x86_64 and
aarch64 files the package uses, checks them against `SHA256SUMS`, computes
Nix SRI hashes (`sha256-` + base64 of the raw digest), rewrites `version`
and the two `"<arch>-linux" = "sha256-…";` lines, and opens a PR — or does
nothing if the file already pins that version or the `nix/update-<ver>`
branch exists. Prereleases are never pinned. Set `PRODUCT` (and
`RELEASES_REPO` if you use one) in its `env:` block.

Three caveats, all GitHub's:

- **`on: release` needs a non-`GITHUB_TOKEN` publish.** Events caused by
  `GITHUB_TOKEN` do not start workflows. `release.yml` publishes with
  `RELEASES_TOKEN` when it is set and with `GITHUB_TOKEN` otherwise — in
  the second case the release event never fires and only
  `workflow_dispatch` runs this.
- **The event fires where the release lives.** With `releases_repo` set,
  `release: published` happens on the mirror, not the app repo; dispatch
  it manually (or from the release pipeline) instead.
- **The PR is opened with `GITHUB_TOKEN`,** so it needs *Settings → Actions
  → General → Allow GitHub Actions to create and approve pull requests*,
  and it will not trigger your `pull_request` CI — close and reopen it, or
  swap in an App token, if a green check is required to merge.

## Cross-repo tokens

Needed only for private app repos (per app, or org-level shared to selected
repos):

- `RELEASES_TOKEN` — fine-grained PAT, **Contents: Read and write** on the
  releases repo only. Required whenever `releases_repo` is set. The AUR,
  COPR and Flathub recipes point at the release assets and download them
  anonymously on every user's machine — a private releases repo cannot back
  them.

Fine-grained PATs EXPIRE; calendar the renewal.

## Cost notes

Everything here runs on Linux runners; GitHub-hosted ARM runners are free on
public repos and bill at the standard Linux rate on private ones. The levers
that matter:

1. **Gates before builds** — with `rust: true` the fmt/clippy gates run
   before the compile, so a lint failure costs seconds.
2. **Ship only what you sell** — `targets` drops a leg you don't ship;
   `formats` drops a format nobody downloads.
3. **Resume instead of recycling** — a failed leg is re-dispatched alone
   against the same draft (see the release ritual).
4. **Channels are cheap** — flatpak/arch-repo/aur/copr/snap each take a few
   minutes and download rather than rebuild. Run them with `dry_run: true` /
   no credentials first; they validate end to end without publishing.

## Docs

- [docs/SIGNING.md](docs/SIGNING.md) — the GPG key, what it signs, what
  users run to verify, pacman/apt/dnf repository notes
- [templates/](templates/) — the caller workflow, `nfpm.yaml` (+ the COSMIC
  variant `nfpm-cosmic.yaml`), desktop entry, AppStream MetaInfo,
  `snapcraft.yaml` and the optional `update-nix.yml` to copy into an app

## Relation to the other kits

| Kit | For | Model |
| --- | --- | --- |
| [release-kit](../release-kit) | any repo | local: version → changelog → tag → push |
| [tauri-release-kit](../tauri-release-kit) | Tauri apps (mac/win/linux, updater, stores) | reusable workflows |
| **linux-release-kit** | non-Tauri Linux desktop apps | reusable workflows |
| [go-release-kit](../go-release-kit) | Go CLIs | copy-in GoReleaser templates |

### Shared with tauri-release-kit

The Flatpak and AUR workflows here started as the tauri kit's and diverge
only where the Tauri assumptions did (default runtime, default dependencies,
asset lookup by exact name). Beyond those two files the kits carry the same
logic in several places, each hand-copied, none generated:

- `aur.yml` — the prerelease `pkgver` rule (hyphens deleted so `vercmp`
  sorts a beta below the stable release)
- `flatpak.yml` — manifest generation, the binary lookup from the `.deb`,
  and its `|| true` pipefail guard
- `release.yml` — the semver `make_latest` guard in the publish step,
  `RELEASES_TOKEN` used only when `releases_repo` is set, the RPM signature
  check (`rpmkeys --dbpath`, one explicit keyring), the verify-release asset
  contract and step summary, and the checksums / SBOM / attestation jobs
- `templates/release.yml` — the concurrency group keyed on `github.ref_name`
- `arch-repo.yml` — the staging half (hosting-repo clone or init, pruning,
  `repo-add` in an Arch container, database signing, the 950 MiB Pages guard,
  the re-stage-on-rejected-push retry). The tauri kit's copy first builds its
  packages from the released `.deb`, and refuses to overwrite a package file
  already in the repository, since its rebuilt bytes would differ.

**A fix to any of them is ported both ways, in the same change.** The
2026-09-27 audit found F-04 (AUR pkgver ordering), F-15 (`RELEASES_TOKEN`
gating), F-18 (`make_latest`) and F-24 (the flatpak pipefail guard) were all
fixes that had landed in one kit and not the other.

## License

[MIT](LICENSE)

## Retrying a release

Use one caller repository per release destination. GitHub concurrency groups are
repository-local. Route all writers for a shared destination through that caller.
Publication queues by destination and checks the source tag again before publishing.
A reused draft must retain the source repository and commit marker in its notes.
For an older or mismatched draft, inspect its contents and rebuild all targets in a
fresh draft. Keep only the formats, architectures and signing key in the selected plan.
