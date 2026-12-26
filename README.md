# Linux Server Infrastructure

## Overview

This project is a small Linux server infrastructure built on a private network using Ubuntu Server. It consists of two virtual machines: `dns01`, an authoritative DNS server for the private `home.arpa` zone, and `ws01`, a web server that hosts a containerized Node.js application behind an Nginx reverse proxy.

Together, these servers provide name resolution and HTTP access to the application through `www.home.arpa`, allowing clients within the private network to access the hosted application using a hostname instead of an IP address.

## Network Environment Update

The network environment was updated during the development of this project. The original subnet, `192.168.8.0/24`, was replaced with `192.168.1.0/24`. The server IP assignments were also updated to reflect the new network configuration.

The current network addressing is as follows:

| Component | Hostname | IP Address |
|---|---|---|
| DNS Server | `ns1.home.arpa` | `192.168.1.2` |
| Web Server | `www.home.arpa` | `192.168.1.11` |

**Note:** The current configuration and IP addresses documented in this repository reflect the updated network environment. Some screenshots and visual references are outdated and still show the previous `192.168.8.0/24` network configuration. They are retained for documentation purposes, so keep this in mind when comparing the screenshots with the current configuration.

## Objectives

- Deploy and configure an authoritative DNS server using BIND9.
- Manage DNS records for the private `home.arpa` zone.
- Deploy a containerized Node.js application using Docker.
- Configure Nginx as a reverse proxy for the containerized application.
- Provide hostname-based application access through `www.home.arpa`.
- Verify connectivity, service availability, and functionality from a client machine.
- Document server configurations, installation procedures, and troubleshooting steps.

## Architecture

| Server | OS | Role | IP Address | Services |
|---|---|---|---|---|
| `dns01` | Ubuntu Server | Authoritative DNS for `home.arpa` | `192.168.1.2` | BIND9 |
| `ws01` | Ubuntu Server | Application host and reverse proxy | `192.168.1.11` | Docker, Nginx |

**Request flow**

![Request Flow](assets/architecture/request-flow.png)

**Components**

- **DNS Server (`dns01`)** — BIND9 operates as the authoritative name server for `home.arpa`. It maintains DNS records for hosts within the private network, including the record mapping `www.home.arpa` to `ws01`.
- **Container Runtime (`ws01`)** — Docker runs the containerized Node.js application, with the application port `3000` published on the host.
- **Reverse Proxy (`ws01`)** — Nginx listens for incoming HTTP requests on port `80` and forwards them to the application running on `localhost:3000`.
- **Client** — A client machine connected to the private network uses `dns01` for hostname resolution and accesses the application through a web browser or command-line tools.

## Project Structure

```text
linux-server-infrastructure/
├── assets
│   └── architecture
│       └── request-flow.png
├── dns
│   ├── config
│   │   ├── bind
│   │   │   ├── home.arpa
│   │   │   ├── named.conf
│   │   │   ├── named.conf.local
│   │   │   ├── named.conf.options
│   │   │   └── named.conf.root-hints
│   │   └── netplan
│   │       └── 01-netcfg.yaml
│   ├── docs
│   │   ├── configuration.md
│   │   ├── installation.md
│   │   └── troubleshooting.md
│   ├── README.md
│   └── screenshots
│       ├── 01-os-installation.png
│       ├── 02-static-ip-conf.png
│       ├── 03-verify-static-ip-address.png
│       ├── 04-install-bind9.png
│       ├── 05-add-zone-entry.png
│       ├── 06-create-zone-file.png
│       ├── 07-named-checkconf.png
│       ├── 08-named-checkzone.png
│       ├── 09-restart-bind.png
│       └── 10-verify-functionality.png
├── LICENSE
├── README.md
└── web
    ├── configs
    │   ├── netplan
    │   │   └── 01-netcfg.yaml
    │   └── nginx
    │       ├── nginx.conf
    │       ├── sites-available
    │       │   ├── bayanlink
    │       │   └── default
    │       └── sites-enabled
    │           └── bayanlink
    ├── docs
    │   ├── configuration.md
    │   ├── installation.md
    │   └── troubleshooting.md
    ├── README.md
    └── screenshots
        ├── 01-os-installation.png
        ├── 02-install-docker-public-key.png
        ├── 03-cat-public-key.png
        ├── 04-add-apt-docker-repo-entry.png
        ├── 05-verify-docker-entry.png
        ├── 06-apt-update.png
        ├── 07-install-docker.png
        ├── 08-check-status.png
        ├── 09-docker-pull.png
        ├── 10-view-local-docker-images.png
        ├── 11-mistake1.png
        ├── 12-fix-for-mistake1-p1.png
        ├── 13-fix-for-mistake1-p2.png
        ├── 14-fix-for-mistake1-p3.png
        ├── 15-retry-and-check-logs.png
        ├── 16-install-nginx.png
        ├── 17-check-nginx-status.png
        ├── 18-nginx-config.png
        ├── 19-nginx-config2.png
        ├── 20-nginx-config-test.png
        ├── 21-web-hosting-test.png
        ├── 22-edit-preferred-dns.png
        └── 23-verify-functionality.png
```

## Documentation

Each server has its own documentation covering its installation, configuration, verification, and troubleshooting procedures.

### DNS Server

- [DNS Server Overview](dns/README.md) — Overview of the DNS server, its objectives, architecture, and verification procedures.
- [Installation](dns/docs/installation.md) — Instructions for installing and setting up BIND9.
- [Configuration](dns/docs/configuration.md) — Details on configuring BIND9 and the `home.arpa` zone.
- [Troubleshooting](dns/docs/troubleshooting.md) — Common DNS issues, diagnostic procedures, and solutions.

### Web Server

- [Web Server Overview](web/README.md) — Overview of the web server, Docker deployment, Nginx reverse proxy, and verification procedures.
- [Installation](web/docs/installation.md) — Instructions for installing Docker Engine and Nginx on Ubuntu Server.
- [Configuration](web/docs/configuration.md) — Details on deploying the containerized application and configuring Nginx.
- [Troubleshooting](web/docs/troubleshooting.md) — Common Docker, application, Nginx, networking, and DNS-related issues.

## Verification and Results

The infrastructure was tested through individual service checks and client-side verification.

**DNS Server (`dns01`)**

- BIND9 configuration and zone file validation using `named-checkconf` and `named-checkzone`.
- Verification of the BIND9 service status.
- DNS resolution testing from a Windows 11 client using PowerShell's `Resolve-DnsName`.

**Web Server (`ws01`)**

- Verification of the Docker container status and application startup logs.
- Nginx configuration validation using `nginx -t`.
- Verification of the Nginx reverse proxy.
- Browser-based testing from a Windows 11 client using `http://www.home.arpa`.

**Result**

The DNS and web server components were configured to provide hostname-based access to the containerized application through the private network. The application is accessed through Nginx over HTTP port `80`, with requests forwarded to the application running on port `3000`.

The application's root path (`/`) redirects to `/home`, where the application is served.

Implementation screenshots and verification evidence are maintained in the respective server directories.

## Future Improvements

- Configure HTTPS using TLS certificates.
- Introduce a secondary DNS server for redundancy.
- Implement firewall rules to restrict unnecessary network access.
- Add centralized monitoring and logging.
- Explore automated configuration management and deployment.
- Expand the infrastructure with additional Linux and Windows servers.

## References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)
- [RFC 8375 – Special-Use Domain `home.arpa.`](https://datatracker.ietf.org/doc/html/rfc8375)
- [Docker Engine Documentation](https://docs.docker.com/engine/)
- [Nginx Documentation](https://nginx.org/en/docs/)