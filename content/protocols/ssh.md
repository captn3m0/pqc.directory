---
title: SSH
description: Where post-quantum algorithms fit into SSH key exchange, host keys and user keys.
---

SSH ([RFC 4253](https://www.rfc-editor.org/rfc/rfc4253.html)) is the protocol for remote logins and file transfer over an encrypted connection.

Key exchange has two hybrid methods, both published as Informational RFCs: [sntrup761x25519-sha512](/sntrup761x25519-sha512/) ([RFC 9941](https://www.rfc-editor.org/rfc/rfc9941.html)) and [mlkem768x25519-sha256](/mlkem768x25519-sha256/) ([RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html)). For signatures, the composite [ssh-mldsa44-ed25519](/ssh-mldsa44-ed25519/) has a [registered name](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-19) but is still an [Internet-Draft](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/00/). Either side can restrict what it accepts by configuration, but the protocol has no built-in way to demand post-quantum algorithms from a peer.

{: .blocked }
> No post-quantum SSH signature algorithm is specified in an RFC.

## What to know

- **The client's order decides.** The server must "Choose the first algorithm" from the client's list that it also supports ([RFC 4253](https://www.rfc-editor.org/rfc/rfc4253.html)). A client that lists only hybrid methods can't be given a classical one; a server that lists only hybrid methods refuses clients that have none. The same goes for host key and user key types; see [OpenSSH](/openssh/) for the settings.
- **No warning in the protocol:** it doesn't tell a user that a classical method was chosen. Any warning is an implementation feature.
- **SSH certificates** are a separate format, and their CA signature algorithm is one more thing to check.

## Key exchange methods

| Method | Kind | Status in the [IANA registry](https://www.iana.org/assignments/ssh-parameters/ssh-parameters.xhtml#ssh-parameters-16) |
|---|---|---|
| [sntrup761x25519-sha512](/sntrup761x25519-sha512/) | hybrid | {green}RFC 9941 (April 2026); SHOULD |
| [mlkem768x25519-sha256](/mlkem768x25519-sha256/) | hybrid | {green}RFC 10042 (August 2026); SHOULD |
| `mlkem768nistp256-sha256` | hybrid | {green}RFC 10042; SHOULD |
| `mlkem1024nistp384-sha384` | hybrid | {green}RFC 10042; SHOULD |
| `mlkem512-sha256`, `mlkem768-sha256`, `mlkem1024-sha384` | pure | individual draft `draft-harrison-mlkem-ssh-01`; MAY |

## Implementations

- Software: [OpenSSH](/openssh/), [libssh](/libssh/), [libssh2](/libssh2/), [Go x/crypto/ssh](/go/), [Gitea and Forgejo](/gitea/).
- Code forges: [GitHub](/github/ssh/), [GitLab](/gitlab/ssh/), [Bitbucket](/atlassian/bitbucket/), [Codeberg](/codeberg/), [SourceHut](/sourcehut/), [Azure DevOps](/microsoft/azure-devops/), [AWS CodeCommit](/aws/codecommit/), [Launchpad](/canonical/).
- What each server offers today is on the [proofs page](/proofs/#ssh-servers).
