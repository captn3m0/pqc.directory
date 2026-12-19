---
title: PDF signatures
description: Where post-quantum signatures fit into digitally signed PDF documents and PAdES.
alternate_urls: /pdf, /pades
---

A signed PDF carries a [CMS](/smime/) signature inside the file, certified by an [X.509](/x509/) certificate and usually backed by an RFC 3161 timestamp. [PAdES](https://www.etsi.org/deliver/etsi_ts/119300_119399/119312/02.01.01_60/ts_119312v020101p.pdf) is the ETSI profile of it.

The CMS building blocks for [ML-DSA](/ml-dsa/) ([RFC 9882](https://www.rfc-editor.org/rfc/rfc9882.html)) and [SLH-DSA](/slh-dsa/) ([RFC 9814](https://www.rfc-editor.org/rfc/rfc9814.html)) are RFCs, but PDF itself has no standard way to carry them yet. At PDF Days 2025 vendors [agreed](https://bfo.com/blog/2025/09/30/post_quantum_cryptography_is_coming_to_pdf/) to add both algorithms to the PDF specification, which is not published. Acrobat does not support them, and no trust list has stated a requirement.

## What to know

- **ETSI TS 119 312 V2.1.1** (2026-06) says PAdES signers should support ML-DSA or SLH-DSA and verifiers shall, pure ML-DSA only. Timestamp issuers should support SLH-DSA, XMSS or LMS; ML-DSA is not listed.
- **A signed PDF has to verify for years,** so the signer's algorithm and the timestamp both have to hold up that long.

## Implementations

| Software | State | Detail |
|---|---|---|
| [pyHanko](https://github.com/MatthiasValvekens/pyHanko) | {green}Available | Signing and validating ML-DSA since [0.35.1](https://docs.pyhanko.eu/en/latest/changelog.html) (2026-05-06); SLH-DSA [waits on its crypto library](https://github.com/MatthiasValvekens/pyHanko/issues/421) |
| [iText Core](https://kb.itextpdf.com/itext/post-quantum-cryptography-pqc-support-in-itext) | {orange}Experimental | Proof of concept since [9.5.0](https://github.com/itext/itext-java/releases/tag/9.5.0) (2026-01-08); output is not standards-compliant and other viewers cannot validate it |
| Adobe Acrobat | {red}None | "Currently, Acrobat does not support it", and on 2026-03-30 "We still do not have any information on this" ([forum](https://community.adobe.com/t5/acrobat-discussions/post-quantum-cryptography-pqc-in-pdf-signatures/m-p/15526984)) |
| Docusign | {orange}Planned | [Has started](https://www.docusign.com/en-gb/blog/post-quantum-cryptography-how-docusign-is-securing-digital-agreements-for) ML-DSA support and says it will announce dates in 2026 |
| Entrust Timestamping Authority | {green}Available | ML-DSA-44, -65 and -87 [timestamp signing keys](https://api.managed.entrust.com/pki/1.2/Timestamping-Authority-integration-report.html) |
