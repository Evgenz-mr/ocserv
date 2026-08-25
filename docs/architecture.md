# Deployment architecture

```text
Internet client
     |
     | TLS / VPN tunnel
     v
Firewall / NAT
     |
     v
ocserv daemon
     |
     +-- authentication / user management
     +-- certificate and TLS configuration
     +-- routing / DNS policy
     |
     v
Private or public network destinations
```

## Automation boundaries

`install_vpn.sh` is infrastructure bootstrap automation; `create_user.sh` is an operational lifecycle action. Treat those responsibilities separately in production so routine user operations do not require rerunning host bootstrap.

## Production evolution

A stronger implementation would manage host configuration through Ansible, store secret material in a dedicated secret manager, validate firewall state before rollout, expose service health/connection metrics and support controlled rollback of configuration changes.
