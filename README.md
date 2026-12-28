# Linux Advanced Case Study 02: Firewall Management with Firewalld

**DevOps Engineer Diploma, Senior Academy (Senior Steps)**

## Table of Contents

- [Repository Structure](#repository-structure)
- [Scenario](#scenario)
- [Objectives](#objectives)
- [Lab Environment](#lab-environment)
- [Tools Used](#tools-used)
- [Key Concepts](#key-concepts)
- [What We Did](#what-we-did)
- [Final Challenge Result (Ubuntu, `public` zone)](#final-challenge-result-ubuntu-public-zone)
- [Note on the RHEL Zone](#note-on-the-rhel-zone)

## Repository Structure

```
Linux-Case-Study-02/
├── README.md
├── Ubuntu/
│   ├── commands.md
│   ├── session-logs/        # task-01 … task-06, task-08
│   │   ├── task-01.log
│   │   ├── task-02.log
│   │   ├── task-03.log
│   │   ├── task-04.log
│   │   ├── task-05.log
│   │   ├── task-06.log
│   │   └── task-08.log
│   └── screenshots/
│       ├── task-01.png
│       ├── task-02.png
│       └── ...
├── RHEL/
│   ├── commands.md
│   ├── session-logs/        # task-01 … task-07
│   │   ├── task-01.log
│   │   ├── task-02.log
│   │   ├── task-03.log
│   │   ├── task-04.log
│   │   ├── task-05.log
│   │   ├── task-06.log
│   │   └── task-07.log
│   └── screenshots/
│       ├── task-01.png
│       ├── task-02.png
│       └── ...
└── Final-Challenge/
    ├── commands.md
    ├── session-logs/
    │   └── final-challenge.log
    └── screenshots/
        └── final-challenge.png
```

## Scenario
Secure edge nodes running **RHEL** and **Ubuntu**: set up a perimeter firewall, allow web and custom application ports, remove unwanted service exceptions, and keep the rules after reloads and reboots.

## Objectives
- Manage the `firewalld` service lifecycle on RHEL and Ubuntu
- Inspect and manage network trust zones
- Add and remove service and port rules
- Distinguish runtime rules from permanent rules
- Reload the firewall and audit the result

## Lab Environment

| Item | Ubuntu | RHEL |
|---|---|---|
| Machine | Virtual machine (`rahma-VM`) | Online virtual machine (`rhel`) |
| OS | Ubuntu 22.04 (jammy) | Red Hat Enterprise Linux 10.2 (Coughlan) |
| firewalld | 1.1.1-1ubuntu1 | 2.4.0-1.el10_1 |
| Interface | `enp0s3` | `enp1s0` |
| Default zone | `public` | `trusted` |
| User | `rahma` with `sudo` | `root` |

RHEL details, checked on the machine:

```bash
$ cat /etc/redhat-release
Red Hat Enterprise Linux release 10.2 (Coughlan)

$ uname -r
6.12.0-211.20.1.el10_2.x86_64

$ rpm -q firewalld
firewalld-2.4.0-1.el10_1.noarch
```

## Tools Used
| Tool | Purpose |
|---|---|
| `firewalld` / `firewall-cmd` | Firewall daemon and its command-line client |
| `systemctl` | Check, start and enable the service |
| `apt`, `dpkg` | Package management on Ubuntu |
| `rpm` | Package check on RHEL |
| `ufw` | Checked to be inactive to avoid rule conflicts |
| `ip route` | Find the default network interface |
| `script` | Record terminal sessions into log files |

## Key Concepts
- **Zone:** a set of rules with a trust level, applied to interfaces or source addresses.
- **Service:** a named definition of ports, for example `http` = 80/tcp and `https` = 443/tcp.
- **Runtime rule:** active immediately, lost on reload or reboot.
- **Permanent rule** (`--permanent`): saved to disk, active after `--reload` or a restart.

## What We Did

Full commands and expected outputs: [Ubuntu](Ubuntu/commands.md) · [RHEL](RHEL/commands.md) · [Final Challenge](Final-Challenge/commands.md)

### Ubuntu (`public` zone)

| Task | What we did | Main command | Result |
|---|---|---|---|
| 01 | Checked that firewalld is installed and running | `systemctl status firewalld` | Active and enabled |
| 02 | Listed the zones and found the active one | `firewall-cmd --get-active-zones` | `public` on `enp0s3` |
| 03 | Allowed HTTP temporarily | `--add-service=http` | `http` listed |
| 04 | Opened a custom application port | `--add-port=8080/tcp` | `8080/tcp` listed |
| 05 | Removed the HTTP rule | `--remove-service=http` | Query returns `no` |
| 06 | Added HTTPS permanently and reloaded | `--permanent --add-service=https` | `https` still there after reload |
| 08 | Checked `ufw` is inactive, added and removed `dns`, `ftp`, `3000/tcp`, `9090/udp`, then saved `dns` and `3000/tcp` | `--add-service`, `--remove-port` | Saved rules active after reload |

### RHEL (`trusted` zone)

| Task | What we did | Main command | Result |
|---|---|---|---|
| 01 | Checked the package and the service | `rpm -q firewalld` | Active and enabled |
| 02 | Audited the zones | `firewall-cmd --get-default-zone` | `trusted` on `enp1s0` |
| 03 | Allowed HTTP temporarily | `--add-service=http` | Query returns `yes` |
| 04 | Opened port 8080 | `--add-port=8080/tcp` | `8080/tcp` listed |
| 05 | Removed the HTTP rule | `--remove-service=http` | Query returns `no` |
| 06 | Added HTTPS permanently and reloaded | `--permanent --add-service=https` | `https` still there after reload |
| 07 | Ran the full cycle: `http`, `https`, `8080/tcp`, saved and reloaded | `--reload` | All three persisted |

### Final Challenge (Ubuntu)

1. Checked the active zone and its saved rules.
2. Permanently added `ssh`, `http`, `https` and `8080/tcp`, then reloaded.
3. Removed the non-essential `dns` service and port `3000/tcp` left from Task 08.
4. Audited the runtime and permanent configuration.

## Final Challenge Result (Ubuntu, `public` zone)

**Required:** services `ssh`, `http`, `https` and port `8080/tcp`.

**Final state, after removing the leftover Task 08 rules (`dns`, `3000/tcp`):**

```
services: dhcpv6-client http https ssh
ports: 8080/tcp
```

All required rules are present. `dhcpv6-client` is a default service of the `public` zone and was kept.

## Note on the RHEL Zone
The default zone on the RHEL machine is `trusted`, whose target is `ACCEPT`. It accepts all incoming traffic, so the RHEL tasks show how rules are managed, but removing a service there does **not** block its traffic.
