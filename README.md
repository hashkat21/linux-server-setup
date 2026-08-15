# Linux Server Setup — Nginx, SSH Key Auth, UFW Firewall

A hardened Linux web server built from scratch on AWS EC2 (Ubuntu 22.04), documenting every configuration decision and the reasoning behind it — not just the commands run.

## Project Goal

Stand up a publicly reachable web server on a cloud VM following baseline production security practices: no root SSH login, key-based authentication only, least-privilege user access, and a host-level firewall layered on top of the cloud provider's network firewall.

## Architecture

```
Internet
   │
   ▼
AWS Security Group (network-level firewall)
  - Port 22 (SSH) — restricted to my IP
  - Port 80 (HTTP) — open to all
   │
   ▼
EC2 Instance (Ubuntu 22.04, t2.micro)
   │
   ▼
UFW (host-level firewall)
  - Port 22/tcp — allow
  - Port 80/tcp — allow
  - Default: deny all other incoming
   │
   ▼
Nginx (reverse-proxy-capable web server)
  - Serving a static custom page
```

Two independent firewall layers protect this box: AWS's Security Group controls what reaches the VM's network interface at all, and UFW controls what the OS itself will accept. If one layer were ever misconfigured, the other still provides a baseline of protection — this is the "defense in depth" principle applied at infrastructure scale.

## What Was Built

### 1. EC2 Instance
- Ubuntu 22.04 LTS, t2.micro (AWS Free Tier eligible)
- Launched with a dedicated key pair (RSA, `.pem`) for SSH access
- Security Group configured with SSH restricted to a single trusted IP, HTTP open publicly

### 2. Non-Root User with Key-Based Access
Rather than operating as the default `ubuntu` user indefinitely, a dedicated sudo user (`devuser`) was created:

```bash
sudo adduser devuser
sudo usermod -aG sudo devuser
```

The same SSH public key used for the `ubuntu` user was copied into `devuser`'s `~/.ssh/authorized_keys`, with directory/file permissions locked down to owner-only (`700` on `.ssh`, `600` on `authorized_keys`) — SSH will silently refuse to use a key file with looser permissions, so this step is not optional.

**Why a separate user instead of just using `ubuntu`?** Least privilege and auditability — in a real multi-admin environment, shared root/default-user access makes it impossible to tell who did what. A dedicated named user with sudo access (rather than direct root login) is the baseline expected in any production environment.

### 3. Nginx Web Server

```bash
sudo apt update && sudo apt install nginx -y
sudo systemctl enable nginx
```

- Installed via `apt`, verified running via `systemctl status nginx`
- Enabled to start automatically on boot (`systemctl enable`) — without this, a server reboot would silently take the site offline until manually restarted
- Default page customized to confirm this is a purpose-configured server, not a default install

### 4. UFW Firewall (Host-Level)

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw enable
```

**Critical ordering note:** SSH access was explicitly allowed *before* enabling UFW. Enabling a default-deny firewall without first allowing the port you're currently connected on will immediately terminate your own SSH session with no way back in short of using the cloud provider's out-of-band console access. This is a well-known operational mistake, and the sequence above exists specifically to avoid it.

Final verified state:
```
Status: active
Default: deny (incoming), allow (outgoing), disabled (routed)
22/tcp    ALLOW IN    Anywhere
80/tcp    ALLOW IN    Anywhere
```

## Troubleshooting Encountered

**Problem:** Initial SSH connection attempt failed with `Connection timed out`.

**Diagnosis:** A "timed out" error (as opposed to "connection refused") indicates the connection attempt never reached the SSH daemon at all — pointing to a network-level block rather than an SSH configuration issue. Checked, in order: instance running state, Security Group inbound rules, and local public IP (`curl -4 ifconfig.me`).

**Root cause:** The Security Group's SSH rule was scoped to a single source IP (`/32`) that no longer matched the current public IP — a dynamic IP reassignment from the ISP had occurred between instance launch and the connection attempt.

**Fix:** Updated the Security Group's SSH inbound rule to the current public IP. Connection succeeded immediately after.

**Takeaway:** This is a legitimate, recurring operational scenario, not just a one-off setup hiccup — any time SSH access unexpectedly fails with a timeout and nothing else has changed, checking for a public IP mismatch against the Security Group should be one of the first diagnostic steps.

## Screenshots

*(Add screenshots here: browser showing the custom Nginx page, terminal output of `ufw status verbose`, terminal output of `systemctl status nginx`)*

## Key Security Decisions Summary

| Decision | Reasoning |
|---|---|
| SSH key-only auth, no root login | Prevents brute-force password attacks; root login disabled by default on Ubuntu cloud images |
| SSH restricted to specific IP (Security Group) | Minimizes exposed attack surface for the SSH port specifically |
| Dedicated sudo user instead of default/root | Least privilege, auditability |
| UFW as a second firewall layer | Defense in depth — host-level protection independent of cloud config |
| Nginx enabled on boot | Ensures service availability survives instance reboot without manual intervention |

## Tools Used
AWS EC2, Ubuntu 22.04 LTS, Nginx, UFW, OpenSSH

## Author
Hashkat
