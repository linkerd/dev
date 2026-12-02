<!-- markdownlint-disable-file MD041 -->
<!-- Appended to PROMPT.md under "## Repository extension (supplied)". -->

## Critical paths in this repo

This repository builds the `ghcr.io/linkerd/dev` images (the devcontainer and
its `-go`, `-rust`, `-rust-musl`, and `-tools` variants) and the composite
actions under `actions/`. Every other Linkerd repository builds, lints, and
tests with them, pinned to a release tag (`vNN`). A change here reaches those
repositories when they move to the next tag, even when this repository's own CI
passes.

- **Base images and toolchains.** The `Dockerfile` builds on
  `docker.io/library/debian` (`DEBIAN_RELEASE`), `docker.io/library/golang`
  (`GO_TAG`), and `docker.io/library/rust` (`RUST_TAG`). The defaults of
  `actions/setup-go` (`version`) and `actions/setup-rust` (`version`) are meant
  to match `GO_TAG` and `RUST_TAG`, and no check enforces it. Flag an update
  that changes one without the other. A Debian release change alters glibc and
  every apt-installed package in the images.
- **musl and FIPS builds.** The `rust-musl` stage cross-compiles for the musl
  targets. `test/musl-link` checks that `aws-lc-sys` and `aws-lc-fips-sys`
  compile and link for both musl targets the way consumers build them. Treat a
  change to the Rust image, the Debian release, or the LLVM/clang packages in
  `apt-llvm` as touching this path.
- **Pinned tools.** `ARG` pins marked `# repo=<owner/name>` are updated by
  `update-versions.go`, not by Dependabot. Pins marked `# ignore` are held on
  purpose. A Dependabot PR that changes either kind of pin is unexpected; say
  so.
- **Composite actions.** `actions/setup-go`, `actions/setup-rust`, and
  `actions/setup-tools` run in other repositories' CI. `actions/setup-go` wraps
  `actions/setup-go` pinned by SHA, and `actions/setup-tools` unpacks
  `ghcr.io/linkerd/dev:<version>-tools` with `umoci`. An update in these files
  changes downstream CI, not just this repository's.
- **Devcontainer.** The `devcontainer` stage installs the
  `docker-outside-of-docker` devcontainer feature at a pinned version, and
  `.devcontainer/devcontainer.json` uses a published `ghcr.io/linkerd/dev` tag.
