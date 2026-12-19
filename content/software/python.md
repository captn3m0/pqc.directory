---
title: Python
icon: python
description: The CPython ssl module, which wraps OpenSSL.
vendor: Python Software Foundation
website: https://www.python.org/
purl: pkg:generic/python
---

[Python](https://www.python.org/) is a programming language. Its reference implementation, CPython, wraps OpenSSL in the `ssl` module.

Python linked against [OpenSSL](/openssl/) 3.5 or later uses OpenSSL's default group list, which starts with the hybrid group [X25519MLKEM768](/x25519mlkem768/). With an earlier OpenSSL it's classical. From Python 3.15, `SSLContext.set_groups()` lets a program choose its groups, so its author can drop classical ones. Before 3.15 the `ssl` module has no such [method for clients](https://docs.python.org/3/library/ssl.html).

{: .guidance }
> On Python 3.15 or later, call `ctx.set_groups("X25519MLKEM768")` to allow only the hybrid group.

## What to know

- **Check your OpenSSL** with `python3 -c 'import ssl; print(ssl.OPENSSL_VERSION)'`.
- **See the negotiated group** on 3.15 or later with [`SSLSocket.group()`](https://docs.python.org/3/library/ssl.html):

```python
import socket, ssl
ctx = ssl.create_default_context()
with ctx.wrap_socket(socket.create_connection(("example.com", 443)), server_hostname="example.com") as s:
    print(s.group())
```

- **Hybrid only locks out servers** without the group: they fail the handshake.
- **No signing API.** The standard library has no public-key signing API of its own.

## Proofs

```proof
python-3-slim
```
