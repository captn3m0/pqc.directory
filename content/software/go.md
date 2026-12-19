---
title: Go
icon: go
description: The Go standard library's TLS and cryptography packages, and the golang.org/x/crypto SSH package.
vendor: Google
website: https://go.dev/
purl: pkg:golang/stdlib
alternate_urls: /golang
---

[Go](https://go.dev/) is a programming language whose standard library includes TLS and cryptography packages, plus the `golang.org/x/crypto/ssh` package for SSH.

In [TLS 1.3](/tls-1.3/), the hybrid group [X25519MLKEM768](/x25519mlkem768/) is the default from [Go 1.24](https://go.dev/doc/go1.24), and [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/) join it from Go 1.26. [ML-DSA](/ml-dsa/) signatures in TLS 1.3 can be used from [Go 1.27](https://go.dev/doc/go1.27), with an ML-DSA certificate. For SSH, `golang.org/x/crypto/ssh` lists the hybrid [mlkem768x25519-sha256](/mlkem768x25519-sha256/) [first by default](https://github.com/golang/crypto/blob/988db5b9fb6ef97414c924ef49936378bcf0ca9c/ssh/common.go#L61-L107).

{: .guidance }
> To drop classical groups, set `Config.CurvePreferences` to only `tls.X25519MLKEM768`, `tls.SecP256r1MLKEM768` and `tls.SecP384r1MLKEM1024`.

## What to know

- **`go.mod` decides, not only the toolchain.** Defaults are "amended to match the Go version listed in go.mod", so a new toolchain with an older `go.mod` [keeps older defaults](https://go.dev/doc/godebug).
- **Setting `CurvePreferences` replaces the default**, so add the hybrid yourself:

```go
cfg := &tls.Config{
	CurvePreferences: []tls.CurveID{tls.X25519MLKEM768, tls.X25519},
}
```

- **Users can't change a compiled program.** Only the program's author can drop classical groups, unless the program [exposes a setting](https://pkg.go.dev/crypto/tls#Config). No environment variable removes classical groups.
- **Turning the hybrids off:** `GODEBUG=tlsmlkem=0` removes X25519MLKEM768 from the default set and `GODEBUG=tlssecpmlkem=0` the two NIST-curve hybrids. From Go 1.27 these don't touch groups listed in `CurvePreferences`.
- **Pure `MLKEM1024`** is available from Go 1.27 but not default; add it to `CurvePreferences`.

## Proofs

```proof
golang-latest
```
