# .github

Default files for all repositories of [DcBexter](https://github.com/DcBexter). `FUNDING.yml` adds the sponsor link to every repository without its own file.

## Shared build for the Rust programs

One place for checking, packaging and releasing the Rust programs. Each program only passes what is its own; [pixel-panel](https://github.com/DcBexter/pixel-panel/tree/main/.github/workflows) shows how.

| Part | What it does |
| --- | --- |
| `rust/pruefen` | Action: format, Clippy and tests. An action, so the required checks keep their names. |
| `.github/workflows/rust-pakete.yml` | Builds setup, `.deb`, `.rpm` and `.tar.gz`, then installs, starts and removes each of them. |
| `.github/workflows/rust-release.yml` | Publishes these packages as a GitHub release, only for a tag. |
| `rust/linux.sh`, `rust/linux-probe.sh`, `rust/lizenzen.py` | Scripts used by `rust-pakete.yml`, always from the same commit. |

Programs pin a full commit with the version behind it: `uses: DcBexter/.github/rust/pruefen@<commit> # v1.0.0`. After a change here, tag a new version; Renovate then updates the programs.
