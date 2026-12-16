---
title: GMSL Camera Guide
outline: deep
---

# GMSL Camera Guide

This guide explains how to deploy the GMSL camera driver, install runtime dependencies, and launch live camera preview on carrier boards equipped with the **MAX96724** 4-channel GMSL2 deserializer adapter board (such as the [C2402](/en/c2402/c2402)).

::: danger Hardware Connection Safety Warning
The GMSL2 adapter board and Mini-FAKRA coaxial ports carry **PoC (Power over Coax)** voltage. **Always power off the carrier board completely before installing the adapter board, tightening the mounting screws, or connecting/disconnecting coaxial camera cables. Never hot-plug** while powered on, as voltage surges can damage the PoC filter circuitry, the MAX96724 deserializer, or the camera serializer.
:::

## 1. Check System Version and Obtain the Driver

GMSL camera drivers are strictly matched to the **Jetson module type (Orin Nano / Orin NX)**, the **JetPack (L4T kernel) version**, and the specific **GMSL camera model (serializer + image sensor)**.

First, check your active L4T, kernel, and JetPack versions in a **Jetson terminal**:

```bash
cat /etc/nv_tegra_release
uname -r
sudo apt-cache show nvidia-jetpack
```

### Direct Prebuilt Driver Downloads (MAX96724 + SenYun SG8 AR0820 5300 GMSL2)

Prebuilt driver packages for the **MAX96724 deserializer board (v4.0.01) + SenYun SG8 AR0820 (5300) GMSL2** camera are available below (for other JetPack versions or GMSL camera sensors, contact customer support):

| Target JetPack Release | Target Kernel | Download | Notes |
| --- | --- | --- | --- |
| **JetPack 6.2.3** (L4T `R36.5.2`) | `5.15.199-tegra` | [⬇ JP 6.2.3 Driver (.tar.gz)](https://www.linkzeelabs.com/wiki-new/downloads/drivers/gmsl2/jetson_jetpack6.2.3_r36.5.2_kytechDeserializer4.0.01_SenYun_SG8_AR0820_5300_GMSL2_20261209.tar.gz) | Prebuilt kernel modules + DTBO + `install.sh` automated installer |
| **JetPack 7.2.1** (L4T `R39.2.1`) | `6.8.12-1021-tegra` | [⬇ JP 7.2.1 Driver (.tar.gz)](https://www.linkzeelabs.com/wiki-new/downloads/drivers/gmsl2/jetson_jetpack7.2.1_r39.2.1_kytechDeserializer4.0.01_SenYun_SG8_AR0820_5300_GMSL2_20261209.tar.gz) | Prebuilt kernel modules + DTBO + `src/` source fallback (auto-compiles on minor kernel mismatch; supports `--no-reboot`) |

## 2. Install Runtime Dependencies

The camera preview utility requires NVIDIA OpenCV and DeepStream runtime libraries. Run the following commands in a **Jetson terminal** (replace `6.x` with the DeepStream version corresponding to your JetPack release, such as `deepstream-6.3` or `deepstream-7.0`):

```bash
sudo apt update
sudo apt install -y nvidia-opencv
sudo apt install -y deepstream-6.x
```

## 3. Deploy the Driver Files

::: warning Back Up Before Installing
Installing the driver updates kernel modules, camera device-tree overlays, and `/boot/extlinux/extlinux.conf`. Back up your existing `/boot/extlinux/extlinux.conf` and DTB files beforehand.
:::

### Method 1: Automated Installation via `install.sh` (Recommended for JetPack 6.2.3 / 7.2.1 Packages Above)

Because the archive extracts directly into the current directory (without a top-level folder), create a dedicated directory before extracting and running `install.sh` (example below uses **JetPack 7.2.1**; swap the URL and filename for JetPack 6.2.3):

```bash
mkdir -p ~/gmsl2-driver && cd ~/gmsl2-driver
wget https://www.linkzeelabs.com/wiki-new/downloads/drivers/gmsl2/jetson_jetpack7.2.1_r39.2.1_kytechDeserializer4.0.01_SenYun_SG8_AR0820_5300_GMSL2_20261209.tar.gz
tar -xzf jetson_jetpack7.2.1_r39.2.1_kytechDeserializer4.0.01_SenYun_SG8_AR0820_5300_GMSL2_20261209.tar.gz
sudo bash install.sh
```

`install.sh` verifies the running kernel (on JetPack 7.2.1, it automatically builds `src/` on-board if kernel headers are installed and the minor version differs), installs `bin_copy/*`, runs `depmod -a`, enables the camera overlay via `jetson-io`, and reboots after 3 seconds (pass `--no-reboot` on JetPack 7.2.1 if you want to power off manually before connecting cameras).

### Method 2: Manual `bin_copy/` Overlay (Legacy Packages Without `install.sh`)

For older offline driver packages containing only `bin_copy/`, copy its contents to `/` and reboot:

```bash
sudo cp -rfvp ./bin_copy/* /
sudo depmod -a
sudo reboot
```

::: details Optional: Build the Driver from Source (Run on Ubuntu Host PC)
If you received an offline driver source archive (for source-based workflows such as JetPack 5.x), cross-compile the `bin_copy` package on an **x86_64 Ubuntu host PC** as follows:

1. Install host build tools:
   ```bash
   sudo apt update
   sudo apt install -y build-essential flex bison libssl-dev python3
   ```
2. Extract the driver source archive and download required build binaries (replace the archive filename with your actual file):
   ```bash
   tar xvf jetson_rXX.X.X_xxxxx.tar.gz
   cd jetson_rXX.X.X_xxxxx/binaries
   ./get.sh
   ```
3. Set the `MY_BOARD` environment variable in your active build terminal according to your Jetson module (re-export if you open a new terminal, or append to `~/.bashrc`):
   ```bash
   # For Jetson Orin Nano:
   export MY_BOARD=orin_nano

   # For Jetson Orin NX:
   export MY_BOARD=orin_nx
   ```
4. Compile and sign the kernel and driver modules:
   ```bash
   cd ../Linux_for_Tegra/source/public/kernel/mybuild
   ./mybuild_all.sh
   ./mysign.sh
   ```
5. Transfer the generated `bin_copy/` directory to your Jetson board running the matching JetPack version, then copy it to `/` with `sudo cp -rfvp ./bin_copy/* /` and reboot as described in Section 3.
:::

## 4. Detect and Launch the Cameras

1. **Hardware check**: With power disconnected, verify that the GMSL2 adapter board is firmly seated and secured with screws, and that the Mini-FAKRA coaxial cables are locked into place. Apply power to boot the system.
2. **Verify video device nodes**: Open a **desktop terminal on the Jetson** (connected to an HDMI/DP monitor or remote desktop) and confirm that `/dev/video*` nodes are present:
   ```bash
   ls /dev/video*
   ```
3. **Launch camera preview**: Run the bundled `run_camera` utility to view live camera streams:
   ```bash
   # No arguments: open all connected GMSL cameras simultaneously
   run_camera

   # Specify a single channel (0–3 selects camera 1–4; e.g., open camera 0)
   run_camera 0

   # Specify a custom preview window size (e.g., 960×540)
   WIDTH=960 HEIGHT=540 run_camera
   ```

## 5. Troubleshooting

- **No `/dev/video*` nodes appear**:
  1. Confirm that `cat /etc/nv_tegra_release` matches the target L4T version of the driver package;
  2. Power off completely and verify that the board-to-board connector on the GMSL2 adapter board is fully seated and the Mini-FAKRA coaxial connector is latched;
  3. Ensure your power supply matches the carrier board voltage rating (e.g., `19V` recommended, `16V–30V` supported on C2402) and has sufficient power headroom when powering multiple PoC cameras simultaneously.
- **`run_camera` fails with missing libraries or display errors**:
  1. Confirm that `nvidia-opencv` and the matching `deepstream-6.x` package from Section 2 are installed;
  2. `run_camera` opens a graphical preview window — run it from a local desktop terminal or remote desktop session rather than a headless SSH session without X11/display forwarding.
