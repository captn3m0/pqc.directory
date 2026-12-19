---
title: Postfix
description: Mail transfer agent whose SMTP client and server take their TLS from OpenSSL.
vendor: Wietse Venema
website: https://www.postfix.org/
purl: pkg:generic/postfix
---

[Postfix](https://www.postfix.org/) is a mail transfer agent. Its SMTP client and server take their TLS from OpenSSL.

Built against [OpenSSL](/openssl/) 3.5 or later, Postfix's default group list is "a minor adjustment of the OpenSSL compiled-in default setting", so it includes the hybrid group [X25519MLKEM768](/x25519mlkem768/). With an earlier OpenSSL it's classical. The client "delays generation of the hybrid post-quantum X25519MLKEM768 key-share until it is explicitly requested by the server", to avoid trouble with servers that can't handle a large Client Hello.

{: .guidance }
> To control groups, set `tls_config_file` and `tls_config_name` and leave `tls_eecdh_auto_curves` and `tls_ffdhe_auto_groups` empty, with a `Groups` line in the OpenSSL configuration.

## What to know

- **Controlling groups needs a recent release.** It works from Postfix [3.10](https://www.postfix.org/announcements/postfix-3.10.0.html) (2025-02-16) and 3.9.2, 3.8.8, 3.7.13 and 3.6.17. In [`main.cf`](https://www.postfix.org/postconf.5.html):

```
tls_config_file = ${config_directory}/openssl.cnf
tls_config_name = postfix
tls_eecdh_auto_curves =
tls_ffdhe_auto_groups =
```

  In `openssl.cnf` (OpenSSL 3.5 syntax, as printed in the documentation):

```
postfix = postfix_settings
[postfix_settings]
ssl_conf = postfix_ssl_settings
[postfix_ssl_settings]
system_default = baseline_postfix_settings
[baseline_postfix_settings]
Groups = ?X25519MLKEM768 / ?*X25519:?secp256r1 / ?X448:?secp384r1:?secp521r1 / ?ffdhe2048:?ffdhe3072
```

- **Don't go hybrid-only for opportunistic TLS.** Postfix documents no hybrid-only setting and says: "Overly strict system-wide TLS settings will conflict with Postfix's opportunistic TLS, where being less restrictive is better than downgrading to cleartext SMTP."
- **Certificates:** the [TLS documentation](https://www.postfix.org/TLS_README.html) describes a test of SNI-selected [ML-DSA](/ml-dsa/) keys with OpenSSL 3.5 or later, which "will become relevant once certification authorities start to issue post-quantum certificates".
