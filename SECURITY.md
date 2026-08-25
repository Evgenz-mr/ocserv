# Security notes

This repository automates deployment of a network-access service. Review changes as security-sensitive infrastructure code.

## Operating principles

- do not commit user passwords, private keys or certificate private material
- restrict management access with host firewall rules and SSH controls
- prefer unique per-user credentials and explicit revocation
- keep ocserv, GnuTLS and the host OS patched
- review cipher/TLS defaults against the currently supported client set
- log authentication and service events without logging credentials
- back up configuration separately from secrets
- test changes on disposable infrastructure before applying them to an Internet-facing host

## Reporting

Do not publish real server addresses, credentials or private certificate material in GitHub issues. Use sanitized configuration snippets when troubleshooting.
