# k3s on Raspberry Pi

First, [prepare the Raspberry Pi](readme.md#prepare-the-raspberry-pi).

## Install k3s

Follow the [Raspberry Pi prerequisites](https://docs.k3s.io/advanced#raspberry-pi)
and the [k3s quick start](https://docs.k3s.io/quick-start). If you need to
change the kernel command line to enable memory cgroups, reboot before
installing k3s.

Install k3s:

```bash
curl -sfL https://get.k3s.io | sh -s - --write-kubeconfig-mode 644
```

This kubeconfig mode allows local users to read cluster credentials. Restrict
access on shared systems. k3s uses containerd by default; Docker is not needed
for this option.

Verify the node, or inspect the service logs if it does not start:

```bash
kubectl get nodes
sudo journalctl -u k3s.service
```

## Example: Pi-hole on k3s

First, follow the [Pi-hole example prerequisites](readme.md#pi-hole-example-prerequisites).
The commands below assume you are in the repository root.

The [k3s deployment](pihole/deployment.yaml) is intended for a single-node
cluster. Before applying it:

1. Set the persistent volume's `kubernetes.io/hostname` value to the node name
   shown by `kubectl get nodes` (the default is `raspberrypi`).
2. Create the local data directory on that node:

   ```bash
   sudo mkdir -p /srv/pihole
   sudo chown -R 1000:1000 /srv/pihole
   ```

Apply the manifest and check the deployment:

```bash
kubectl apply -f pihole/deployment.yaml
kubectl rollout status deployment/pihole -n pihole
```

The pod uses host networking: DNS listens on the Pi's port 53 and the web
interface is available at `http://<pi-ip>:8080/admin`. The manifest also
defines a NodePort at `http://<pi-ip>:30080/admin`.

Set a strong web password interactively:

```bash
kubectl exec -n pihole -it deployment/pihole -- pihole setpassword
```

The image may generate an initial password and write it to the container logs;
restrict access to those logs. Existing installations using the old
`WEBPASSWORD` environment variable should set a strong password after applying
the updated manifest and verify their login.

Finally, [verify Pi-hole DNS](readme.md#verify-pi-hole-dns).
