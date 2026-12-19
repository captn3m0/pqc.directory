---
title: AWS load balancers and CloudFront
description: Security policies with hybrid and pure ML-KEM key agreement on ALB, NLB and CloudFront, and whether a policy can require it.
vendor: Amazon Web Services
website: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html
---

[AWS Elastic Load Balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html) terminates TLS for customer applications on Application and Network Load Balancers, and CloudFront is AWS's content delivery network.

On ALB and NLB, security policies with `PQ` in the name have offered hybrid [X25519MLKEM768](/x25519mlkem768/), [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/) since 2025-11-21, but the [customer must update each listener](https://aws.amazon.com/about-aws/whats-new/2025/11/network-load-balancers-post-quantum-key-exchange-tls/). CloudFront has offered X25519MLKEM768 and SecP256r1MLKEM768 by default on all existing viewer policies since 2025-09-05; its connection to the origin is still ["coming soon"](https://aws.amazon.com/about-aws/whats-new/2025/09/amazon-cloudfront-TLS-policy-post-quantum-support/). Every post-quantum policy also lists a classical group, and [none accepts only post-quantum groups](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/secure-connections-supported-viewer-protocols-ciphers.html).

{: .guidance }
> Select a `PQ` policy on the ALB or NLB listener; CLI, CloudFormation and CDK default to `ELBSecurityPolicy-2016-08`, which has no [hybrid group](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/describe-ssl-policies.html).

## What to know

- **Name the policy in infrastructure code.** The [console default is `ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html), but other tools default to a classical one. For example `ELBSecurityPolicy-TLS13-1-3-PQ-2025-09`, or a `FIPS-PQ-2025-09` policy for FIPS.
- **TLS 1.3 only.** A TLS 1.2 client ["uses a classical key exchange group"](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html).
- **CNSA 2.0 on ALB:** `ELBSecurityPolicy-TLS13-1-3-CNSA2-INTEROP1-FIPS-PQ-2026-07` and `ELBSecurityPolicy-TLS13-1-2-CNSA2-INTEROP2-FIPS-PQ-2026-07` use pure `MLKEM1024` with classical `secp384r1` still listed. NLB has no `CNSA2` policy.
- **Check what clients got:** connection logs record the key exchange ([ALB `keyExchange`, NLB access logs](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/)).
