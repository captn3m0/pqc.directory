---
title: AWS Transfer Family and VPN
description: Hybrid ML-KEM key exchange for SFTP on Transfer Family and ML-KEM rounds in Site-to-Site VPN IKEv2 tunnels.
vendor: Amazon Web Services
website: https://docs.aws.amazon.com/transfer/latest/userguide/post-quantum-security-policies.html
---

[AWS Transfer Family](https://docs.aws.amazon.com/transfer/latest/userguide/post-quantum-security-policies.html) runs managed SFTP servers, and AWS Site-to-Site VPN connects a customer's network to AWS over IPsec tunnels.

Transfer Family SFTP offers three hybrid [SSH](/ssh/) key exchanges, `mlkem768x25519-sha256`, `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384`, [through two named security policies](https://docs.aws.amazon.com/transfer/latest/userguide/post-quantum-security-policies.html). AWS documents no post-quantum key type for Transfer Family host keys or user keys.

Site-to-Site VPN supports ML-KEM-512, ML-KEM-768 or ML-KEM-1024 as additional key exchange rounds in [IKEv2](/ikev2/), per RFC 9370, announced 2026-11-19. AWS has published [nothing on post-quantum algorithms for Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-admin/what-is.html).

{: .guidance }
> Set the Transfer Family server's SSH policy to `TransferSecurityPolicy-2025-03` or `TransferSecurityPolicy-FIPS-2025-03`.

## What to know

- **Check the server's policy.** New servers get `TransferSecurityPolicy-2024-01` (console, API, CLI) or `TransferSecurityPolicy-2018-11` (CloudFormation). To test, with OpenSSH 9.9 as AWS's example ([OpenSSH](/openssh/)):

```
sftp -o KexAlgorithms=mlkem768x25519-sha256 user@s-xxxx.server.transfer.us-west-2.amazonaws.com
```

- **VPN:** use IKEv2, add an additional key exchange round for phase 1 and phase 2, and permit method 35, 36 or 37 with `CreateVpnConnection` or `ModifyVpnTunnelOptions`. [Existing tunnels do not change unless configured](https://aws.amazon.com/about-aws/whats-new/2026/11/site-to-site-vpn-post-quantum/).
- **Required rounds:** if a round is marked required, the tunnel fails [when the customer gateway device lacks support](https://aws.amazon.com/about-aws/whats-new/2026/11/site-to-site-vpn-post-quantum/).
