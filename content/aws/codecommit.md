---
title: AWS CodeCommit SSH
description: SSH access to Git repositories on AWS CodeCommit.
vendor: Amazon Web Services
website: https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html
---

[AWS CodeCommit](https://docs.aws.amazon.com/codecommit/latest/userguide/welcome.html) hosts private Git repositories for AWS accounts, reachable over SSH or HTTPS.

AWS lists post-quantum key exchange for the CodeCommit control plane only. It hasn't published anything for the Git connection endpoints or for Git over HTTPS, and it has made no [commitment for CodeCommit SSH](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/).

SSH public keys must be "encoded in ssh-rsa format or PEM format", 2048 to 16384 bits, which makes them [RSA](/rsa/) keys. AWS doesn't document any [other key type](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_ssh-keys.html).

## Mitigation

There is nothing to configure on the user's side for the Git connection. RSA is the only key type CodeCommit documents, so the only choice is a larger key, up to 16384 bits. The control plane is covered on [AWS](/aws/).

## Proofs

```proof
aws-codecommit-ssh
```
