# DNS Server Troubleshooting Guide

This guide covers common issues that may occur when configuring, running, and testing the BIND9 DNS server for the private `home.arpa` zone.

## 1. BIND9 Configuration Errors

**Symptoms:**
- BIND9 fails to restart.
- The configuration validation command reports an error.
- The DNS service does not start successfully.

**Check the configuration syntax:**

```bash
sudo named-checkconf
```

**Possible causes:**
- Missing semicolons or braces in configuration files.
- Incorrect configuration directives.
- Invalid file paths in `include` or zone declarations.
- Incorrect zone configuration.

**Solution:**

Review the reported file and line number, correct the syntax error, and run `named-checkconf` again.

## 2. DNS Zone File Validation Fails

**Symptoms:**
- `named-checkzone` reports an error.
- BIND9 cannot load the `home.arpa` zone.

**Validate the zone file:**

```bash
sudo named-checkzone home.arpa /etc/bind/home.arpa
```

**Possible causes:**
- Missing or misplaced periods in fully qualified domain names.
- Incorrect SOA record formatting.
- Missing fields in DNS records.
- Invalid record syntax.

**Solution:**

Review the zone file and correct the reported errors. Run the validation command again until it returns an `OK` status.

If you modify the zone file, increment the SOA serial number to reflect the update.

## 3. BIND9 Service Fails to Start

**Symptoms:**
- The service is inactive or failed.
- BIND9 does not start after configuration changes.

**Check the service status:**

```bash
sudo systemctl status bind9
```

**Inspect service logs:**

```bash
sudo journalctl -u bind9 -n 50 --no-pager
```

**Possible causes:**
- Invalid configuration files.
- Zone file errors.
- Incorrect file paths.
- File permission issues.

**Solution:**

Review the service logs to identify the cause. Validate the configuration and zone file before attempting to restart the service:

```bash
sudo named-checkconf
sudo named-checkzone home.arpa /etc/bind/home.arpa
```

After correcting the issue, restart BIND9:

```bash
sudo systemctl restart bind9
```

## 4. DNS Resolution Fails

**Symptoms:**
- `Resolve-DnsName` cannot resolve a hostname.
- The DNS query times out.
- The client cannot retrieve the expected IP address.

**Test the DNS server directly from the Windows client:**

```powershell
Resolve-DnsName www.home.arpa -Type A -Server 192.168.1.2
```

**Possible causes:**
- The client cannot reach the DNS server.
- The DNS server is not running.
- The client is querying the wrong DNS server.
- The required DNS record is missing or incorrect.
- DNS traffic is blocked by a firewall.

**Solution:**

1. Verify that the DNS server is running:

   ```bash
   sudo systemctl status bind9
   ```

2. Verify that the DNS server has the expected IP address:

   ```bash
   ip address
   ```

3. Check that the client can reach the DNS server:

   ```powershell
   ping 192.168.1.2
   ```

4. Confirm that the DNS query is directed to `192.168.1.2`.
5. Review the `home.arpa` zone file and confirm that the requested record exists.
6. Check firewall rules to ensure DNS traffic is allowed over both UDP and TCP port 53.

## 5. DNS Returns an Incorrect IP Address

**Symptoms:**
- DNS resolution succeeds but returns an unexpected IP address.
- A hostname resolves to an outdated address.

**Check the configured DNS record:**

```bash
sudo nano /etc/bind/home.arpa
```

For example, the expected records in this setup are:

```dns
ns1 IN A 192.168.1.2
www IN A 192.168.1.11
```

**Possible causes:**
- An incorrect IP address in the zone file.
- The zone file was modified but BIND9 was not reloaded or restarted.
- The client is receiving a cached DNS response.

**Solution:**

1. Correct the affected DNS record.
2. Increment the SOA serial number.
3. Validate the zone file:

   ```bash
   sudo named-checkzone home.arpa /etc/bind/home.arpa
   ```

4. Reload the BIND9 service:

   ```bash
   sudo systemctl reload bind9
   ```

5. Query the DNS server directly again:

   ```powershell
   Resolve-DnsName www.home.arpa -Type A -Server 192.168.1.2
   ```

## 6. Additional Diagnostic Commands

The following commands can help investigate DNS server issues:

| Command | Purpose |
|---|---|
| `sudo systemctl status bind9` | Checks the BIND9 service status. |
| `sudo journalctl -u bind9` | Displays BIND9 service logs. |
| `sudo named-checkconf` | Validates BIND9 configuration syntax. |
| `sudo named-checkzone home.arpa /etc/bind/home.arpa` | Validates the DNS zone file. |
| `ip address` | Displays network interfaces and assigned IP addresses. |
| `sudo ss -tulpn \| grep :53` | Checks whether a process is listening on DNS port 53. |
| `sudo ufw status` | Checks UFW firewall status and rules. |

## References

- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)
- [Ubuntu Server Documentation - DNS](https://documentation.ubuntu.com/server/how-to/networking/install-dns/)