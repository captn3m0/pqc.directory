---
title: OpenJDK
icon: openjdk
description: Java platform implementation; JSSE TLS, ML-KEM, ML-DSA and the hybrid TLS 1.3 key exchange.
vendor: OpenJDK
website: https://openjdk.org/
purl: pkg:generic/openjdk
alternate_urls: /java, /jdk, /jsse
---

[OpenJDK](https://openjdk.org/) is the open source implementation of the Java platform. It includes the JSSE TLS stack and the ML-KEM and ML-DSA APIs.

In TLS 1.3 the hybrid group [X25519MLKEM768](/x25519mlkem768/) is the default, most preferred and sent as a client key share, from JDK 27 and the [25.0.5 update](https://openjdk.org/jeps/527). The same change is committed for [21.0.14](https://github.com/openjdk/jdk21u/commit/198fb990321e2ab8be9c4f3715812f805cf44556), which wasn't released as of 2026-12-05. Versions 21.0.13 and earlier don't have it. The [ML-KEM](/ml-kem/) and [ML-DSA](/ml-dsa/) APIs arrived in JDK 24 and were backported to 21.0.13, but ML-DSA in TLS 1.3 is in no release.

{: .guidance }
> To restrict key exchange groups, set `-Djdk.tls.namedGroups="X25519MLKEM768,SecP256r1MLKEM768,SecP384r1MLKEM1024"`.

{: .target }
> JDK 28 general availability is scheduled for 2027-03-09, with ML-DSA in TLS 1.3 and pure [ML-KEM TLS groups](https://bugs.openjdk.org/browse/JDK-8381641).

## What to know

- **Other hybrids are off by default.** [SecP256r1MLKEM768](/secp256r1mlkem768/) and [SecP384r1MLKEM1024](/secp384r1mlkem1024/) can be enabled with `jdk.tls.namedGroups`, or per connection with [`SSLParameters.setNamedGroups`](https://docs.oracle.com/en/java/javase/27/security/java-secure-socket-extension-jsse-reference-guide.html).
- **Restricting groups locks out peers.** A peer supporting none of the listed groups cannot complete a TLS 1.3 key exchange. Unsupported names are not documented to raise an error.
- **Check the negotiated group** with `-Djavax.net.debug=ssl:handshake` and look for `"named group": X25519MLKEM768` in the ServerHello `key_share`.
- **SLH-DSA** has been requested, in an open [issue targeting 29](https://bugs.openjdk.org/browse/JDK-8298389).

## Which version you have

Run `java -version`.

| Version | Hybrid TLS 1.3 by default | ML-KEM and ML-DSA APIs |
|---|---|---|
| 27 | {green}yes | {green}yes |
| [25.0.5](https://www.oracle.com/java/technologies/javase/25-0-5-relnotes.html) and later | {green}yes | {green}yes |
| [21.0.13](https://www.oracle.com/java/technologies/javase/21-0-13-relnotes.html) | {red}no | {green}yes |
| 21.0.14 | {green}yes, not released | {green}yes |

## Proofs

```proof
java-temurin-25
java-temurin-21
```
