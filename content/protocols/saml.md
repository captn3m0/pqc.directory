---
title: SAML
description: Where post-quantum algorithms fit into SAML 2.0 single sign-on, and why nothing is standardised yet.
alternate_urls: /saml2, /saml-2.0
---

SAML 2.0 lets an identity provider sign in a user to other services by sending a signed XML assertion. The signature, and optional encryption of the assertion, use [XML Signature and XML Encryption](/xml-dsig/), with [RSA](/rsa/) or [ECDSA](/ecdsa-p256/) keys published in the provider's metadata.

No post-quantum algorithm is defined for SAML. The OASIS SAML technical committee was [closed on 2023-07-08](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=security) and has published nothing on the subject. The algorithm identifiers come from XML Signature, where [ML-DSA](/ml-dsa/) and [ML-KEM](/ml-kem/) identifiers exist only in an Internet-Draft; Apache Santuario has pull requests for them, not released.

## Mitigation

Ask your identity provider and service providers which XML libraries they use, and keep signing certificates in metadata easy to rotate.
