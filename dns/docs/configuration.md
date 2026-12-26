# DNS Server Configuration Guide

This guide explains how BIND9 is configured to serve as the authoritative DNS server for the private `home.arpa` zone. It covers the configuration files included in this repository, their purpose, and the steps required to configure and verify the DNS server.

## 1. Configuration Files Overview

The repository contains copies of the BIND9 configuration files used on the DNS server.

```text
config/bind/
├── home.arpa
├── named.conf
├── named.conf.local
├── named.conf.options
└── named.conf.root-hints
```

Each file serves a specific purpose:

| File | Purpose |
|---|---|
| `named.conf` | Main BIND9 configuration file that includes other configuration files. |
| `named.conf.options` | Defines global server options. |
| `named.conf.local` | Declares locally configured DNS zones. |
| `named.conf.root-hints` | Configures the root hints zone. |
| `home.arpa` | Contains DNS records for the private `home.arpa` zone. |

## 2. Configure the BIND9 Files

After installing BIND9, most of its configuration files are already present in `/etc/bind/`.

For this setup, only two files required changes:

1. `home.arpa` — a custom zone file containing the DNS records for the `home.arpa` domain.
2. `named.conf.local` — the existing configuration file modified to register the `home.arpa` zone.

Copy the custom zone file to the BIND9 configuration directory:

```bash
sudo cp config/bind/home.arpa /etc/bind/
```

Next, edit the existing `named.conf.local` file:

```bash
sudo nano /etc/bind/named.conf.local
```

Add the following zone declaration while keeping the existing contents:

```conf
zone "home.arpa." {
    type master;
    file "/etc/bind/home.arpa";
};
```

The remaining configuration files are included in the repository for documentation and reference purposes. Their existing configurations were left unchanged during this setup.

## 3. Understanding the BIND9 Configuration

This section explains the purpose of the configuration files included in the repository.

### `named.conf`

The `named.conf` file is the primary configuration file for BIND9. It includes other configuration files so that BIND9 can load their settings.

```conf
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.root-hints";
```

The `include` directives allow the configuration to be separated into multiple files, making it easier to organize and maintain.

### `named.conf.options`

This file defines the global options applied to the BIND9 server.

```conf
options {
    directory "/var/cache/bind";
};
```

The `directory` directive specifies the working directory used by BIND9 for files such as temporary data and other runtime-related files.

### `named.conf.local`

This file declares the DNS zones managed by the server.

```conf
zone "home.arpa." {
    type master;
    file "/etc/bind/home.arpa";
};
```

The directives have the following purposes:

- `zone "home.arpa."` identifies the DNS zone being configured.
- `type master` specifies that this server holds the primary, writable copy of the zone.
- `file "/etc/bind/home.arpa"` specifies the location of the zone file containing the DNS records.

This configuration establishes the server as the authoritative primary name server for the `home.arpa` zone.

### `named.conf.root-hints`

This file configures the root hints zone.

```conf
zone "." {
    type hint;
    file "/usr/share/dns/root.hints";
};
```

The directives have the following purposes:

- `zone "."` represents the DNS root zone.
- `type hint` specifies that the zone provides root server hints.
- `file "/usr/share/dns/root.hints"` specifies the location of the root hints data file.

Root hints provide BIND9 with information about DNS root servers, which can be used when performing recursive DNS resolution.

## 4. Configure the DNS Zone File

### `home.arpa`

The `home.arpa` file contains the DNS records for the private zone.

```dns
$TTL 3600

@   IN  SOA ns1.home.arpa. admin.home.arpa. (
        2026120801  ; Serial
        3600        ; Refresh every 1hr
        900         ; Retry after 15min
        604800      ; Expire after 7days if no refresh
        86400       ; Minimum Negative TTL 1day
    )

@   IN  NS  ns1.home.arpa.

ns1 IN  A   192.168.1.2

www IN  A   192.168.1.11
```

The zone file defines the authoritative information for `home.arpa`, including its SOA record, NS record, and host address records.

### Understanding the SOA Record

The Start of Authority (SOA) record identifies the primary name server for the zone and defines timing parameters used in zone maintenance.

| Field | Value | Description |
|---|---|---|
| Primary name server | `ns1.home.arpa.` | Identifies the primary name server for the zone. |
| Responsible party | `admin.home.arpa.` | Represents the responsible administrator's email address (`admin@home.arpa`). |
| Serial | `2026120801` | Version number of the zone file. Increment this value whenever the zone is updated. |
| Refresh | `3600` | Secondary servers check for updates every hour. |
| Retry | `900` | Secondary servers retry after 15 minutes if a refresh fails. |
| Expire | `604800` | Secondary servers stop treating the zone data as valid after seven days without a successful refresh. |
| Negative TTL | `86400` | Determines how long negative DNS responses can be cached. |

### Understanding the DNS Records

**NS Record**

```dns
@ IN NS ns1.home.arpa.
```

The NS record identifies `ns1.home.arpa` as the authoritative name server for the zone.

**A Records**

```dns
ns1 IN A 192.168.1.2
www IN A 192.168.1.11
```

A records map hostnames to IPv4 addresses.

| Hostname | IPv4 Address | Purpose |
|---|---|---|
| `ns1.home.arpa` | `192.168.1.2` | DNS server |
| `www.home.arpa` | `192.168.1.11` | Web server |

The `$TTL 3600` directive sets the default Time to Live (TTL) of records in the zone to 3600 seconds, or one hour. This determines how long DNS records can be cached before they need to be queried again.

## 5. Validate the Configuration

After configuring the zone file and registering the zone, validate the configuration before restarting BIND9.

**Check the main configuration syntax:**

```bash
sudo named-checkconf
```

If the command completes without producing output, the configuration syntax is valid.

![BIND9 configuration syntax validation](../screenshots/07-named-checkconf.png)

**Validate the DNS zone file:**

```bash
sudo named-checkzone home.arpa /etc/bind/home.arpa
```

A successful validation should return an `OK` status.

![DNS zone file validation](../screenshots/08-named-checkzone.png)

Once the configuration checks pass:

- Proceed to the [Verification and Testing](../README.md#verification-and-testing) section in the README to restart the BIND9 service and test DNS resolution.
- Refer to the [Troubleshooting Guide](troubleshooting.md) if you encounter configuration errors or issues during setup.

## References

- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)
- [RFC 1035: Domain Names - Implementation and Specification](https://datatracker.ietf.org/doc/html/rfc1035)
- [RFC 8375: Special-Use Domain `home.arpa.`](https://datatracker.ietf.org/doc/html/rfc8375)