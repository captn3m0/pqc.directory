---
title: AWS service API endpoints
description: Hybrid ML-KEM key agreement on AWS service endpoints, which SDKs and the CLI offer it, and FIPS endpoints.
vendor: Amazon Web Services
website: https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/
---

AWS service API endpoints are the HTTPS addresses that SDKs, the CLI and other clients call to use [AWS services](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/) such as S3, KMS and IAM.

Hybrid ML-KEM groups are the default on the server side. The S3 documentation lists [X25519MLKEM768](/x25519mlkem768/) and [SecP256r1MLKEM768](/secp256r1mlkem768/), and only [TLS 1.3](/tls-1.3/) [clients get them](https://docs.aws.amazon.com/kms/latest/developerguide/pqtls.html). AWS says ["Customers are responsible for updating clients that invoke AWS APIs to a version and configuration that supports ML-KEM"](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/). No setting makes an endpoint refuse classical key agreement.

{: .guidance }
> Nothing to set on the endpoint; update the client as listed under [SDKs and CLI and use TLS 1.3](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html).

## What to know

- **Find classical callers in CloudTrail.** `tlsDetails.keyExchange` shows `X25519MLKEM768` or `SecP256r1MLKEM768` for hybrid and `x25519`, `secp256r1` or [`secp384r1` for classical](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingEncryptionInTransit.PQ-TLS.html).
- **Amazon Linux 2023.12+:** run [`sudo update-crypto-policies --set DEFAULT:PQ`](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html).
- **Middleboxes:** KMS warns larger handshakes may be blocked by "legacy intermediate hosts, proxies, or firewalls with deep packet inspection".

## SDKs and CLI

From [AWS's SDK reference](https://docs.aws.amazon.com/sdkref/latest/guide/pqtls-details.html):

| Client | Behaviour |
|---|---|
| AWS SDK for Go | Default with [Go](/go/) 1.24 or later |
| AWS SDK for Node.js | Default on [Node.js](/nodejs/) 22.20 and 24.9.0 or later, which bundle OpenSSL 3.5 |
| AWS SDK for Java | CRT HTTP client default from 2.35.11; default clients on [OpenJDK](/openjdk/) 27 or later |
| AWS SDK for Rust | Default for service crates released after 2025-08-29 |
| AWS SDK for Kotlin | Default on Linux from 1.5.78 |
| AWS SDK for C++ | {green}Opt-in: CRT HTTP client from 1.11.673; default client uses system libcurl |
| AWS CLI v2 | Default on Linux from 2.34.54, which bundles OpenSSL 3.5.6; macOS needs Homebrew OpenSSL 3.5 or later |
| Boto3 | Needs OpenSSL 3.5 or later; python.org installers bundle it from [Python](/python/) 3.14.6; on Linux the system crypto policy must include post-quantum groups |
| PHP, Ruby | Rely on system OpenSSL 3.5 or later ([OpenSSL](/openssl/)) |
| .NET | Linux relies on system OpenSSL; AWS states Windows and macOS need .NET 10 and Windows 11 |
| SDK for Swift, SDK for SAP, Tools for Windows PowerShell | {red}"There are currently no plans to support" |

## Proofs

```proof
aws-https
s3-https
```
