---
name: forgejo-actions
description: Writing or fixing Forgejo Actions workflows (.forgejo/workflows/*.yml) for repos on this Forgejo, which has its own runner labels, limits and network rules. Use before adding CI to a repo here.
---

# Forgejo Actions on this Forgejo

Workflows live in `.forgejo/workflows/*.yml`. The syntax is GitHub Actions'.

## Runner

- One runner, amd64 only. It runs at most **2 jobs at once** across all repos; a third waits in the queue.
- `runs-on: docker` is the label to use. `ubuntu-latest` is the same runner. No other label exists: a job that
  asks for `ubuntu-22.04`, `macos-*`, `windows-*`, an arm64 runner or `fedora` waits forever.
- Jobs run in `node:22-bookworm` (Debian 12): node, npm, git, curl, bash and apt are there. Add other tools in
  a step (`apt-get update && apt-get install -y ...`), or with a setup action.
- Memory: every running job shares one **8 GiB** limit. Going over it can kill any process under that limit,
  including the docker daemon the jobs run in, which fails every running job at once, other repos' included.
  Keep builds modest: for Rust, limit parallel jobs (`CARGO_BUILD_JOBS: "4"` is a sensible start) and skip
  `--release` unless the release build is the point.

## What a job can't do

- **Steps can't run docker or podman.** There is no docker socket in jobs, so `docker build`, `docker run`
  and `docker push` in a `run:` step fail, and images can't be built or pushed from Actions here today.
  `services:`, a job's `container:` and docker-based actions are started by the runner itself, not from inside
  the job, so they may work, but none has been tried here: prefer plain steps, and say so if you rely on one.
- **Network:** only HTTPS/HTTP (ports 443 and 80) to the internet: github.com, code.forgejo.org, crates.io,
  npm, PyPI and so on. No SSH (port 22), no `git://`, and no LAN addresses besides this Forgejo itself.
  Clone dependencies over `https://`.

## Actions

- Give the full URL of each action, so where it comes from is never in doubt. Prefer Forgejo's own copies of
  the common ones, made for its runner: `uses: https://code.forgejo.org/actions/checkout@v4`,
  `https://code.forgejo.org/actions/cache@v4`, `https://code.forgejo.org/actions/setup-node@v4`. Others from
  GitHub by URL: `uses: https://github.com/dtolnay/rust-toolchain@stable`.
- JavaScript actions (checkout, cache, setup-node, setup-python...) work: the image has node.
- `actions/cache` may work: the runner has a cache server, but no job has been seen using it. It is also wiped
  whenever the runner restarts. Either way a cache miss must still build.

## A Rust workflow, as an example

```yaml
name: ci
on:
  push:
    branches: [main]
  pull_request:
jobs:
  test:
    runs-on: docker
    env:
      CARGO_TERM_COLOR: always
      CARGO_BUILD_JOBS: "4"
    steps:
      - uses: https://code.forgejo.org/actions/checkout@v4
      - uses: https://github.com/dtolnay/rust-toolchain@stable
        with:
          components: clippy, rustfmt
      - uses: https://code.forgejo.org/actions/cache@v4
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
            target
          key: cargo-${{ hashFiles('**/Cargo.lock') }}
      - run: cargo fmt --check
      - run: cargo clippy --all-targets -- -D warnings
      - run: cargo test
```

## Secrets

The runner itself has none to give, and which repo or org secrets exist hasn't been checked, so none can be
counted on. A workflow that needs a token uses a repo or org secret (`${{ secrets.NAME }}`), which someone has to
add in the Forgejo UI. Say so in your report rather than assuming one exists.
