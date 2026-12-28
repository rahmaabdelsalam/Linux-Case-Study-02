# Ubuntu Commands

Ubuntu 22.04, `public` zone, interface `enp0s3`. Each session was recorded with `script -a session-logs/task-XX.log` (type `exit` to stop recording).

## Task 01: Inspect the daemon

| Command | What it does | Expected output |
|---|---|---|
| `dpkg -l firewalld` | Check that the package is installed | Line starting with `ii  firewalld  1.1.1-1ubuntu1` |
| `sudo systemctl status firewalld` | Show the service status | `Loaded: ... enabled`, `Active: active (running)` |
| `systemctl is-active firewalld` | Is it running now? | `active` |
| `systemctl is-enabled firewalld` | Does it start at boot? | `enabled` |

If the service is inactive: `sudo systemctl enable --now firewalld`.

## Task 02: Audit zones

| Command | What it does | Expected output |
|---|---|---|
| `firewall-cmd --get-zones` | List all zones | `block dmz drop external home internal nm-shared public trusted work` |
| `ip route show default` | Find the default interface | `default via 10.0.2.2 dev enp0s3 ...` |
| `firewall-cmd --get-default-zone` | Show the default zone | `public` |
| `firewall-cmd --get-active-zones` | Show active zones and interfaces | `public` / `interfaces: enp0s3` |
| `sudo firewall-cmd --zone=public --list-all` | Show the runtime configuration | Block below |

```
public (active)
  target: default
  icmp-block-inversion: no
  interfaces: enp0s3
  sources:
  services: dhcpv6-client ssh
  ports: 
  protocols:
  forward: yes
  masquerade: no
  forward-ports:
  source-ports:
  icmp-blocks:
  rich rules:
```

## Task 03: Add http (runtime)

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=public --list-services` | Services before the change | `dhcpv6-client ssh` |
| `sudo firewall-cmd --zone=public --add-service=http` | Allow HTTP | `success` |
| `sudo firewall-cmd --zone=public --list-services` | Verify the list | `dhcpv6-client http ssh` |
| `sudo firewall-cmd --zone=public --query-service=http` | Ask if HTTP is allowed | `yes` |

> Mistake to avoid: the option is `--add-service`, not `--add-services` (gives `unrecognized arguments`).

## Task 04: Open 8080/tcp (runtime)

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --list-ports` | Ports before the change | Empty line |
| `sudo firewall-cmd --add-port=8080/tcp` | Allow TCP 8080 | `success` |
| `sudo firewall-cmd --zone=public --query-port=8080/tcp` | Ask if the port is open | `yes` |
| `sudo firewall-cmd --zone=public --list-ports` | Verify the list | `8080/tcp` |

Without `--zone`, the command applies to the default zone (`public`).

## Task 05: Revoke http

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --remove-service=http` | Remove the HTTP rule | `success` |
| `sudo firewall-cmd --zone=public --query-service=http` | Ask if HTTP is allowed | `no` |
| `sudo firewall-cmd --zone=public --list-services` | Verify the list | `dhcpv6-client ssh` |

## Task 06: Permanent https

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=public --permanent --query-service=https` | Check the saved configuration first | `no` |
| `sudo firewall-cmd --zone=public --permanent --add-service=https` | Save HTTPS to disk | `success` |
| `sudo firewall-cmd --zone=public --permanent --query-service=https` | Verify it is saved | `yes` |
| `sudo firewall-cmd --reload` | Load the permanent rules into runtime | `success` |
| `sudo firewall-cmd --zone=public --query-service=https` | Verify it is active | `yes` |
| `sudo firewall-cmd --zone=public --list-services` | List active services | `dhcpv6-client https ssh` |

The reload also dropped the runtime-only port `8080/tcp` from Task 04.

> Mistakes to avoid: keep a space before `--permanent` (otherwise `INVALID_ZONE: public--permanent`). There is no `--list-services-all`; use `--list-services` or `--list-all`.

## Task 08: Ubuntu administration practice

### Install and start

| Command | What it does | Expected output |
|---|---|---|
| `sudo apt update` | Refresh package lists | `Reading package lists... Done` |
| `sudo apt install firewalld` | Install firewalld | `firewalld is already the newest version` |
| `sudo ufw status` | Check the other firewall | `Status: inactive` |
| `sudo systemctl enable --now firewalld` | Start now and at boot | No output |
| `systemctl status firewalld` | Check the service | `active (running)` |
| `sudo firewall-cmd --state` | Check the daemon | `running` |

If `ufw` is active, disable it with `sudo ufw disable`.

### Validate zones

| Command | What it does | Expected output |
|---|---|---|
| `firewall-cmd --get-zones` | List zones | Same list as Task 02 |
| `firewall-cmd --get-default-zone` | Default zone | `public` |
| `firewall-cmd --get-active-zones` | Active zone | `public` / `interfaces: enp0s3` |
| `sudo firewall-cmd --zone=public --list-all` | Starting state | services: `dhcpv6-client https ssh`, ports: empty |

### Add runtime rules

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=public --add-service=dns` | Allow DNS | `success` |
| `sudo firewall-cmd --zone=public --add-service=ftp` | Allow FTP | `success` |
| `sudo firewall-cmd --zone=public --add-port=3000/tcp` | Open TCP 3000 | `success` |
| `sudo firewall-cmd --zone=public --add-port=9090/udp` | Open UDP 9090 | `success` |
| `sudo firewall-cmd --zone=public --list-all` | Verify | services: `dhcpv6-client dns ftp https ssh`, ports: `3000/tcp 9090/udp` |

### Revoke them

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=public --remove-service=dns` | Remove DNS | `success` |
| `sudo firewall-cmd --zone=public --remove-service=ftp` | Remove FTP | `success` |
| `sudo firewall-cmd --zone=public --remove-port=9090/udp` | Close UDP 9090 | `success` |
| `sudo firewall-cmd --zone=public --remove-port=3000/tcp` | Close TCP 3000 | `success` |

### Make rules permanent

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --permanent --zone=public --add-service=dns` | Save DNS | `success` |
| `sudo firewall-cmd --permanent --zone=public --add-port=3000/tcp` | Save TCP 3000 | `success` |
| `sudo firewall-cmd --reload` | Apply saved rules | `success` |
| `sudo firewall-cmd --zone=public --list-all` | Verify | services: `dhcpv6-client dns https ssh`, ports: `3000/tcp` |
