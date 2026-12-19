---
title: Amazon Web Services
icon: amazonaws
description: Hybrid ML-KEM key agreement on service endpoints, ML-DSA keys and certificate authorities, and opt-in TLS policies on customer-managed resources.
vendor: Amazon Web Services
website: https://aws.amazon.com/security/post-quantum-cryptography/
---

[Amazon Web Services](https://aws.amazon.com/security/post-quantum-cryptography/) is Amazon's cloud platform.

AWS service API endpoints use hybrid [X25519MLKEM768](/x25519mlkem768/) by default on the server side, for any client that offers it, [so clients must be updated](https://aws.amazon.com/blogs/security/aws-post-quantum-cryptography-migration-plan/). [ML-DSA](/ml-dsa/) is available with customer configuration in KMS, CloudHSM, Private CA and [IAM Roles Anywhere](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/). Customer-managed resources such as load balancers, Transfer Family, API Gateway and databases are opt-in through a TLS or SSH policy. AWS documents no setting that turns off classical key agreement on service API endpoints.

## Pages

| Service | Algorithm | State | Details |
|---|---|---|---|
| Service API endpoints (S3, KMS, ACM, Secrets Manager, IAM, STS, many control planes) | Hybrid ML-KEM groups | default on server, client must offer | [TLS endpoints](/aws/tls-endpoints/) |
| KMS keys | ML-DSA-44/65/87, ML-KEM-512/768/1024 | available | [KMS and ACM](/aws/kms-and-acm/) |
| Private CA | ML-DSA-44/65/87 | available | [KMS and ACM](/aws/kms-and-acm/) |
| ALB, NLB | Hybrid ML-KEM groups | available, policy chosen by customer | [Load balancing](/aws/load-balancing-and-cloudfront/) |
| CloudFront | X25519MLKEM768, SecP256r1MLKEM768 | default | [Load balancing](/aws/load-balancing-and-cloudfront/) |
| Transfer Family (SFTP) | Hybrid ML-KEM SSH methods | available | [Transfer Family and VPN](/aws/transfer-family-and-vpn/) |
| Site-to-Site VPN | ML-KEM-512/768/1024 | available | [Transfer Family and VPN](/aws/transfer-family-and-vpn/) |
| CodeCommit Git over SSH | {plain}none documented | {grey}see page | [CodeCommit SSH](/aws/codecommit/) |
| Classic Load Balancer | {plain}none | {red}AWS lists "No PQC plan" | [docs](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/) |
