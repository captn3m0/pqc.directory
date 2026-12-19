---
title: GitLab
icon: gitlab
description: Code hosting on GitLab.com and self-managed GitLab, and what GitLab has said about post-quantum SSH.
vendor: GitLab
website: https://about.gitlab.com/
---

[GitLab](https://about.gitlab.com/) is a Git hosting and software development platform, available as GitLab.com, as GitLab Dedicated and as self-managed instances.

Since 2026-12-18, [GitLab.com offers](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) hybrid key exchange, a hybrid ML-DSA host key, and hybrid ML-DSA user keys. The ML-DSA keys need OpenSSH 10.6 or later on the client. GitLab 19.7 accepts the new user keys on self-managed and Dedicated instances too, if their SSH server supports them. See [GitLab SSH](/gitlab/ssh/). Nothing is published for HTTPS.

## Deployments

| Deployment | What it is | SSH server |
|---|---|---|
| GitLab.com | Public service | `GitLab-SSHD` |
| GitLab Dedicated | Single-tenant, run by GitLab | Listed as an [impacted offering by the support article](https://support.gitlab.com/hc/en-us/articles/23586531345820-Troubleshooting-Post-Quantum-SSH-Key-Exchange-Warning-When-Connecting-to-GitLab) |
| GitLab Self-Managed | Installed by the customer | OpenSSH or `gitlab-sshd`, [chosen by the administrator](https://docs.gitlab.com/administration/operations/gitlab_sshd/) |

## Pages

| Page | Covers | State |
|---|---|---|
| [GitLab SSH](/gitlab/ssh/) | Key exchange, host keys, user keys, administrator settings, HTTPS | GitLab.com post-quantum for SSH; self-managed depends on the SSH server |
