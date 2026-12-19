---
title: Wi-Fi link security
description: Which parts of WEP, WPA, WPA2 and WPA3 use public-key cryptography, and what post-quantum work exists for each.
alternate_urls: /wifi, /wpa, /wpa2, /wpa3, /wep
---

Wi-Fi security is the set of schemes that protect wireless networks: WEP, WPA, WPA2 and WPA3, standardised by IEEE 802.11 and certified by the [Wi-Fi Alliance](https://www.wi-fi.org/discover-wi-fi/security).

WEP and WPA/WPA2-Personal use a shared secret with no public-key step. Public-key cryptography appears in WPA3-Personal (SAE, [a Diffie-Hellman-style exchange](https://www.rfc-editor.org/rfc/rfc7664)), Enhanced Open ([OWE](https://www.rfc-editor.org/rfc/rfc8110), Diffie-Hellman) and Enterprise ([TLS inside EAP](https://www.rfc-editor.org/rfc/rfc5216), with certificates). None of these has a post-quantum option in any published IEEE 802.11 standard, Wi-Fi Alliance program or RFC. IEEE P802.11bt is at Draft 1.0 in letter ballot, and the IETF EMU working group has [`draft-ietf-emu-pqc-eap-tls-04`](https://www.ietf.org/archive/id/draft-ietf-emu-pqc-eap-tls-04.txt) for TLS-based EAP methods.

{: .blocked }
> [No post-quantum group](https://www.ieee802.org/11/Reports/tgbt_update.htm) is defined for SAE or OWE in any published specification.

{: .guidance }
> With wpa_supplicant built against an OpenSSL that supports hybrid groups, a network block can set [`openssl_ecdh_curves=X25519MLKEM768:P-384`](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf?id=1a3ad180d47e98fcefd0bf153acc74c57a03da85) for EAP-TLS.

## What to know

- **Enterprise needs TLS 1.3.** The EAP-TLS draft says deployments that need long-term confidentiality "MUST use TLS 1.3" and "MUST negotiate a post-quantum or PQ/T hybrid key agreement group". In wpa_supplicant, [`tls_disable_tlsv1_3=0`](https://w1.fi/cgit/hostap/plain/wpa_supplicant/wpa_supplicant.conf?id=1a3ad180d47e98fcefd0bf153acc74c57a03da85) will "enable TLSv1.3 (experimental - disabled by default)".
- **Certificates are the other half.** A server certificate signed with [ECDSA P-256](/ecdsa-p256/) or [RSA](/rsa/) is not covered by a key-agreement group. wpa_supplicant's example for `openssl_sigalgs` is `mldsa87:ecdsa_secp384r1_sha384`.
- **hostapd's `CONFIG_PQC`** build option for P802.11bt/D1.0 is experimental, commented out in the [defconfig](https://w1.fi/cgit/hostap/plain/hostapd/defconfig?id=1a3ad180d47e98fcefd0bf153acc74c57a03da85) ("do not enable for production use"), and not in the [v2.12 ChangeLog](https://w1.fi/cgit/hostap/plain/hostapd/ChangeLog).
- **Coming next:** P802.11bt Draft 1.0 is in [Letter Ballot 297](https://www.ieee802.org/11/Reports/tgbt_update.htm); the September 2026 report says 650 comments were received and the editor was told to start Draft 1.1. Its PQC profiles, as listed in [hostapd source](https://w1.fi/cgit/hostap/plain/src/common/wpa_common.h?id=1a3ad180d47e98fcefd0bf153acc74c57a03da85), are `ML_KEM_1024`, `ECP_19_ML_KEM_512`, `ECP_20_ML_KEM_768` and `ECP_21_ML_KEM_1024`.
