---
title: GitHub CLI
description: The gh command-line client for GitHub.
vendor: GitHub
website: https://cli.github.com/
purl: pkg:github/cli/cli
---

The [GitHub CLI](https://cli.github.com/), `gh`, is the command-line tool for working with GitHub pull requests, issues and other features from a terminal.

`gh` is a TLS client, and [Go](/go/) decides what it offers. Go has offered hybrid [X25519MLKEM768](/x25519mlkem768/) key agreement by default since [Go 1.24](https://go.dev/doc/go1.24), and at commit `a2e5290` (2026-12-04) the [source declares `go 1.27.0`](https://github.com/cli/cli/blob/a2e5290fb623f189fd78b631d755e295a454ee42/go.mod). It's used only if the server supports it too, and GitHub hasn't published whether its HTTPS endpoints do; see [HTTPS](/github/https/). Attestation verification uses Sigstore and is classical.

## What to know

- **Git isn't `gh`.** `gh` calls the installed `git`, whose connections use Git's TLS library or your SSH client, not Go. See [SSH](/github/ssh/).
- **No settings:** `gh` has no setting for TLS groups. [`GODEBUG=tlsmlkem=0`](https://go.dev/doc/go1.24) turns the hybrid off.
