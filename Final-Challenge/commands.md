# Final Challenge: Web Tier Perimeter Hardening

Done on Ubuntu 22.04, `public` zone, interface `enp0s3`.

**Target:** services `ssh`, `http`, `https`; port `8080/tcp`.

## 1. Check the starting state

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --get-active-zones` | Find the active zone | `public` / `interfaces: enp0s3` |
| `sudo firewall-cmd --get-default-zone` | Default zone | `public` |
| `sudo firewall-cmd --permanent --zone=public --list-all` | Saved rules before the change | services: `dhcpv6-client dns https ssh`, ports: `3000/tcp` |

## 2. Apply permanent rules and reload

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --permanent --zone=public --add-service=ssh` | Allow SSH | `Warning: ALREADY_ENABLED: ssh` then `success` |
| `sudo firewall-cmd --permanent --zone=public --add-service=http` | Allow HTTP | `success` |
| `sudo firewall-cmd --permanent --zone=public --add-service=https` | Allow HTTPS | `Warning: ALREADY_ENABLED: https` then `success` |
| `sudo firewall-cmd --permanent --zone=public --add-port=8080/tcp` | Open TCP 8080 | `success` |
| `sudo firewall-cmd --reload` | Apply saved rules | `success` |

`ALREADY_ENABLED` is only a warning: the rule was already there.

## 3. Audit

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --get-active-zones` | Confirm the active zone | `public` / `interfaces: enp0s3` |
| `sudo firewall-cmd --zone=public --list-all` | Runtime state | Block below |
| `sudo firewall-cmd --permanent --zone=public --list-all` | Saved state | Same rules; no `(active)` label or interface shown here |

```
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: enp0s3
  sources:
  services: dhcpv6-client dns http https ssh
  ports: 3000/tcp 8080/tcp
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --permanent --zone=public --query-service=ssh` | SSH in saved rules | `yes` |
| `sudo firewall-cmd --permanent --zone=public --query-service=http` | HTTP in saved rules | `yes` |
| `sudo firewall-cmd --permanent --zone=public --query-service=https` | HTTPS in saved rules | `yes` |
| `sudo firewall-cmd --permanent --zone=public --query-port=8080/tcp` | Port 8080 in saved rules | `yes` |
| `sudo firewall-cmd --zone=public --query-service=ssh` | SSH in runtime rules | `yes` |
| `sudo firewall-cmd --zone=public --query-service=http` | HTTP in runtime rules | `yes` |
| `sudo firewall-cmd --zone=public --query-service=https` | HTTPS in runtime rules | `yes` |
| `sudo firewall-cmd --zone=public --query-port=8080/tcp` | Port 8080 in runtime rules | `yes` |

## 4. Final reload and verification

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --reload` | Reload once more | `success` |
| `sudo firewall-cmd --zone=public --list-all` | Runtime state after reload | Same as the block above |
| `sudo firewall-cmd --permanent --zone=public --list-all` | Saved state | Same services and ports |

## 5. Remove the leftover Task 08 rules

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --permanent --zone=public --remove-service=dns` | Remove DNS from saved rules | `success` |
| `sudo firewall-cmd --permanent --zone=public --remove-port=3000/tcp` | Close TCP 3000 in saved rules | `success` |
| `sudo firewall-cmd --reload` | Apply to runtime | `success` |
| `sudo firewall-cmd --zone=public --list-all` | Verify runtime state | services: `dhcpv6-client http https ssh`, ports: `8080/tcp` |
| `sudo firewall-cmd --permanent --zone=public --list-all` | Verify saved state | Same services and port |

**Result:** `ssh`, `http`, `https` and `8080/tcp` are allowed and persist after reload. `dhcpv6-client`, a default of the zone, was kept.
