# FastFarm Images

Declarative netboot OS image recipes for [FastFarm](https://github.com/svyourmom/FastFarm), following the [FastFarm Custom Images Contract](https://github.com/svyourmom/FastFarm/blob/main/docs/CUSTOM_IMAGES.md).

Recipes are organized into top-level architecture directories (`x86_64/` and `arm64/`), each containing self-contained `<name>/image.yaml` + `Containerfile` pairs ready for local builds in FastFarm.

## Connecting This Repository in FastFarm

1. Open the FastFarm Web UI → **Images** (`/images`).
2. Under **Connected Git Repositories**, click **+ Connect Git Repo**.
3. Enter `https://github.com/svyourmom/fastfarm-images` (branch `main`) and click **Connect**, then **Sync All**.
4. FastFarm recursively discovers every `<arch>/<name>/image.yaml` manifest and registers all image definitions lazily as `pending` without building every recipe up front. Pinning an image to a node, assigning it to a cluster, or clicking **Build** on the **Images** page queues its build on demand (one at a time in FIFO order).

All recipes ship the unified `fastfarm-ready` agent (`/usr/local/bin/fastfarm-ready`), providing boot-ready callbacks, 30 s heartbeats, SSH public-key injection, Time Management clock telemetry / boot-time NTP (`ntpd -n -q -p`, with BusyBox & HTTP relay `server_time_ms` fallback) / timezone & opt-in RTC sync, live Kubernetes `k8s_node` / `k8s_ready` reporting (on `#k8s` recipes), a one-time `/dev/tty0` **FastFarm Online** console banner (suppressed on `doom`), and one-shot in-band OS reboot (`systemctl reboot` on systemd images; `reboot -f` on Alpine images).

## Included Images

### `x86_64/`

| Directory | Name | Arch | Required Tags | Description |
| :--- | :--- | :--- | :--- | :--- |
| `x86_64/alpine-compute/` | `alpine-compute-x86_64` | `x86_64` | `#compute` | Minimal Alpine 3.20 netboot compute image with `python3`, `htop`, `iperf3`, SSH, and `fastfarm-ready`. Add manual tag `#compute` to a node (or pin it) in Node Inventory to boot it. |
| `x86_64/ubuntu-24.04/` | `ubuntu-24.04-x86_64` | `x86_64` | `#ubuntu` | Full Ubuntu 24.04 LTS netboot image (`linux-image-generic` + real `systemd` PID 1, `systemd-networkd` DHCP, `openssh-server`, `fastfarm-ready.service`, and custom `busybox-static` netboot initramfs). Add manual tag `#ubuntu` (or pin it) in Node Inventory. |
| `x86_64/doom/` | `doom-x86_64` | `x86_64` | `#doom` | Showcase Alpine 3.20 netboot image running `fbDOOM` + Freedoom Phase 1 (`freedoom1.wad`) directly on `/dev/fb0` (UEFI `efifb` / VGA framebuffer — no X11/GPU drivers required) alongside SSH and `fastfarm-ready`. Add manual tag `#doom` (or pin it) and open the VM VNC console or attach a monitor + keyboard. |
| `x86_64/k8s/` | `k8s-x86_64` | `x86_64` | `#k8s` | Kubernetes (k3s `v1.37.3+k3s1`, SHA-256 verified) netboot node image with `k8s-agent` (control-plane nodes also run the GPU add-on manifest reconciler), `fastfarm-ready`, `iptables`, `socat`, and SSH. Select this image when creating a cluster on the **Clustering** page (required — the built-in `default` image does not include `k3s` or `k8s-agent`). |
| `x86_64/k8s-nvidia/` | `k8s-nvidia-x86_64` | `x86_64` | `#k8s`, `#nvidia` | Ubuntu 24.04 + k3s + NVIDIA GPU netboot image: prebuilt NVIDIA 580 open kernel modules (zero runtime DKMS) + `nvidia-smi` + `nvidia-container-toolkit`, custom `busybox-static` initramfs, systemd PID 1, SSH, `k8s-agent`. Its kernel args set `FF_K3S_DEFAULT_RUNTIME=nvidia` for startup-time runtime detection. Tag GPU nodes `#nvidia` (priority 10 beats the CPU `k8s-x86_64` image) or pin this image per node. |
| `x86_64/k8s-nvdriver/` | `k8s-nvdriver-x86_64` | `x86_64` | `#k8s`, `#nvdriver` | Ubuntu 24.04 + k3s + open-source clean-room Rust NVIDIA kernel driver ([`nvdriver`](https://github.com/nvdriver/nvdriver), `nvidia_rs.ko` built from source against the single HWE kernel in a multi-stage build, zero runtime DKMS) + `580.178.04` GSP firmware + stock NVIDIA 580 userspace (`libcuda`, `nvidia-smi`) + `nvidia-container-toolkit` + `nvdriver-devnodes.service` (device bind-mounts & CDI patching before `k8s-agent`). Tag GPU nodes `#nvdriver` or pin/override this image per node. |
| `x86_64/k8s-rocm/` | `k8s-rocm-x86_64` | `x86_64` | `#k8s`, `#amd` | Ubuntu 24.04 + k3s + AMD ROCm GPU netboot image: in-kernel `amdgpu` + KFD (`/dev/kfd`, `/dev/dri/renderD*` created by udev), AMD-only trimmed firmware, custom `busybox-static` initramfs, systemd PID 1, SSH, `k8s-agent`. Tag GPU nodes `#amd` or pin this image per node. |

### `arm64/`

| Directory | Name | Arch | Required Tags | Description |
| :--- | :--- | :--- | :--- | :--- |
| `arm64/alpine-compute/` | `alpine-compute-arm64` | `arm64` | `#compute` | Minimal Alpine 3.20 netboot compute image for `arm64` (`console=tty0 console=ttyAMA0,115200`) with `python3`, `htop`, `iperf3`, SSH, and `fastfarm-ready`. |
| `arm64/ubuntu-24.04/` | `ubuntu-24.04-arm64` | `arm64` | `#ubuntu` | Full Ubuntu 24.04 LTS netboot image for `arm64` (`linux-image-generic` + real `systemd` PID 1, `console=tty0 console=ttyAMA0,115200`, `openssh-server`, `fastfarm-ready.service`, and custom `busybox-static` netboot initramfs). |

## GPU k3s Prerequisites (`x86_64/k8s-nvidia/`, `x86_64/k8s-nvdriver/`, `x86_64/k8s-rocm/`)

- **Cluster layout**: run the control plane on the CPU `x86_64/k8s/` image (any `#k8s` control plane reconciles the GPU add-on manifests — the GPU images are for workers) and boot GPU workers with `k8s-nvidia-x86_64`, `k8s-nvdriver-x86_64`, or `k8s-rocm-x86_64`. Enable the add-on in FastFarm → **Clustering** (GPU operators); the control plane writes the HelmChart manifests to `/var/lib/rancher/k3s/server/manifests/fastfarm-addons.yaml` automatically. NVIDIA `preinstalled` mode disables the toolkit daemonset: `k8s-nvidia-x86_64` and `k8s-nvdriver-x86_64` bake `nvidia-container-toolkit` and set `FF_K3S_DEFAULT_RUNTIME=nvidia`, so k3s configures the runtime at startup without a containerd reload.
- **NVIDIA `nvdriver` (`x86_64/k8s-nvdriver/`)**: experimental alternative to `k8s-nvidia-x86_64` using the clean-room Rust `nvidia_rs.ko` kernel module (`nvdriver/nvdriver`, pinned commit) with unmodified NVIDIA 580 userspace and SHA-256-verified `580.178.04` GSP firmware. Tagged `#k8s`, `#nvdriver` (without `#nvidia`) so it does not override `k8s-nvidia-x86_64` on existing `#nvidia` nodes; select it explicitly by pinning the image, setting a per-node cluster override, or tagging a node `#nvdriver`. At boot, `nvdriver-devnodes.service` creates `/dev/nvidia*` bind mounts and generates/patches `/var/run/cdi/nvidia.yaml` before `k8s-agent.service` starts (and exits cleanly on CPU-only nodes).
- **NVIDIA GPU generation**: the default `580-open` driver flavor (open kernel modules) requires **Turing (RTX 20xx / T4) or newer** — Ampere, Ada, Hopper, Blackwell. For **Pascal / Volta** (GTX 10xx, V100) build with the proprietary flavor: `docker build --build-arg FF_NVIDIA_FLAVOR=580 -f x86_64/k8s-nvidia/Containerfile .`
- **AMD ROCm**: the image ships the in-kernel `amdgpu` driver + KFD and the GPU firmware only; the ROCm userspace (libraries, `rocminfo`, …) is provided by the AMD GPU operator's pods, so worker images stay lean. Supported GPUs are those ROCm supports (CDNA + RDNA; check the operator's support matrix).
- **Resources**: GPU workers need at least **4 GB RAM** (k3s + kubelet + the GPU operator's pods) — the NVIDIA/AMD operators schedule several helper pods per node.
- **Airgapped builds**: override the k3s download base with `--build-arg FF_K3S_MIRROR=<internal-mirror>` (same `<mirror>/<version>/k3s` layout as GitHub releases); point the apt sources at your internal Ubuntu mirror as usual. The NVIDIA recipe also needs access to `https://nvidia.github.io/libnvidia-container/stable/deb/amd64` (flat repository) while building the toolkit; mirror that repository for an airgapped build. Both GPU images also require `curl` at runtime for the add-on reconciler — it is baked in.
- **Kernel pinning**: both recipes install `linux-image-generic-hwe-24.04` and assert exactly one kernel at build time; the NVIDIA module packages (`linux-modules-nvidia-580*`) are prebuilt against that HWE kernel, so there is **no DKMS compilation at boot**.
