# Icarus

Icarus is an OVH VPS that runs Fedora IoT. It is the public ingress for the home network. It runs doco-cd, CrowdSec, caddy-l4 and Gatus from `docker/icarus/`, and a WireGuard tunnel (public edge) to home.

OVH does not offer Fedora IoT. You install Fedora from the OVH list, and `convert.yaml` replaces it with the Fedora IoT bootc image.

## Files

- `convert.yaml`: one-time conversion of a fresh Fedora install to Fedora IoT.
- `playbook.yaml`: all host configuration. You can run it again at any time.
- `templates/`: configuration files and systemd units that the playbook installs.

## Reinstall

Warning: a reinstall deletes the disk. Icarus is the public ingress, so all public services stop until step 6 is complete.

The reinstall loses the Gatus uptime history. Caddy requests new certificates, and CrowdSec builds a new local database.

1. In the OVH panel, reinstall the VPS with the newest Fedora release and your SSH key.
2. On your workstation, remove the old Icarus host keys from `~/.ssh/known_hosts`. OVH marks the password of the `fedora` user as expired, and Ansible cannot answer the password change prompt. Log in once with `ssh fedora@<ip>`, enter the password from the OVH email or panel, and set a new one. The conversion removes this user.

   If the prompt comes back after a successful change, your SSH client reuses a shared connection (`ControlMaster`) that still requires the change. Close it with `ssh -O exit fedora@<ip>` and log in again.
3. Convert the host to Fedora IoT. The playbook connects as the OVH user `fedora` on port 22.

   ```sh
   ansible-playbook -i <ip>, ansible/icarus/convert.yaml
   ```

4. Remove the Icarus host keys from `~/.ssh/known_hosts` again. Fedora IoT generates new host keys.

   The conversion does not format the disk, so the old system stays on it (about 2 GB). The OVH image uses btrfs with the subvolumes `boot`, `root`, `home` and `var`. Fedora IoT uses only `boot`, and `ostree` and `.bootc-aleph.json` inside `root`. To remove the rest, run as root on Icarus:

   ```sh
   mkdir -p /run/btrfs-top
   mount -o subvolid=5 /dev/sda3 /run/btrfs-top
   ls -A /run/btrfs-top /run/btrfs-top/root
   ```

   Warning: the next commands delete files. Make sure that the names match the `ls` output. If you remove `boot`, `ostree` or `.bootc-aleph.json`, the VPS does not boot.

   ```sh
   cd /run/btrfs-top/root
   rm -rf -- afs bin config.partids dev etc home lib lib64 media mnt opt proc root run sbin srv sys tmp usr var
   rm -rf -- /run/btrfs-top/var /run/btrfs-top/home
   cd / && umount /run/btrfs-top && rmdir /run/btrfs-top
   ```
5. Run the bootstrap part of the playbook as root on port 22. This creates the `bjw-s` user, layers the packages, reboots once, and moves sshd to port 22222.

   ```sh
   ansible-playbook -i <ip>, ansible/icarus/playbook.yaml -e ansible_user=root -e ansible_port=22 --tags users,packages,firewall,ssh
   ```

6. Run the full playbook. It connects as `bjw-s` on port 22222.

   ```sh
   ansible-playbook -i <ip>, ansible/icarus/playbook.yaml
   ```

## Design notes

- sshd listens on port 22222. Port 22 is unused: caddy-l4 used to forward it to the cluster SSH service, and that route was removed when Forgejo moved to the internal gateway. The port is set in `/etc/ssh/sshd_config.d/10-icarus.conf`. Image updates do not change files in `/etc`.
- `/usr`, `/opt` and `/usr/local` come from the image and are read-only. Host files that Ansible writes go to `/etc` or `/var`: doco-cd uses `/var/opt/doco-cd`, and geo-block uses `/var/opt/geo-block`.
- Icarus does not use IPv6. OVH assigns an IPv6 address and publishes it in DNS for the VPS name, but the playbook sets `ipv6.method disabled` on the `ens3` connection, so the host does not answer on IPv6.
- Docker comes from the Fedora `moby-engine` package. A systemd drop-in starts dockerd without `--selinux-enabled`, because CrowdSec reads `/var/log` and the journal through bind mounts.
- The CrowdSec firewall bouncer runs as a container from `docker/icarus/02-crowdsec-bouncer`, with host networking and `NET_ADMIN`. The image `ghcr.io/bjw-s-labs/crowdsec-firewall-bouncer` comes from the container-images repository, because CrowdSec publishes no image and no rpm packages for Fedora 42 or later. Renovate updates it, and doco-cd deploys it. The playbook only registers the bouncer key with CrowdSec and loads the ipset kernel modules.
- A systemd timer refreshes the GeoIP country blocks at boot and every Sunday.
- OS updates are automatic. rpm-ostreed downloads and stages updates daily (`AutomaticUpdatePolicy=stage`). `update-reboot.timer` reboots into a staged update every Sunday at about 04:00, and greenboot rolls back a deployment that fails its health checks. `bootc upgrade` does not work here, because the host has layered packages.
- Icarus boots through BIOS GRUB. The OVH disk also has an empty EFI partition. bootupd only updates BIOS GRUB when it can also take over that partition, so the playbook mounts it at `/boot/efi` and creates an empty `EFI` directory.
- To go to a new Fedora release, run `sudo rpm-ostree rebase ostree-unverified-registry:quay.io/fedora/fedora-iot:<release>` and reboot. Also update `bootc_image` in `convert.yaml`.
