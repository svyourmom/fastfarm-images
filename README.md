# FastFarm Images

Declarative netboot OS image recipes for [FastFarm](https://github.com/svyourmom/FastFarm), following the [FastFarm Custom Images Contract](https://github.com/svyourmom/FastFarm/blob/main/docs/CUSTOM_IMAGES.md).

Recipes are organized into top-level architecture directories (`x86_64/` and `arm64/`), each containing self-contained `<name>/image.yaml` + `Containerfile` pairs ready for local builds in FastFarm.

## Connecting This Repository in FastFarm

1. Open the FastFarm Web UI → **Images** (`/images`).
2. Under **Connected Git Repositories**, click **+ Connect Git Repo**.
3. Enter `https://github.com/svyourmom/fastfarm-images` (branch `main`) and click **Connect**, then **Sync All**.
4. FastFarm recursively discovers every `<arch>/<name>/image.yaml` manifest, registers all image definitions, and automatically builds the `Containerfile` recipes matching your FastFarm host's architecture (`x86_64` or `arm64`), leaving foreign-arch `Containerfile` recipes `pending` instead of failing them.

## Included Images

### `x86_64/`

| Directory | Name | Arch | Required Tags | Description |
| :--- | :--- | :--- | :--- | :--- |
| `x86_64/alpine-compute/` | `alpine-compute-x86_64` | `x86_64` | `#compute` | Minimal Alpine 3.20 netboot compute image with `python3`, `htop`, `iperf3`, SSH, and `fastfarm-ready`. Add manual tag `#compute` to a node (or pin it) in Node Inventory to boot it. |
| `x86_64/ubuntu-24.04/` | `ubuntu-24.04-x86_64` | `x86_64` | `#ubuntu` | Full Ubuntu 24.04 LTS netboot image (`linux-image-generic` + real `systemd` PID 1, `systemd-networkd` DHCP, `openssh-server`, `fastfarm-ready.service`, and custom `busybox-static` netboot initramfs). Add manual tag `#ubuntu` (or pin it) in Node Inventory. |
| `x86_64/doom/` | `doom-x86_64` | `x86_64` | `#doom` | Showcase Alpine 3.20 netboot image running `fbDOOM` + Freedoom Phase 1 (`freedoom1.wad`) directly on `/dev/fb0` (UEFI `efifb` / VGA framebuffer — no X11/GPU drivers required) alongside SSH and `fastfarm-ready`. Add manual tag `#doom` (or pin it) and open the VM VNC console or attach a monitor + keyboard. |

### `arm64/`

| Directory | Name | Arch | Required Tags | Description |
| :--- | :--- | :--- | :--- | :--- |
| `arm64/alpine-compute/` | `alpine-compute-arm64` | `arm64` | `#compute` | Minimal Alpine 3.20 netboot compute image for `arm64` (`console=tty0 console=ttyAMA0,115200`) with `python3`, `htop`, `iperf3`, SSH, and `fastfarm-ready`. |
| `arm64/ubuntu-24.04/` | `ubuntu-24.04-arm64` | `arm64` | `#ubuntu` | Full Ubuntu 24.04 LTS netboot image for `arm64` (`linux-image-generic` + real `systemd` PID 1, `console=tty0 console=ttyAMA0,115200`, `openssh-server`, `fastfarm-ready.service`, and custom `busybox-static` netboot initramfs). |
