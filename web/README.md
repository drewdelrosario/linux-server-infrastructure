# Web Server

## Overview

`ws01` is an Ubuntu Server machine running Docker and Nginx, configured to host a containerized Node.js application within the private `home.arpa` homelab network. The Node.js application runs locally on port `3000` inside a Docker container, while Nginx acts as a reverse proxy, accepting HTTP requests on port `80` and forwarding them to the locally hosted application.

> **Documentation Notice**: Some screenshots in this section reflect the previous network configuration (192.168.8.0/24). The current environment uses 192.168.1.0/24. Refer to the root README for the updated network addressing.

## Objectives

- Install and configure Docker on Ubuntu Server
- Deploy and run a containerized Node.js application
- Install and configure Nginx as a reverse proxy
- Configure Nginx to listen for HTTP requests on port 80
- Forward incoming requests to the locally hosted Node.js application on port 3000
- Make the application accessible through www.home.arpa within the private network
- Verify application accessibility from a client machine using a web browser

## Requirements

- Ubuntu Server
- Docker Engine
- Nginx
- A static IP address assigned to the server
- A private network where clients can reach the server
- `sudo` access on the server
- Port 80 (TCP) reachable from clients
- Port 3000 (TCP) accessible locally by Nginx for reverse proxying the Node.js application


## Verification and Testing

### 1. Verify the Docker Container

Check whether the Node.js application container is running and review its startup logs.

**List running containers:**

```bash
sudo docker ps
```

**Check container logs:**

```bash
sudo docker logs web-server
```

![Verify Docker container status and logs](./screenshots/15-retry-and-check-logs.png)

Use the output of `docker ps` to verify that the `web-server` container is running and that its port mapping exposes port `3000`.

Review the container logs to confirm that the Node.js application started successfully and is listening on port `3000`.

### 2. Verify the Nginx Reverse Proxy

Check the Nginx configuration syntax before restarting the service.

**Validate the configuration and restart Nginx:**

```bash
sudo nginx -t
sudo systemctl restart nginx
```

![check configuration and restart nginx](./screenshots/20-nginx-config-test.png)

A successful validation should report that the syntax is OK and the configuration test is successful.

### 3. Test Application Accessibility from a Client

From a Windows 11 client connected to the private network, access the application using its hostname.

**Using a web browser:**

```text
http://www.home.arpa
```

![application accessibility test](./screenshots/23-verify-functionality.png)

The root path (/) does not serve a dedicated page. Instead, accessing http://www.home.arpa automatically redirects the client to http://www.home.arpa/home, where the Node.js application is served.

The application should load successfully through www.home.arpa over HTTP port 80. This confirms that the application is running inside its Docker container, Nginx is forwarding incoming requests correctly, and the web server is accessible from the private network.

## Project Structure

```
web/
├── README.md
│
├── configs/
│   ├── netplan/
│   │   └── 01-netcfg.yaml
│   │
│   └── nginx/
│       ├── nginx.conf
│       │
│       ├── sites-available/
│       │   ├── bayanlink
│       │   └── default
│       │
│       └── sites-enabled/
│           └── bayanlink
│
├── docs/
│   ├── configuration.md
│   ├── installation.md
│   └── troubleshooting.md
│
└── screenshots/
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

The following guides cover the installation, configuration, deployment, and maintenance of the web server.

- [Installation](docs/installation.md) — Instructions for installing Docker Engine, Docker Compose, and Nginx on Ubuntu Server.
- [Configuration](docs/configuration.md) — Details on deploying the Node.js application using Docker and configuring Nginx as a reverse proxy.
- [Troubleshooting](docs/troubleshooting.md) — Common issues, diagnostic procedures, and solutions related to Docker containers, Node.js, and Nginx.

## References

- [Docker Engine documentation](https://docs.docker.com/engine/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Nginx documentation](https://nginx.org/en/docs/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)