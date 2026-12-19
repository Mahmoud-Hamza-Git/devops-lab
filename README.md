# DevOps Lab

My hands-on lab for learning DevOps. I practice on a real Ubuntu server and write down every step, so I can rebuild the lab from scratch.

- [Journal](JOURNAL.md): what broke, why, and how I fixed it.

## Lab setup

- Server: Dell Precision 7510, 15 GB RAM, 128 GB SSD (OS), 500 GB HDD
- OS: Ubuntu 26.04.1 LTS
- IP: 192.168.1.12 (from DHCP, may change)

1. On the server, install SSH:

   ```bash
   sudo apt update
   sudo apt install openssh-server -y
   ```

2. On the server, check SSH: `systemctl status ssh.socket`
   Expected: `active (listening)`
3. On the server, find the IP: `ip addr`
4. From Windows, connect: `ssh hamza@192.168.1.12`
5. Check the kernel: `uname -r`
   Expected: `7.0.0-48-generic` or newer

## Known issues

- `ssh.service` shows `inactive (dead)` but login works: normal, `ssh.socket` starts it on the first connection.
- The IP changed after a reboot: run `ip addr` on the server. Permanent fix: DHCP reservation on the router.

## Docker installation

Installs Docker Engine on the server from Docker's official `apt` repository.
Tested on Ubuntu 26.04.1 with Docker 29.10.2. Source: <https://docs.docker.com/engine/install/ubuntu/>

Run everything on the server, not on Windows.

### 1. Check if Docker is already installed

```bash
docker --version
```

- `command not found: docker`: not installed, continue with step 2.
- A version number: already installed, go to step 6.

### 2. Install the required tools

`curl` downloads files. `ca-certificates` lets it verify `https` sites.

```bash
sudo apt update
sudo apt install -y ca-certificates curl
```

### 3. Add Docker's GPG key

`apt` uses this key to verify that the packages really come from Docker.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 4. Add Docker's apt repository

This tells `apt` where to download Docker from. Copy the block as it is: the last `EOF` must have no spaces before it.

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

Expected: the output contains `Suites: resolute` (the codename of Ubuntu 26.04).

### 5. Install Docker

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### 6. Verify

Check that the daemon is running (press `q` to exit):

```bash
systemctl status docker
```

Expected: `active (running)`, and `enabled`, which means it starts on every boot.

Run a test container:

```bash
sudo docker run hello-world
```

Expected, among other lines:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
