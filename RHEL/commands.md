# RHEL Commands

Online virtual machine, Red Hat Enterprise Linux 10.2 (Coughlan), kernel `6.12.0-211.20.1.el10_2.x86_64`, `trusted` zone, interface `enp1s0`. Commands were run as `root`; logs were recorded with `script -a task-XX.log` (type `exit` to stop recording).

> The `trusted` zone has target `ACCEPT`: all traffic is accepted whatever services and ports are listed.

## Environment

| Command | What it does | Expected output |
|---|---|---|
| `cat /etc/redhat-release` | Show the RHEL release | `Red Hat Enterprise Linux release 10.2 (Coughlan)` |
| `uname -r` | Show the kernel version | `6.12.0-211.20.1.el10_2.x86_64` |

## Task 01: Inspect the daemon

| Command | What it does | Expected output |
|---|---|---|
| `rpm -q firewalld` | Check that the package is installed | `firewalld-2.4.0-1.el10_1.noarch` |
| `sudo systemctl status firewalld` | Show the service status | `enabled`, `active (running)` |
| `sudo systemctl is-active firewalld` | Is it running now? | `active` |
| `sudo systemctl is-enabled firewalld` | Does it start at boot? | `enabled` |

## Task 02: Audit zones

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --get-zones` | List all zones | `block dmz drop external home internal nm-shared public trusted work` |
| `sudo firewall-cmd --get-default-zone` | Default zone | `trusted` |
| `sudo firewall-cmd --get-active-zones` | Active zone and interface | `trusted (default)` / `interfaces: enp1s0` |
| `sudo firewall-cmd --zone=trusted --list-all` | Runtime configuration | Block below |

```
trusted (default, active)
  target: ACCEPT
  ingress-priority: 0
  egress-priority: 0
  icmp-block-inversion: no
  interfaces: enp1s0
  sources:
  services: 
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
| `sudo firewall-cmd --zone=trusted --add-service=http` | Add the HTTP rule | `success` |
| `sudo firewall-cmd --zone=trusted --query-service=http` | Verify | `yes` |

## Task 04: Open 8080/tcp (runtime)

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=trusted --add-port=8080/tcp` | Add TCP 8080 | `success` |
| `sudo firewall-cmd --zone=trusted --query-port=8080/tcp` | Verify | `yes` |
| `sudo firewall-cmd --zone=trusted --list-ports` | List ports | `8080/tcp` |
| `sudo firewall-cmd --zone=trusted --list-services` | List services | `http` |

## Task 05: Revoke http

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=trusted --remove-service=http` | Remove the HTTP rule | `success` |
| `sudo firewall-cmd --zone=trusted --query-service=http` | Verify | `no` |
| `sudo firewall-cmd --zone=trusted --list-services` | List services in the zone | Empty line |
| `sudo firewall-cmd --list-services` | List services in the default zone | Empty line |

## Task 06: Permanent https

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --permanent --zone=trusted --add-service=https` | Save HTTPS to disk | `success` |
| `sudo firewall-cmd --permanent --zone=trusted --query-service=https` | Check the saved configuration | `yes` |
| `sudo firewall-cmd --reload` | Apply saved rules | `success` |
| `sudo firewall-cmd --zone=trusted --query-service=https` | Check runtime | `yes` |

## Task 07: RHEL administration practice

### Verify the starting state

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --get-active-zones` | Active zone | `trusted (default)` / `interfaces: enp1s0` |
| `sudo firewall-cmd --zone=trusted --list-all` | Starting state | services: empty, ports: empty |

### Add runtime rules

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=trusted --add-service=http` | Add HTTP | `success` |
| `sudo firewall-cmd --zone=trusted --add-service=https` | Add HTTPS | `success` |
| `sudo firewall-cmd --zone=trusted --list-services` | Verify services | `http https` |
| `sudo firewall-cmd --zone=trusted --add-port=8080/tcp` | Add TCP 8080 | `success` |
| `sudo firewall-cmd --zone=trusted --query-port=8080/tcp` | Verify port | `yes` |
| `sudo firewall-cmd --zone=trusted --list-ports` | List ports | `8080/tcp` |

### Make them permanent and verify

| Command | What it does | Expected output |
|---|---|---|
| `sudo firewall-cmd --zone=trusted --add-service=http --permanent` | Save HTTP | `success` |
| `sudo firewall-cmd --zone=trusted --add-service=https --permanent` | Save HTTPS | `success` |
| `sudo firewall-cmd --zone=trusted --add-port=8080/tcp --permanent` | Save TCP 8080 | `success` |
| `sudo firewall-cmd --reload` | Apply saved rules | `success` |
| `sudo firewall-cmd --zone=trusted --list-all` | Runtime state | services: `http https`, ports: `8080/tcp` |
| `sudo firewall-cmd --zone=trusted --list-all --permanent` | Saved state (no `(active)` label, no interface shown here) | services: `http https`, ports: `8080/tcp` |
| `sudo firewall-cmd --zone=trusted --query-port=8080/tcp` | Check port | `yes` |
| `sudo firewall-cmd --zone=trusted --query-service=http` | Check HTTP | `yes` |
| `sudo firewall-cmd --zone=trusted --query-service=https` | Check HTTPS | `yes` |
