# Docker Compose on Raspberry Pi

First, [prepare the Raspberry Pi](../readme.md#prepare-the-raspberry-pi).

## Install Docker Engine and Compose

Compose needs Docker Engine and the Compose plugin. The commands below install
them from Docker's apt repository on supported **64-bit Raspberry Pi OS**
(`arm64`). First check Docker's
[Debian installation instructions](https://docs.docker.com/engine/install/debian/)
for supported releases and conflicting packages; resolve any conflicts before
proceeding.

Set up the repository and install the packages:

```bash
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

For **32-bit** systems, follow the
[Raspberry Pi OS installation instructions](https://docs.docker.com/engine/install/raspberry-pi-os/)
instead, including their architecture and support limitations. Docker's
official packages no longer support ARMv6 devices.

Verify the installation:

```bash
sudo systemctl status docker
sudo docker compose version
sudo docker run --rm hello-world
```

The commands below use `sudo`. Membership in the `docker` group provides
root-level privileges; see Docker's
[post-installation guide](https://docs.docker.com/engine/install/linux-postinstall/)
before enabling it.

## Example: Pi-hole with Docker Compose

First, follow the [Pi-hole example prerequisites](../readme.md#pi-hole-example-prerequisites).
The commands below assume you are in the repository root.

Start the [Compose configuration](compose.yaml):

```bash
sudo docker compose -f compose/compose.yaml up -d
sudo docker compose -f compose/compose.yaml ps
sudo docker compose -f compose/compose.yaml logs pihole
```

The configuration publishes DNS on TCP/UDP port 53 and the web interface at
`http://<pi-ip>:8080/admin`. It stores `/etc/pihole` in a Docker named volume
that survives container recreation. It uses bridge networking and does not
configure Pi-hole as a DHCP or NTP server. See the
[Pi-hole Docker documentation](https://docs.pi-hole.net/docker/) for those
optional configurations and timezone settings.

Set a strong web password interactively:

```bash
sudo docker compose -f compose/compose.yaml exec pihole pihole setpassword
```

Pi-hole may generate an initial password and print it in the container logs;
restrict access to those logs. The Compose file uses the `latest` image tag:
review Pi-hole's release notes before updating. To update the image and recreate
the container while keeping the named volume:

```bash
sudo docker compose -f compose/compose.yaml pull
sudo docker compose -f compose/compose.yaml up -d
```

Finally, [verify Pi-hole DNS](../readme.md#verify-pi-hole-dns).
