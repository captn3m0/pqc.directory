---
title: Kubernetes
icon: kubernetes
description: Container orchestrator whose control plane and kubelet take their TLS from the Go standard library.
vendor: Kubernetes project (CNCF)
website: https://kubernetes.io/
purl: pkg:github/kubernetes/kubernetes
alternate_urls: /k8s, /kube
---

[Kubernetes](https://kubernetes.io/) is a container orchestrator. Its control plane and kubelet are written in [Go](/go/) and take their TLS from the Go standard library.

Hybrid [X25519MLKEM768](/x25519mlkem768/) has been the default in [TLS 1.3](/tls-1.3/) since Kubernetes 1.33, because it is built with Go 1.24 ([Kubernetes blog](https://kubernetes.io/blog/2025/07/18/pqc-in-k8s/)). Clients such as `kubectl`, controllers and workloads must offer it too. Certificates, service account tokens and `kubeadm` keys are classical, and `kubeadm` has no post-quantum signature [option](https://kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/).

{: .guidance }
> From 1.36, `kube-apiserver --tls-curve-preferences=4588` (X25519MLKEM768, 0x11EC in the IANA registry) limits key exchange to that group; not tested here.

## What to know

- **Older clients downgrade.** A client built with an older Go negotiates a classical group; the blog warns of "Go version mismatches leading to downgrades and issues with Client Hello packet sizes".
- **Restricting groups** works from 1.36 with `--tls-curve-preferences` on components that use the shared serving options, such as `kube-scheduler` and `kube-controller-manager`, and `tlsCurvePreferences` in the kubelet configuration file ([PR 137115](https://github.com/kubernetes/kubernetes/pull/137115)). Values are numeric Go `CurveID`s, and "The supported values depend on the Go version used."
- **Latest patches** 1.35.11, 1.36.7 and 1.37.3 are built with Go 1.26.11 ([changelog](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.36.md)); see [Go](/go/) for what that enables.
