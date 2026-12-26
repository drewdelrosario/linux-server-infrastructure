# DNS Server

## Overview

`dns01` is an Ubuntu Server machine running BIND9, configured to serve as the authoritative DNS server for the private `home.arpa` zone. It resolves domain names within the homelab network, including `www.home.arpa`, which points to the web server hosting the containerized application.

> **Documentation Notice**: Some screenshots in this section reflect the previous network configuration (192.168.8.0/24). The current environment uses 192.168.1.0/24. Refer to the root README for the updated network addressing.

## Objectives

- Install and run BIND9 on Ubuntu Server
- Act as the authoritative name server for the `home.arpa` zone
- Define DNS records for hosts on the private network, including `www.home.arpa`
- Make the zone resolvable by clients on the network
- Verify resolution from a Windows 11 client using PowerShell's `Resolve-DnsName`

## Requirements

- Ubuntu Server
- BIND9
- A static IP address assigned to the server
- A private network where clients can reach the server
- `sudo` access on the server
- Port 53 (TCP and UDP) reachable from clients


## Verification and Testing

### 1. Validate BIND9 Configuration

Before restarting the service, validate the BIND9 configuration syntax and DNS zone file.

**Check the configuration syntax:**

```bash
sudo named-checkconf
```

![check configuration](./screenshots/07-named-checkconf.png)

If the command completes without producing output, the configuration syntax is valid.

**Validate the DNS zone file:**

```bash
sudo named-checkzone home.arpa /etc/bind/home.arpa
```

![check zone](./screenshots/08-named-checkzone.png)

A successful validation should return an OK status, indicating that the zone file is valid.

### 2. Restart and Verify the BIND9 Service

After successful configuration validation, restart the BIND9 service and check its status.

```bash
sudo systemctl restart bind9
sudo systemctl status bind9
```

![restart bind9 service](./screenshots/09-restart-bind.png)

Verify that the service is active and running.

### 3. Test DNS Resolution

From a Windows 11 client, query the DNS server directly using PowerShell.

```powershell
Resolve-DnsName www.home.arpa -Type A -Server 192.168.1.2
```

This command queries the DNS server at 192.168.1.2 for the IPv4 address (A record) of www.home.arpa.

**Results**

![DNS resolution test from Windows 11](./screenshots/10-verify-functionality.png)

The DNS server successfully resolves www.home.arpa to 192.168.1.2 when queried directly from the Windows 11 client. This confirms that the server is responding to DNS queries and returning the expected A record.

## Project Structure

```
dns/
├── README.md
│
├── config/
│   ├── bind/
│   │   ├── home.arpa
│   │   ├── named.conf
│   │   ├── named.conf.local
│   │   ├── named.conf.options
│   │   └── named.conf.root-hints
│   │
│   └── netplan/
│       └── 01-netcfg.yaml
│
├── docs/
│   ├── configuration.md
│   ├── installation.md
│   └── troubleshooting.md
│
└── screenshots/
    ├── 01-os-installation.png
    ├── 02-static-ip-conf.png
    ├── 03-verify-static-ip-address.png
    ├── 04-install-bind9.png
    ├── 05-add-zone-entry.png
    ├── 06-create-zone-file.png
    ├── 07-named-checkconf.png
    ├── 08-named-checkzone.png
    ├── 09-restart-bind.png
    └── 10-verify-functionality.png
```

## Documentation

The following guides cover the installation, configuration, and maintenance of the DNS server.

- [Installation](docs/installation.md) — Instructions for installing and setting up BIND9.
- [Configuration](docs/configuration.md) — Details on configuring BIND9 and the home.arpa zone.
- [Troubleshooting](docs/troubleshooting.md) — Common issues, diagnostic procedures, and solutions.

## References

- [BIND9 Administrator Reference Manual](https://bind9.readthedocs.io/)
- [RFC 8375: Special-Use Domain `home.arpa.`](https://datatracker.ietf.org/doc/html/rfc8375)
- [Ubuntu Server documentation: DNS](https://documentation.ubuntu.com/server/)