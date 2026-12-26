# Web Server Installation Guide

This guide covers the installation and initial setup of the web server using Ubuntu Server, Docker, and Nginx. Docker is used to deploy the web application, while Nginx is installed as a reverse proxy to handle incoming HTTP requests and forward them to the application.

## 1. Install Ubuntu Server

Install Ubuntu Server on the machine or virtual machine designated as the web server.

During installation:

- Configure the hostname as `ws01`.
- Create an administrative user.
- Complete the installation and reboot the server.

![Ubuntu Server installation](../screenshots/01-os-installation.png)

## 2. Install Docker Engine

Docker Engine is used to run the web application in an isolated container environment.

### 2.1 Configure the Docker APT Repository

Ubuntu Server already includes the `/etc/apt/keyrings` directory. Proceed by downloading Docker's official GPG key.

Docker's official instructions use the following command:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

The options used in the command are:

| Option | Description |
|---|---|
| `-f` | Fail on HTTP errors instead of treating them as successful downloads. |
| `-s` | Enable silent mode to suppress progress output. |
| `-S` | Display error messages even when silent mode is enabled. |
| `-L` | Follow HTTP redirects. |
| `-o` | Specify the output file. |

In this setup, the following shorter command was used instead:

```bash
sudo curl -fL https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
```

Both commands download the GPG key and follow HTTP redirects. The shorter version omits the silent mode options (`-sS`).

![Install Docker public key](../screenshots/02-install-docker-public-key.png)

Verify that the downloaded key is present:

```bash
cat /etc/apt/keyrings/docker.asc
```

![Verify Docker public key](../screenshots/03-cat-public-key.png)

### 2.2 Add the Docker APT Repository

Add Docker's official repository to the system's APT sources by creating a repository configuration file using `sudo tee` and a here-document:

```bash
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

The command dynamically determines the system architecture and Ubuntu release codename to construct the appropriate repository entry.

The `sudo tee` command writes the repository configuration to `/etc/apt/sources.list.d/docker.list`, while `<<EOF` supplies the repository entry as input.

![Add Docker APT repository](../screenshots/04-add-apt-docker-repo-entry.png)

Verify the repository entry:

```bash
cat /etc/apt/sources.list.d/docker.list
```

![Verify Docker repository entry](../screenshots/05-verify-docker-entry.png)

Update the package index to include packages from the newly added repository:

```bash
sudo apt update
```

![Update APT package index](../screenshots/06-apt-update.png)

### 2.3 Install Docker Engine

Install Docker Engine, the CLI, containerd, Buildx, and the Docker Compose plugin:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

![Install Docker Engine](../screenshots/07-install-docker.png)

Check the Docker service status:

```bash
sudo systemctl status docker
```

The service should show an `active (running)` status.

![Verify Docker service](../screenshots/08-check-status.png)

### 2.4 Pull the Web Application Image

For this project, I used a pre-built web application image that I previously published to Docker Hub. Downloading the image to the web server was done using:

```bash
sudo docker pull <dockerhub-username>/<repository-name>:<tag>
```

![Pull Docker image](../screenshots/09-docker-pull.png)

Verify that the image has been downloaded successfully:

```bash
sudo docker images
```

![View local Docker images](../screenshots/10-view-local-docker-images.png)

> **Note:** The Docker image used in this project contains my web application, which relies on Supabase for backend functionality. Running this image in another environment requires the appropriate Supabase project configuration, environment variables, and network connectivity.
>
> Since the application depends on an external backend, simply pulling and running the same image may not provide a fully functional application in another environment.
>
> **Alternative:** If you only want to test the Docker installation and Nginx reverse proxy configuration, you can use another web application image, such as the official Nginx image:

```bash
sudo docker pull nginx:latest
```

This provides a basic web server that can be used to verify that the container is running and that Nginx can forward requests to it.

## 3. Install Nginx

Nginx is installed to serve as the web server's reverse proxy. It receives incoming HTTP requests and forwards them to the web application running inside the Docker container.

Update the package index:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx
```

![Install Nginx](../screenshots/16-install-nginx.png)

Check the Nginx service status:

```bash
sudo systemctl status nginx
```

The service should show an `active (running)` status.

![Verify Nginx service](../screenshots/17-check-nginx-status.png)

## Next Steps

After completing the installation of Ubuntu Server, Docker, and Nginx, proceed to the [Configuration Guide](configuration.md) to configure the web application container, Nginx reverse proxy, and hostname-based access to the application.