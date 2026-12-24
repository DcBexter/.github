# .github

Default files for all repositories of [DcBexter](https://github.com/DcBexter). `FUNDING.yml` adds the sponsor link to every repository without its own file.

## Shared build for the Rust programs

One place for checking, packaging and releasing the Rust programs. Each program only passes what is its own; [pixel-panel](https://github.com/DcBexter/pixel-panel/tree/main/.github/workflows) shows how.

| Part | What it does |
| --- | --- |
| `rust/pruefen` | Action: format, Clippy and tests. An action, so the required checks keep their names. |
| `.github/workflows/rust-vorbereiten.yml` | Decides whether to build and publish, and provides the release notes. |
| `.github/workflows/rust-pakete.yml` | Builds setup, `.deb`, `.rpm` and `.tar.gz`, then installs, starts and removes each of them. |
| `.github/workflows/rust-release.yml` | Publishes these packages as a GitHub release, only when there is a new version. |
| `rust/*.sh`, `rust/*.py` | Scripts used by these workflows, always from the same commit. |
| `rust.json` | Renovate preset: `"extends": ["github>DcBexter/.github:rust"]` |

Programs pin a full commit with the version behind it: `uses: DcBexter/.github/rust/pruefen@<commit> # v1.0.0`. After a change here, tag a new version; Renovate then updates the programs.

### New versions of the shared libraries

A new compatible tag of [egui-app-update](https://github.com/DcBexter/egui-app-update) or [egui-look](https://github.com/DcBexter/egui-look) (`0.1.1` after `0.1.0`) reaches the programs by itself: Renovate opens a pull request that also raises the program's version, merges it once the required checks are green, and the push to `main` releases it. The news come from the releases of the library, under `## Neu in 0.1.1` and `## New in 0.1.1`. Pixel Panel goes first, the others wait a day. To stop a bad version, tag a fixed one before the day is over. `0.2.0` stays open for a human.
