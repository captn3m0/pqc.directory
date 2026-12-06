---
title: Google Cloud
icon: googlecloud
description: Hybrid TLS key agreement on load balancers, post-quantum keys in Cloud KMS, and the services Google documents as post-quantum.
vendor: Google
website: https://cloud.google.com/security/resources/post-quantum-cryptography
---

[Google Cloud](https://cloud.google.com/security/resources/post-quantum-cryptography) is Google's cloud platform, including load balancers that terminate TLS and Cloud KMS for key management.

Since October 2026, Application Load Balancers and external proxy Network Load Balancers use hybrid [X25519MLKEM768](/x25519mlkem768/) by default, for clients that offer it. That covers only the hop between the client and the load balancer, and certificates stay classical. Cloud KMS offers [ML-DSA](/ml-dsa/) and [SLH-DSA](/slh-dsa/) signing keys, and ML-KEM-768, [ML-KEM-1024 and X-Wing key encapsulation keys](https://docs.cloud.google.com/kms/docs/algorithms). Google also lists [google.com and `*.googleapis.com` as offering hybrid ML-KEM](https://cloud.google.com/blog/products/identity-security/pqc-in-plaintext-google-clouds-post-quantum-cryptography-roadmap).

{: .target }
> 2029: Google Cloud's roadmap targets "full PQC readiness by 2029".

## What to know

- **Deferring it:** set the SSL policy field `post-quantum-key-exchange` to `DEFERRED` to delay it until October 2027. After that ["deferral options will no longer be effective"](https://docs.cloud.google.com/load-balancing/docs/release-notes).
- **No hybrid-only setting.** Nothing refuses classical key agreement on load balancers. "Post-quantum key exchange is supported only for frontend TLS connections"; load balancer to backend [is not covered](https://docs.cloud.google.com/load-balancing/docs/post-quantum-tls).
- **Cloud KMS names:** `PQ_SIGN_ML_DSA_44`, `PQ_SIGN_ML_DSA_65`, `PQ_SIGN_ML_DSA_87`, `PQ_SIGN_SLH_DSA_SHA2_128S`, `ML_KEM_768`, `ML_KEM_1024` and the hybrid `KEM_XWING`. Google: ["for most general purpose applications, we strongly recommend using a hybrid approach."](https://cloud.google.com/blog/products/identity-security/announcing-quantum-safe-key-encapsulation-mechanisms-in-cloud-kms)
- **Coming next:** Cloud VPN, Cloud Interconnect, the gcloud CLI and client libraries are planned for 2026/2027; ML-DSA in Private CA in 2027; "Google Trust Service: Merkle Tree Certificates" in 2028.
