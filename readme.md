# Intel Arc Pro B70 + Beelink GTi13 Ultra + EX Pro Dock on Debian Trixie

A bring-up log for getting a brand-new Intel Arc Pro B70 (Battlemage G31, BMG-G31, device ID `8086:e223`) working on a Beelink GTi13 Ultra mini-PC via the EX Pro Docking Station, running Debian 13 Trixie.

**TL;DR**: It works. The hardest bug was a misleading PCIe diagnostic — see [The big red herring](#5-the-big-red-herring-pcie-link-state) below if `lspci` tells you the link is stuck at Gen1 x1. It probably isn't.

## Hardware

- **Mini-PC**: Beelink GTi13 Ultra (Intel Core i9-13900HK)
- **BIOS**: GTiT104 (latest as of writing: GTiT106; nothing relevant in newer revisions)
- **Dock**: Beelink EX Pro Docking Station (PCIe 5.0 x8 with dual signal-enhancement chips, 600W PSU)
- **GPU**: Intel Arc Pro B70 (32GB GDDR6, Battlemage G31, device ID `8086:e223`)
- **Power**: Single 8-pin PCIe from the dock to the card (the B70's reference design only has one connector)

## Software

- **OS**: Debian 13 Trixie
- **Kernel**: 6.19.13+deb13-amd64 (from `trixie-backports`)

Stock Trixie kernel 6.12 doesn't work — the in-tree `xe` driver in 6.12 only knows BMG-G21 device IDs (e202, e20b–e20d, e212). BMG-G31 (e220–e223) requires a newer kernel.

## The bring-up problems and fixes, in order

### 1. `pci=nomsi` GRUB flag silently breaks the xe driver

After installing the backports kernel and confirming firmware blobs (`bmg_guc_70.bin`, `bmg_huc.bin`, `i915/bmg_dmc.bin`) were present, `dmesg` showed:

```
xe 0000:03:00.0: [drm] Found battlemage (device ID e223) discrete display version 14.01 stepping C0
xe 0000:03:00.0: [drm] *ERROR* Failed to allocate IRQ vectors: -22
xe 0000:03:00.0: probe with driver xe failed with error -22
```

The `xe` driver requires MSI/MSI-X. Debian's installer had added `pci=nomsi` to `GRUB_CMDLINE_LINUX_DEFAULT` (probably to work around some old hardware quirk on this mini-PC). Removing it fixes binding:

```bash
sudo sed -i 's/quiet pci=nomsi/quiet/' /etc/default/grub
sudo update-grub
sudo reboot
```

### 2. Backports kernel for BMG-G31 device IDs

```bash
# Add backports if not already enabled
echo "deb http://deb.debian.org/debian trixie-backports main contrib non-free non-free-firmware" | \
  sudo tee /etc/apt/sources.list.d/backports.list
sudo apt update
sudo apt install -t trixie-backports linux-image-amd64 firmware-linux
sudo reboot
```

After both fixes:

```
$ ls /dev/dri/
by-path  card0  card1  renderD128  renderD129

$ lspci -k -s 03:00.0
03:00.0 VGA compatible controller: Intel Corporation Battlemage G31 [Arc Pro B70]
        Kernel driver in use: xe
        Kernel modules: xe
```

### 3. Compute runtime (OpenCL / Level Zero) for Battlemage on Debian

Trixie's stock repos don't have a Battlemage-aware Intel compute runtime. Pin from `sid` (unstable):

```bash
echo "deb http://deb.debian.org/debian sid main non-free non-free-firmware" | \
  sudo tee /etc/apt/sources.list.d/sid.list

sudo tee /etc/apt/preferences.d/sid-pinning <<EOF
Package: *
Pin: release a=unstable
Pin-Priority: 100
EOF

sudo apt update
sudo apt install -t unstable intel-opencl-icd libze-intel-gpu1 libze1 clinfo

# Add user to render group for /dev/dri/renderD* access
sudo usermod -aG render $USER
# Log out and back in, or:
newgrp render

# Verify
clinfo -l
```

Expected output:

```
Platform #0: Intel(R) OpenCL Graphics
 `-- Device #0: Intel(R) Graphics [0xe223]    # the B70
Platform #1: Intel(R) OpenCL Graphics
 `-- Device #0: Intel(R) Iris(R) Xe Graphics  # iGPU
```

### 4. PyTorch with Intel XPU support

```bash
python3 -m venv ~/xpu-bench
source ~/xpu-bench/bin/activate
pip install torch --index-url https://download.pytorch.org/whl/xpu
```

### 5. The big red herring: PCIe link state

`lspci -vv` reports the B70 link as Gen1 x1:

```
$ sudo lspci -vv -s 03:00.0 | grep -E "LnkSta:|LnkCap:"
LnkCap: Port #0, Speed 2.5GT/s, Width x1, ASPM L0s L1
LnkSta: Speed 2.5GT/s, Width x1
```

The dock switch's downstream ports also report Gen1 x1 in their LnkCap registers. Sysfs agrees:

```
$ cat /sys/bus/pci/devices/0000:02:01.0/current_link_speed
2.5 GT/s PCIe
$ cat /sys/bus/pci/devices/0000:02:01.0/current_link_width
1
$ cat /sys/class/drm/card1/device/current_link_speed
Unknown
$ cat /sys/class/drm/card1/device/current_link_width
0
```

This is **wrong** — but consistently wrong across multiple kernel-side readouts. It nearly led to an RMA of a perfectly functional dock.

**Actual measured bandwidth:**

```python
import torch, time
size_gb = 5
n = (size_gb * 1024**3) // 4
host = torch.empty(n, dtype=torch.float32).pin_memory()
host.fill_(0.5)
torch.xpu.synchronize()
t0 = time.perf_counter()
dev = host.to("xpu", non_blocking=False)
torch.xpu.synchronize()
print(f"{size_gb / (time.perf_counter() - t0):.2f} GB/s")
```

Result: **5.07 GB/s**, with `nvtop` reporting `PCIe GEN 3@ 8x`. That's healthy Gen3 x8 territory, ~95% of theoretical practical bandwidth at that link rate.

**The lesson**: The PCIe switch in the EX Pro dock has buggy capability registers in config space, but the actual PHY trains correctly. Tools that read the GPU's view of its link state (`nvtop`, level-zero queries) tell the truth. Tools that read PCIe config space metadata (`lspci`, sysfs `current_link_*`) report the broken capability values and are misleading.

**If you see Gen1 x1 in `lspci`**: actually measure bandwidth with a real workload before believing it.

### 6. NetworkManager-wait-online adds 12s to every boot

```bash
sudo systemctl disable NetworkManager-wait-online.service
```

`systemd-analyze blame` originally showed 12s on this unit, blocking `network-online.target` and therefore `multi-user.target`. Disabling it shaves the wait without breaking anything that actually needs network.

### 7. Intel i226 NIC link flakiness

The GTi13 has dual Intel i226 2.5GbE NICs. Known to be quirky on Linux — specifically, the link sometimes fails to come up after a kernel/firmware change, then mysteriously fixes itself minutes later. Workarounds if it persists:

```bash
# Disable Energy Efficient Ethernet
sudo ethtool --set-eee enp93s0 eee off

# Or force fixed 1G to sidestep 2.5G negotiation entirely
sudo ethtool -s enp93s0 speed 1000 duplex full autoneg on
```

The "blink on plug-in then dies" symptom and the "exceeded 2s" `igc` watchdog message in dmesg both point at this. In our case the link came up on its own after a few minutes and has been stable since.

## Verification commands

```bash
# Kernel
uname -r                       # 6.19.13+deb13-amd64

# Driver bound
lspci -k -s 03:00.0            # Kernel driver in use: xe

# DRM nodes present
ls /dev/dri/                   # card0 + card1, renderD128 + renderD129

# Compute runtime sees the card
clinfo -l                      # both platforms listed

# Actual bandwidth (the only PCIe link metric you should trust)
# (run the bench script above)

# Live monitoring
nvtop                          # shows real link state and live VRAM/GPU/temp
```

## Performance summary

- **PCIe link**: actually Gen3 x8 (~7 GB/s practical), reports as Gen1 x1 in config space
- **VRAM**: 32 GB GDDR6, fully accessible
- **Idle temps**: ~46-52°C, fan ~770 RPM, ~44W power draw
- **Model load (5GB pinned host → device)**: ~1 second, extrapolating to ~6s for a full 32GB load
- **For LLM inference**: link bandwidth is not the bottleneck once weights are in VRAM

## What didn't help

- Cold power-cycling the dock with full capacitor drain
- Reseating the GPU
- BIOS PCIe slot speed → Gen3 (the BIOS path Beelink support recommends for similar issues)
- Any combination of BIOS toggles in PCH-IO Configuration

These are the right things to try if you genuinely have a bad link. They didn't help here because the link was fine — only the reporting was broken.

## Open issues

- `current_link_speed` / `current_link_width` from `/sys/class/drm/card1/device/` returns `Unknown` / `0` / `255` — the xe driver's PCIe link state introspection isn't fully wired up for BMG-G31 yet
- LnkCap on the dock switch's downstream ports advertises `2.5GT/s x1`, which is incorrect

Filing kernel bug reports for these is on the to-do list.

## License

MIT