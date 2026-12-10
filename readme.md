# Raspberry Pi container workloads

This guide describes two ways to prepare a Raspberry Pi to run container
workloads:

- [k3s](k3s/readme.md): install a lightweight Kubernetes distribution and run Pi-hole.
- [Docker Compose](compose/readme.md): install a single-host container setup
  and run Pi-hole.

## Which approach should I choose?

- **Docker Compose** is a good starting point for a single Pi running a few
  services. It is simpler to operate and generally has less overhead, making
  it a better fit for an older Pi with limited memory. Check that the OS, CPU
  architecture and container images are supported; not every older Pi is
  supported by current Docker packages.
- **k3s** is useful if you want to learn Kubernetes, use its deployment and
  service features, or manage workloads across multiple nodes. It has more
  operational and resource overhead. A single-node installation is also
  possible, but it does not provide high availability. The
  [k3s requirements](https://docs.k3s.io/installation/requirements) list
  2 CPU cores and 2 GB RAM as the server minimum, excluding workloads.

Choose based on your hardware, workload and whether you need Kubernetes.

## Prepare the Raspberry Pi

Install Raspberry Pi OS on an SD card using Raspberry Pi Imager. See the
[Raspberry Pi setup guide](https://www.tomshardware.com/how-to/set-up-raspberry-pi).
Enable SSH and connect to the Pi:

```bash
ssh <username>@<pi-ip>
```

Check the operating system and architecture:

```bash
cat /etc/os-release
dpkg --print-architecture
```

Give the Pi a stable LAN IP address, preferably by reserving its DHCP lease in
your router. With a reservation, the Pi continues to use DHCP and the router
assigns it the same address; no static configuration on the Pi is needed. Use
that address in the examples below.

### Optional: static address using dhcpcd

Skip this section if you have configured a DHCP reservation. If a reservation
is not available, you can configure a static address on the Pi instead. The
following instructions apply only if your installation uses `dhcpcd` rather
than NetworkManager to manage the network. Add these settings to
`/etc/dhcpcd.conf`:

```text
hostname raspberrypi

interface eth0
static ip_address=<pi-ip>/24
static routers=<router-ip>
static domain_name_servers=<router-ip> 8.8.8.8
```

Adjust the interface and subnet to your network. Choose an address outside the
router's DHCP allocation pool, and do not run two network managers on the same
interface. If necessary, install `dhcpcd5`, enable `dhcpcd` and reboot:

```bash
sudo apt update
sudo apt install dhcpcd5
sudo systemctl enable --now dhcpcd
sudo reboot
```

Once the Pi is prepared, follow either the [k3s guide](k3s/readme.md) or the
[Docker Compose guide](compose/readme.md).

## Pi-hole example prerequisites

Each platform guide includes an example of running Pi-hole. Choose one: both
configurations need TCP and UDP port 53 and web port 8080 on the Pi, so they
cannot run together as written. They use separate storage; switching does not
automatically migrate Pi-hole settings.

Make sure those ports are available on the Pi; for example, inspect listeners
with `sudo ss -lntup`. Do not expose the DNS service to the public internet.
Obtain this repository on the Pi, then run the example commands from its root:

```bash
git clone https://github.com/fgheysels/pi_containerworkloads.git
cd pi_containerworkloads
```

## Verify Pi-hole DNS

After deploying Pi-hole, query it directly from another device on the LAN:

```bash
nslookup example.com <pi-ip>
```

The response should identify the Pi's address as the DNS server and return an
answer. To use Pi-hole normally, configure your router's DHCP settings or
individual clients to use the Pi's LAN IP as their DNS server, then renew the
clients' DHCP leases. Check any IPv6 DNS settings as well: clients using a
different DNS server may bypass Pi-hole.
