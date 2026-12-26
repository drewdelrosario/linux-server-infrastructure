# DNS Server Installation Guide

This guide covers the installation and initial setup of the DNS server using Ubuntu Server and BIND9.

## 1. Install Ubuntu Server

Install Ubuntu Server on the machine or virtual machine designated as the DNS server.

During installation:

- Configure the hostname as `dns01`.
- Create an administrative user.
- Complete the installation and reboot the server.

![Ubuntu Server installation](../screenshots/01-os-installation.png)

## 2. Configure a Static IP Address

Assign a static IP address to the DNS server to ensure that clients can consistently reach it.

The server uses the following network configuration:

| Setting | Value |
|---|---|
| Hostname | `dns01` |
| Static IP address | `192.168.8.3` |

Ubuntu Server uses Netplan to manage network configuration.

Identify the network interface and its MAC address:

```bash
ip address
```

The repository includes the Netplan configuration used by this server:

`config/netplan/01-netcfg.yaml`

![Static IP configuration](../screenshots/02-static-ip-conf.png)

Review the configuration file and adapt it to your environment before applying it. In particular, update the following values as necessary:

- Network interface name.
- MAC address (`macaddress`) to match your own network interface.
- Static IP address and subnet.
- Default gateway.
- DNS settings.

**Important:** Do not copy the provided Netplan configuration without reviewing and adapting it to your environment. The MAC address belongs to the original server's network interface, while the IP address, subnet, gateway, and DNS settings are specific to the original network. Replace these values with the appropriate ones for your own network before applying the configuration.

Once updated, copy the configuration file to the server's Netplan configuration directory:

```bash
sudo cp config/netplan/01-netcfg.yaml /etc/netplan/01-netcfg.yaml
```

Set the appropriate file permissions:

```bash
sudo chmod 600 /etc/netplan/01-netcfg.yaml
```

Apply the configuration:

```bash
sudo netplan apply
```

Verify that the static IP address has been assigned:

```bash
ip address
```

![Verify Static IP](../screenshots/03-verify-static-ip-address.png)

```text
inet 192.168.8.3/24 brd 192.168.8.255 scope global ens33
```

The output confirms that the static IP address `192.168.8.3/24` has been successfully assigned to the `ens33` network interface. The `/24` prefix indicates the subnet mask (`255.255.255.0`), while `192.168.8.255` is the broadcast address.

## 3. Install BIND9

Update the package index:

```bash
sudo apt update
```

Install BIND9 and its utilities:

```bash
sudo apt install bind9
```

![BIND9 installation](../screenshots/04-install-bind9.png)

Check the BIND9 service status:

```bash
sudo systemctl status bind9
```

The service should show an `active (running)` status.

## Next Steps

After completing the installation and initial network setup, proceed to the [Configuration Guide](configuration.md) to configure BIND9 and establish authoritative DNS resolution for the private `home.arpa` zone.