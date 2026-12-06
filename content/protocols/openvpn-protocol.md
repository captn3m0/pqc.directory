---
title: OpenVPN protocol
icon: openvpn
description: What the OpenVPN protocol itself allows for post-quantum algorithms, which it inherits from TLS.
---

[OpenVPN](https://community.openvpn.net/PQCryptoOpenVPN) is a VPN protocol whose control channel runs a TLS handshake, so key agreement and authentication are those of [TLS 1.3](/tls-1.3/) in the TLS library.

A hybrid group such as [X25519MLKEM768](/x25519mlkem768/) is possible when the library has it; the protocol defines no groups of its own. The data channel uses symmetric ciphers, and the wiki says "No change is necessary in this area." Versions and defaults are on the [OpenVPN software page](/openvpn/).

{: .guidance }
> To limit the groups used for key exchange, set [`--tls-groups`](https://github.com/OpenVPN/openvpn/blob/v2.7.10/doc/man-sections/tls-options.rst); [the wiki's example](https://community.openvpn.net/PQCryptoOpenVPN) `tls-groups X25519MLKEM768` "will only allow connections that use" that group.

## What to know

- **`--tls-groups` also affects certificates.** [The man page](https://github.com/OpenVPN/openvpn/blob/v2.7.10/doc/man-sections/tls-options.rst) warns that it "not only affects elliptic curve certificates but also the key exchange in TLS 1.3 and using this option improperly will disable TLS 1.3". Each side sets its own list, and a connection that can't use a listed group fails.
- **`tls-crypt` is not post-quantum key agreement.** `tls-crypt` and `tls-crypt-v2` encrypt the control channel with a pre-shared symmetric key, which the man page calls "poor-man's" post-quantum security, "against attackers who will never know the pre-shared key (i.e. no forward secrecy)".
- **Certificates:** the wiki's example is a pure [ML-DSA](/ml-dsa/)-65 certificate, self-signed, used through `--peer-fingerprint` and created with [OpenSSL](/openssl/) 3.5.0 or later.
