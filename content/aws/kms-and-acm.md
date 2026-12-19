---
title: AWS KMS, ACM and Private CA
description: ML-DSA and ML-KEM keys in KMS, ML-DSA certificate authorities in Private CA, and what ACM and Secrets Manager document.
vendor: Amazon Web Services
website: https://docs.aws.amazon.com/kms/latest/developerguide/mldsa.html
---

[AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/mldsa.html) creates and holds cryptographic keys for AWS customers, ACM issues and manages their TLS certificates, and Private CA runs private certificate authorities.

KMS has created [ML-DSA](/ml-dsa/) signing keys (`ML_DSA_44`, `ML_DSA_65`, `ML_DSA_87`) since 2025-06-13. [ML-KEM](/ml-kem/) keys (`ML_KEM_512`, `ML_KEM_768`, `ML_KEM_1024`) were announced on 2026-10-26. They're pure, not hybrid, and the algorithm is [chosen when the key is created](https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures/). Private CA creates ML-DSA certificate authorities and issues ML-DSA certificates, [announced 2025-11-10](https://docs.aws.amazon.com/privateca/latest/userguide/PcaWelcome.html). AWS documents no [ML-DSA for ACM-issued certificates](https://docs.aws.amazon.com/acm/latest/userguide/acm-concepts.html).

{: .guidance }
> Choose an ML-DSA or ML-KEM key spec in `CreateKey`, or an ML-DSA algorithm for a Private CA; [nothing is on by default](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum).

## What to know

- **Large messages:** KMS ML-DSA signs raw messages up to 4 KB; larger ones need the 64-byte mu computed outside KMS ([`EXTERNAL_MU`](https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures/)).
- **ML-KEM is yours to combine.** KMS does `Encapsulate` and `Decapsulate`; combining with a [classical exchange is up to the caller](https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum). It isn't in Middle East (UAE), Middle East (Bahrain) and China.
- **Key specs are fixed.** A [key's spec cannot be changed after creation](https://docs.aws.amazon.com/kms/latest/developerguide/symm-asymm-choose-key-spec.html), so moving to ML-DSA means a new key.
- **Elsewhere:** IAM Roles Anywhere accepts ML-DSA-signed [CA certificates as trust anchors since 2026-03-09](https://aws.amazon.com/about-aws/whats-new/2026/03/iam-roles-anywhere-post-quantum-digital-certificates/), and [CloudHSM supports ML-DSA key generation and signatures](https://aws.amazon.com/security/post-quantum-cryptography/migrating-to-post-quantum-cryptography/).
