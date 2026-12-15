# FastFarm Images

Declarative netboot OS image recipes for [FastFarm](https://github.com/svyourmom/FastFarm), following the [FastFarm Custom Images Contract](https://github.com/svyourmom/FastFarm/blob/main/docs/CUSTOM_IMAGES.md).

## Connecting This Repository in FastFarm

1. Open the FastFarm Web UI → **Images** (`/images`).
2. Under **Connected Git Repositories**, click **+ Connect Git Repo**.
3. Enter `https://github.com/svyourmom/fastfarm-images` (branch `main`) and click **Connect**, then **Sync All**.
4. FastFarm recursively discovers each `<dir>/image.yaml` manifest, imports the image definition, and builds bootable `vmlinuz`, `initrd.img`, and `rootfs.squashfs` artifacts.

## Included Images

| Directory | Name | Arch | Required Tags | Description |
| :--- | :--- | :--- | :--- | :--- |
| `alpine-compute/` | `alpine-compute` | `x86_64` | `#compute` | Minimal Alpine 3.20 netboot compute image with `python3`, `htop`, `iperf3`, SSH, and `fastfarm-ready`. Add manual tag `#compute` to a node (or pin it) in Node Inventory to boot it. |
| `ubuntu-24.04/` | `ubuntu-24.04` | `x86_64` | `#ubuntu` | Full Ubuntu 24.04 LTS netboot image (`linux-image-generic` + real `systemd` PID 1, `systemd-networkd` DHCP, `openssh-server`, `fastfarm-ready.service`, and custom `busybox-static` netboot initramfs). Add manual tag `#ubuntu` (or pin `ubuntu-24.04`) in Node Inventory. |
| `doom/` | `doom` | `x86_64` | `#doom` | Showcase Alpine 3.20 netboot image running `fbDOOM` + Freedoom Phase 1 (`freedoom1.wad`) directly on `/dev/fb0` (UEFI `efifb` / VGA framebuffer — no X11/GPU drivers required) alongside SSH and `fastfarm-ready`. Add manual tag `#doom` (or pin `doom`) and open the VM VNC console or attach a monitor + keyboard. |
