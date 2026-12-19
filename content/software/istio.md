---
title: Istio
icon: istio
description: Service mesh whose data plane is Envoy sidecars or the Rust ztunnel, with its own certificate authority in istiod.
vendor: Istio project
website: https://istio.io/
purl: pkg:github/istio/istio
---

[Istio](https://istio.io/) is a service mesh. Sidecars and gateways use [Envoy](/envoy/), ambient mode uses ztunnel (Rust, built on [rustls](/rustls/)), and its certificate authority, istiod (Go), issues the workload certificates.

Setting `COMPLIANCE_POLICY=pqc` restricts Envoy, istiod and ztunnel to [X25519MLKEM768](/x25519mlkem768/) with TLS 1.3. It's been available since 1.27.0, and [the source calls it "experimental"](https://github.com/istio/istio/blob/1.27.0/releasenotes/notes/pqc.yaml). Without it, sidecar mTLS inherits Envoy's defaults: Istio 1.32.0 ships a proxy built from Envoy 1.40.3-dev, and Envoy offers X25519MLKEM768 by default from 1.40.0, but Istio doesn't document this. Workload certificates are classical.

{: .guidance }
> To enforce the hybrid group on every path, set `COMPLIANCE_POLICY=pqc` on istiod, the proxies and (ambient) ztunnel; for gateways and non-mesh TLS use `ecdhCurves`.

## What to know

- **Ambient mode needs it twice.** "To enable this compliance policy in ambient mode, it must be set in pilot and ztunnel containers." ztunnel honours it only when built with `tls-aws-lc` (the default) or `tls-openssl`.
- **Mesh mTLS has no curve setting.** `meshMTLS` doesn't support `ecdhCurves`, so `COMPLIANCE_POLICY` is the only way to restrict sidecar-to-sidecar traffic.
- **Gateways** can set it per server, and `COMPLIANCE_POLICY` [overrides this](https://github.com/istio/istio/blob/2e4e488045e95e409bc86d6117a3060b78aa1c7e/pilot/pkg/networking/core/listener.go#L195-L233):

```yaml
tls:
  mode: SIMPLE
  ecdhCurves:
    - X25519MLKEM768
```

- **Not a guarantee:** "Setting compliance policy in the control plane is a necessary but not a sufficient requirement to achieve compliance."
