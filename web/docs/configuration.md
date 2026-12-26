# Web Server Configuration Guide

This guide explains how Docker and Nginx are configured on the Ubuntu Server to host web applications within the private `home.arpa` network. It covers the configuration files included in this repository, their purpose, and how the components work together to provide web hosting through an Nginx reverse proxy.

The configuration is designed to be adaptable to different web applications and Docker images. The specific application used during the original implementation is not a requirement for reproducing the web server infrastructure.

## 1. Configuration Files Overview

The repository contains copies of the configuration files used on the web server.

```text
configs/
├── netplan/
│   └── 01-netcfg.yaml
└── nginx/
    ├── nginx.conf
    ├── sites-available/
    │   ├── bayanlink
    │   └── default
    └── sites-enabled/
        └── bayanlink
```

Each file serves a specific purpose:

| File | Purpose |
|---|---|
| `netplan/01-netcfg.yaml` | Defines the network configuration of the Ubuntu Server. |
| `nginx/nginx.conf` | Main Nginx configuration file that defines global settings and includes additional configuration files. |
| `nginx/sites-available/bayanlink` | Example virtual host configuration used for the BayanLink application during this implementation. |
| `nginx/sites-available/default` | Contains the default Nginx virtual host configuration. |
| `nginx/sites-enabled/bayanlink` | Symbolic link that enables the `bayanlink` virtual host. |

> **Note:** The `bayanlink` filename reflects the application used during the original implementation. You can use a different filename and virtual host configuration when deploying another application.

## 2. Apply the Nginx Configuration

After installing Nginx, its configuration files are available under `/etc/nginx/`.

For this setup, a virtual host configuration is used to direct incoming HTTP requests to a web application running inside a Docker container.

### 2.1 Copy the Virtual Host Configuration

The repository includes an example virtual host configuration named `bayanlink`.

To use this configuration as a starting point, copy it into the Nginx `sites-available` directory:

```bash
sudo cp configs/nginx/sites-available/bayanlink /etc/nginx/sites-available/
```

The `sites-available` directory stores virtual host configurations that can be enabled or disabled independently.

If you are deploying a different application, create or modify a virtual host configuration according to its hostname, application port, and other deployment requirements.

### 2.2 Enable the Virtual Host

Enable the example configuration by creating a symbolic link inside `sites-enabled`:

```bash
sudo ln -s /etc/nginx/sites-available/bayanlink /etc/nginx/sites-enabled/
```

Nginx uses the `sites-enabled` directory to determine which virtual host configurations should be loaded.

> **Note:** The repository includes `sites-enabled/bayanlink` as a reference to the enabled configuration. When applying the configuration manually, create the symbolic link rather than copying the file into `sites-enabled`.
>
> If you use a different configuration filename, adjust the symbolic link command accordingly.

### 2.3 Validate and Reload Nginx

Before applying the configuration, check its syntax:

```bash
sudo nginx -t
```

If the configuration is valid, restart Nginx to apply the changes:

```bash
sudo systemctl restart nginx
```

![Nginx configuration syntax validation](../screenshots/20-nginx-config-test.png)

## 3. Understanding the Nginx Configuration

This section explains the purpose of the Nginx configuration files included in the repository.

### `nginx.conf`

The `nginx.conf` file is the primary configuration file for Nginx. It defines global settings and includes other configuration files.

A typical Nginx installation uses directives such as:

```nginx
include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*;
```

The `include` directives allow Nginx to load additional configuration files, making it easier to organize and maintain virtual hosts separately from the main configuration.

### `sites-available/bayanlink`

This file defines the virtual host used during the original implementation to handle requests for the BayanLink web application.

The configuration uses the `server` block to define how Nginx handles incoming HTTP requests.

The following are the important directives used in the reverse proxy configuration:

- **`listen`** Specifies the network port on which Nginx listens for incoming connections.

- **`server_name`** Specifies the hostname associated with the virtual host.

    For the original implementation, `www.home.arpa` is used as the hostname. Nginx uses the HTTP `Host` header to determine which virtual host should handle an incoming request.

- **`location`** Defines how Nginx handles requests matching a particular URI. The root location `/` is used to handle requests intended for the web application.

- **`proxy_pass`** Forwards incoming requests to the backend application running inside the Docker container.

    For example:

    ```nginx
    proxy_pass http://localhost:3000;
    ```

    This forwards requests to port `3000` on the local server, where the web application is exposed by Docker.

The following screenshot show the virtual host configuration used during the implementation:

![Nginx virtual host configuration](../screenshots/18-nginx-config.png)

> **Note:** The hostname, listening port, and upstream destination shown in the example configuration are specific to the original deployment. When using another application, adjust these directives to match its requirements.

### Understanding the Reverse Proxy Flow

The web server uses Nginx as a reverse proxy between clients and the application container.

The request flow is:
1. A client accesses `www.home.arpa`.
2. DNS resolves the hostname to the web server's IP address.
3. The client sends an HTTP request to the web server on port `80`.
4. Nginx receives the request and matches the virtual host using the `Host` header.
5. Nginx forwards the request to the application running on the configured Docker host port.
6. The application processes the request and returns a response through Nginx to the client.

This allows the application to be accessed through a hostname without requiring clients to connect directly to the application's port.

## 4. Docker Application Configuration

Docker is used to run web applications in isolated container environments.

The application image is pulled from a container registry, such as Docker Hub, and executed on the Ubuntu Server. Docker handles the container lifecycle, while Nginx provides the reverse proxy functionality.

### 4.1 Understanding Port Mapping

Docker allows container ports to be published on the host using the following format:

```text
HOST_PORT:CONTAINER_PORT
```

For example:

```bash
-p 3000:3000
```

This maps port `3000` on the Ubuntu host to port `3000` inside the container.

With this mapping, Nginx can forward requests to:

```text
http://localhost:3000
```

The client does not need to access port `3000` directly because Nginx handles incoming HTTP requests on port `80`.

> **Note:** The port mapping shown above is based on the application used during the original implementation. Different applications and container images may use different internal ports and startup configurations. Adjust the Docker port mapping and Nginx `proxy_pass` destination accordingly.

### 4.2 Application Image Used During Implementation

For this project, the deployed application image was BayanLink, a previously built image published to Docker Hub.

![Pulling the application image from Docker Hub](../screenshots/09-docker-pull.png)

The downloaded image can be inspected using:

```bash
sudo docker images
```

![Locally available Docker images](../screenshots/10-view-local-docker-images.png)

> **Note:** BayanLink relies on Supabase for backend functionality. Running the same image in another environment requires the appropriate Supabase project configuration, environment variables, and network connectivity to the backend services.
>
> Pulling the image alone does not provide these external backend services, so the application may not function correctly in an environment without the required configuration.
>
> **Alternative:** Anyone reproducing this infrastructure can use their own web application image or another suitable image for testing. For example, the official Nginx image can be used as a simple HTTP server to test container deployment and reverse proxy functionality without requiring the BayanLink backend.

## 5. Validate the Configuration

After applying the configurations, validate the Nginx setup and verify that the web application can be reached.

**Check the Nginx configuration syntax:**

```bash
sudo nginx -t
```

A successful validation should report that the configuration syntax is valid and the configuration test is successful.

**Check the Nginx service status:**

```bash
sudo systemctl status nginx
```

![Nginx service status](../screenshots/17-check-nginx-status.png)

**Check the running Docker containers:**

```bash
sudo docker ps
```

This displays the currently running containers, including their published ports.

**Test the web application:**

Access the configured hostname from a client within the private network:

```text
http://www.home.arpa
```

The hostname should resolve to the web server's IP address, and Nginx should forward the request to the application container.

![Verifying web application functionality](../screenshots/23-verify-functionality.png)

Refer to the [Verification and Testing](../README.md#verification-and-testing) section in the README for the complete testing procedure.

If you encounter configuration errors or connectivity issues, refer to the [Troubleshooting Guide](troubleshooting.md).

## References

- [Nginx Documentation](https://nginx.org/en/docs/)
- [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Port Publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Docker Hub - Nginx Official Image](https://hub.docker.com/_/nginx)