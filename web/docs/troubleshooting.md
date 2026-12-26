# Web Server Troubleshooting Guide

This guide covers common issues that may occur when configuring, running, and testing the Nginx web server and Dockerized application within the private `home.arpa` network.

## 1. Docker Container Fails to Start

**Symptoms:**
- The application container exits unexpectedly.
- The container does not appear in `docker ps`.
- Docker reports an error during container creation.
- The application does not become accessible.

**Check the running containers:**

```bash
sudo docker ps
```

**Check all containers, including stopped ones:**

```bash
sudo docker ps -a
```

**Inspect container logs:**

```bash
sudo docker logs web-server
```

**Possible causes:**
- Application startup errors.
- Missing environment variables.
- Incorrect Docker image or container configuration.
- Port conflicts on the host.
- Application process exits unexpectedly.

**Solution:**

Review the container logs to identify the cause. If the container requires environment variables, ensure that they are supplied during creation.

For this project, the application requires an environment file for its Supabase backend configuration.

Use the following command to create the container:

```bash
sudo docker run \
  -p 3000:3000 \
  --name web-server \
  --env-file .env \
  -d kyorou/bayanlink:v1.0
```

Verify that the container is running:

```bash
sudo docker ps
```

Review the application logs:

```bash
sudo docker logs web-server
```

**Documented implementation issue:**

The initial container was started without explicitly supplying the environment file. The container was subsequently recreated using `--env-file .env` to provide the required application configuration.

![Initial Docker container execution](../screenshots/11-mistake1.png)

The network interface and Netplan configuration were also inspected during troubleshooting:

![Inspect network interfaces](../screenshots/12-fix-for-mistake1-p1.png)

![Review Netplan configuration](../screenshots/13-fix-for-mistake1-p2.png)

![Verify network interface configuration](../screenshots/14-fix-for-mistake1-p3.png)

The container was recreated and its startup logs were checked:

![Retry Docker container and check logs](../screenshots/15-retry-and-check-logs.png)

## 2. Nginx Configuration Errors

**Symptoms:**
- Nginx fails to restart or reload.
- The configuration validation command reports an error.
- The web server does not serve the expected virtual host.

**Check the configuration syntax:**

```bash
sudo nginx -t
```

**Inspect the complete loaded configuration:**

```bash
sudo nginx -T
```

**Possible causes:**
- Missing semicolons or braces in configuration files.
- Incorrect Nginx directives.
- Invalid file paths.
- Incorrect `server_name` or `proxy_pass` values.
- Incorrect symbolic links inside `sites-enabled`.

**Solution:**

Review the reported file and line number, correct the configuration error, and run `nginx -t` again.

If the configuration test succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

If necessary, inspect the virtual host configuration:

```bash
sudo nano /etc/nginx/sites-available/bayanlink
```

Verify that the virtual host contains the correct server name and reverse proxy destination.

## 3. Nginx Service Fails to Start

**Symptoms:**
- The Nginx service is inactive or failed.
- Nginx does not start after configuration changes.
- The web server cannot accept HTTP connections.

**Check the service status:**

```bash
sudo systemctl status nginx
```

**Inspect service logs:**

```bash
sudo journalctl -u nginx -n 50 --no-pager
```

**Inspect the Nginx error log:**

```bash
sudo tail -n 50 /var/log/nginx/error.log
```

**Possible causes:**
- Invalid Nginx configuration.
- Port 80 is already in use.
- Incorrect file permissions.
- Missing configuration files.
- Invalid symbolic links.

**Solution:**

Review the service logs to identify the cause. Validate the Nginx configuration before attempting to restart the service:

```bash
sudo nginx -t
```

After correcting the issue, restart Nginx:

```bash
sudo systemctl restart nginx
```

Verify that the service is running:

```bash
sudo systemctl status nginx
```

## 4. Application Returns 502 Bad Gateway

**Symptoms:**
- Nginx returns a `502 Bad Gateway` response.
- The application cannot be accessed through the web server.
- Nginx is running, but the upstream application is unavailable.

**Check the Docker container:**

```bash
sudo docker ps
```

**Inspect application logs:**

```bash
sudo docker logs web-server
```

**Test the application directly from the server:**

```bash
curl -I http://localhost:3000
```

**Possible causes:**
- The Docker container is not running.
- The application failed to start.
- The application is listening on an incorrect port.
- The Nginx `proxy_pass` destination is incorrect.
- The upstream application is not responding.

**Solution:**

1. Verify that the Docker container is running:

   ```bash
   sudo docker ps
   ```

2. Inspect the application logs:

   ```bash
   sudo docker logs web-server
   ```

3. Confirm that the application responds on port 3000:

   ```bash
   curl -I http://localhost:3000
   ```

4. Inspect the Nginx virtual host configuration:

   ```bash
   sudo nano /etc/nginx/sites-available/bayanlink
   ```

5. Verify that the reverse proxy points to the correct application port:

   ```nginx
   proxy_pass http://localhost:3000;
   ```

6. Validate and reload Nginx:

   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   ```

## 5. Website Cannot Be Accessed Through Its Hostname

**Symptoms:**
- `www.home.arpa` cannot be accessed.
- Accessing the web server through its IP address works, but hostname-based access fails.
- The browser reports that the hostname cannot be resolved.

**Test hostname resolution:**

```bash
getent hosts www.home.arpa
```

**Query the DNS server directly:**

```bash
dig @192.168.1.2 www.home.arpa
```

**Possible causes:**
- The DNS record is missing or incorrect.
- The client is using the wrong DNS server.
- The DNS server is unreachable.
- The client's DNS configuration has not been updated.
- The hostname does not match the Nginx virtual host configuration.

**Solution:**

1. Verify that the DNS server contains the expected record:

   ```text
   www.home.arpa -> 192.168.1.11
   ```

2. Confirm that the client is using the intended DNS server:

   ```bash
   resolvectl status
   ```

3. Check that the DNS server is reachable:

   ```bash
   ping -c 4 192.168.1.2
   ```

4. Verify that the Nginx virtual host uses the correct hostname:

   ```nginx
   server_name www.home.arpa;
   ```

5. Validate the Nginx configuration:

   ```bash
   sudo nginx -t
   ```

6. Test hostname resolution and website accessibility again:

   ```bash
   getent hosts www.home.arpa
   curl -I http://www.home.arpa
   ```

## 6. Additional Diagnostic Commands

The following commands can help investigate web server issues:

| Command | Purpose |
|---|---|
| `sudo docker ps` | Checks running Docker containers. |
| `sudo docker ps -a` | Lists all Docker containers, including stopped ones. |
| `sudo docker logs web-server` | Displays application container logs. |
| `sudo docker inspect web-server` | Inspects Docker container configuration. |
| `sudo systemctl status nginx` | Checks the Nginx service status. |
| `sudo journalctl -u nginx -n 50 --no-pager` | Displays recent Nginx service logs. |
| `sudo nginx -t` | Validates Nginx configuration syntax. |
| `sudo nginx -T` | Displays the loaded Nginx configuration. |
| `sudo ss -tulpn` | Displays listening network sockets. |
| `ip address` | Displays network interfaces and assigned IP addresses. |
| `ip route` | Displays the routing table. |
| `getent hosts www.home.arpa` | Checks hostname resolution. |
| `dig @192.168.1.2 www.home.arpa` | Queries the DNS server directly. |
| `curl -I http://localhost:3000` | Tests the application directly. |
| `curl -I http://www.home.arpa` | Tests the website through Nginx. |
| `sudo ufw status` | Checks UFW firewall status and rules. |

## References

- [Docker Engine Documentation](https://docs.docker.com/engine/)
- [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)
- [Nginx Documentation](https://nginx.org/en/docs/)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Netplan Documentation](https://netplan.readthedocs.io/)
- [BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/)