---
title: USB Configuration
outline: deep
---

# USB Configuration

After flashing stock NVIDIA Developer Kit firmware onto a Jetson Orin Nano / NX module, installing the device tree (DTB) matched to your **JetPack version** and **Jetson module SKU** enables full USB 3.2 SuperSpeed and USB Type-C functionality on KYtech **C1901, C1902, C1902 V2, C1903, and C2401** carrier boards (including the 3 × USB 3.2 ports on C1901, the 4 × USB 3.2 + Type-C ports on C1902 / C1902 V2, the direct SoC-routed 10Gbps USB 3.2 Type-A port + Type-C on C1903, and the 30-pin expansion USB 3.0 lanes on C2401).

The prebuilt DTB files and version mappings in this guide are maintained in [Akariayumu/board_dts](https://github.com/Akariayumu/board_dts) (including both the USB-only directory `orin-nano-nx-usb-config` and the **merged USB 3.2 + UARTB directory `orin-nano-nx-usb-uartb-config`**). Run all commands below in the **Jetson board terminal**.

::: danger Read Before Proceeding
- **Never mix versions or module SKUs**: Each DTB file is strictly tied to a specific JetPack release and Jetson module model. Installing a mismatched DTB can break peripherals or prevent the system from booting.
- **Back up data and prepare recovery tools**: An incorrect DTB or malformed `/boot/extlinux/extlinux.conf` entry can cause boot failure. Back up important data and the original boot files first, and keep an Ubuntu host ready for Force Recovery reflashing.
- **Do not substitute missing entries**: Only combinations verified in `board_dts` are listed below. `"—"` means no matching DTB is currently available in the repository; never substitute a file from another JetPack version or module.
:::

## 1. Identify the Module and System Version

Run the following commands in the Jetson terminal to check your exact module model and L4T release:

```bash
cat /proc/device-tree/model; echo
head -1 /etc/nv_tegra_release
```

Match your module and L4T version against the USB-only table (`orin-nano-nx-usb-config/`) below:

| JetPack Version | L4T Release | Orin Nano 4GB (`p3767-0004`) | Orin Nano 8GB (`p3767-0003`) | Orin NX 8GB (`p3767-0001`) | Orin NX 16GB (`p3767-0000`) | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 5.1.4 | R35.6.0 | `kernel_tegra234-p3767-0004-p3768-0000-a0.dtb` | `kernel_tegra234-p3767-0003-p3768-0000-a0.dtb` | `kernel_tegra234-p3767-0001-p3768-0000-a0.dtb` | `kernel_tegra234-p3767-0000-p3768-0000-a0.dtb` | Verified |
| 5.1.5 (SUPER) | R35.6.1 | `kernel_tegra234-p3767-0004-super-p3768-0000-a0.dtb` | `kernel_tegra234-p3767-0003-super-p3768-0000-a0.dtb` | `kernel_tegra234-p3767-0001-super-p3768-0000-a0.dtb` | `kernel_tegra234-p3767-0000-super-p3768-0000-a0.dtb` | Verified |
| 6.2 | R36.4.3 | `orin_nano_4g.dtb` | `orin_nano_8g.dtb` | `orin_nx_8g.dtb` | `orin_nx_16g.dtb` | Verified |
| 6.2.2 | R36.5 | `orin_nano_4g.dtb` | `orin_nano_8g.dtb` | `orin_nx_8g.dtb` | `orin_nx_16g.dtb` | Pending verification |
| 7.2 | R39.x | `orin_nano_4g_jp7.dtb` | `orin_nano_8g_jp7.dtb` (use `orin_nano_8gb.dtb` for DevKit `p3767-0005`) | `orin_nx_8g_jp7.dtb` | `orin_nx_16g_jp7.dtb` | Verified |

If you also need **UARTB (`serial@3110000` → `/dev/ttyTHS3`)** enabled alongside USB 3.2 (for M.2 Key E multiplexed serial connectors such as C2401 rear `UART1` or C1903 `UART0`), use the merged DTBs under `orin-nano-nx-usb-uartb-config/` (see [Section 3.5](#_3-5-usb-3-2-uartb-merged-dtbs-jetpack-6-2-7-2)):

| JetPack Version | L4T Release | Orin Nano 8GB (`p3767-0003`) | Orin NX 16GB (`p3767-0000`) | Status |
| --- | --- | --- | --- | --- |
| 6.2 (SUPER) | R36.4.3 | `jetpack-6.2/orin_nano_8g_usb_uartb.dtb` | `jetpack-6.2/orin_nx_16g_usb_uartb.dtb` | Build + diff + overlay verified |
| 7.2 (SUPER) | R39.x | `jetpack-7.2/orin_nano_8g_jp7_usb_uartb.dtb` | `jetpack-7.2/orin_nx_16g_jp7_usb_uartb.dtb` | Hardware-tested on Nano 8G (USB3.2 + `/dev/ttyTHS1`↔`/dev/ttyTHS3` bidirectional); NX 16G build/overlay verified |

::: tip Official Firmware Not Installed Yet?
If you have not flashed the target JetPack release yet, first follow [Install Ubuntu VM and SDK Manager](/en/flashing-guide/ubuntu-sdkmanager) and the flashing guide for your carrier board.
:::

## 2. Download the Device Tree Repository

Once the Jetson system boots normally with internet access, clone the repository in the **Jetson board terminal**:

```bash
git clone https://github.com/Akariayumu/board_dts.git
cd board_dts/orin-nano-nx-usb-config
```

The steps in Section 3 assume your current working directory is `board_dts/orin-nano-nx-usb-config`.

## 3. Install the Matching Device Tree

::: warning Choose Only One Branch (Do Not Run Multiple Subsections)
Subsections **3.1 through 3.5** correspond to mutually exclusive JetPack releases and feature sets (3.1–3.4 for USB-only DTBs; 3.5 for merged USB 3.2 + UARTB DTBs). **Run only the single subsection that matches your JetPack version and requirement**, then skip directly to [Section 4: Verify USB 3.2](#_4-verify-usb-3-2).

Note that replacing the base `FDT` overrides any custom base DTB previously generated by [Jetson-IO](/en/orin-nano-series/expansion-header) (such as 40-pin pinmux changes). If you enabled CSI camera `FDTOVERLAYS` in `extlinux.conf`, preserve that line when editing (the merged USB+UARTB DTBs keep full `__symbols__` and remain compatible with `.dtbo` overlays).
:::

### 3.1 JetPack 5.1.4

JetPack 5.x automatically loads the SKU-matched filename from `/boot/dtb/`, so you replace that file after backing it up:

1. Enter the `jetpack-5.1.4` directory:

   ```bash
   cd jetpack-5.1.4
   ```

2. Uncomment the single line matching your module SKU (**set only one `dtb` variable**):

   ```bash
   # Orin Nano 4GB
   dtb=kernel_tegra234-p3767-0004-p3768-0000-a0.dtb

   # Orin Nano 8GB
   # dtb=kernel_tegra234-p3767-0003-p3768-0000-a0.dtb

   # Orin NX 8GB
   # dtb=kernel_tegra234-p3767-0001-p3768-0000-a0.dtb

   # Orin NX 16GB
   # dtb=kernel_tegra234-p3767-0000-p3768-0000-a0.dtb
   ```

3. Verify both files exist, back up the stock DTB, install the replacement, and reboot:

   ```bash
   test -f "$dtb" || { echo "Cannot find $dtb"; exit 1; }
   test -f "/boot/dtb/$dtb" || { echo "Cannot find /boot/dtb/$dtb on the system"; exit 1; }
   sudo cp -a "/boot/dtb/$dtb" "/boot/dtb/$dtb.backup-$(date +%Y%m%d-%H%M%S)"
   sudo install -o root -g root -m 0644 "$dtb" "/boot/dtb/$dtb"
   sudo reboot
   ```

### 3.2 JetPack 5.1.5 (SUPER)

1. Enter the `jetpack-5.1.5-super` directory:

   ```bash
   cd jetpack-5.1.5-super
   ```

2. Uncomment the single line matching your module SKU (**set only one `dtb` variable**):

   ```bash
   # Orin Nano 4GB
   dtb=kernel_tegra234-p3767-0004-super-p3768-0000-a0.dtb

   # Orin Nano 8GB
   # dtb=kernel_tegra234-p3767-0003-super-p3768-0000-a0.dtb

   # Orin NX 8GB
   # dtb=kernel_tegra234-p3767-0001-super-p3768-0000-a0.dtb

   # Orin NX 16GB
   # dtb=kernel_tegra234-p3767-0000-super-p3768-0000-a0.dtb
   ```

3. Back up the stock DTB, install the replacement, and reboot:

   ```bash
   test -f "$dtb" || { echo "Cannot find $dtb"; exit 1; }
   test -f "/boot/dtb/$dtb" || { echo "Cannot find /boot/dtb/$dtb on the system"; exit 1; }
   sudo cp -a "/boot/dtb/$dtb" "/boot/dtb/$dtb.backup-$(date +%Y%m%d-%H%M%S)"
   sudo install -o root -g root -m 0644 "$dtb" "/boot/dtb/$dtb"
   sudo reboot
   ```

### 3.3 JetPack 6.2 / 6.2.2

JetPack 6.2 (`R36.4.3`) and 6.2.2 (`R36.5`, pending hardware verification) install the DTB into `/boot/dtb/` and reference it via the `FDT` directive inside the `LABEL primary` boot entry of `/boot/extlinux/extlinux.conf`:

1. Enter the directory matching your JetPack release (`jetpack-6.2` for JetPack 6.2, or `jetpack-6.2.2` for JetPack 6.2.2):

   ```bash
   cd jetpack-6.2
   # For JetPack 6.2.2 (R36.5), use:
   # cd jetpack-6.2.2
   ```

2. Uncomment the single line matching your module SKU (**set only one `dtb` variable**):

   ```bash
   # Orin Nano 4GB
   dtb=orin_nano_4g.dtb

   # Orin Nano 8GB
   # dtb=orin_nano_8g.dtb

   # Orin NX 8GB
   # dtb=orin_nx_8g.dtb

   # Orin NX 16GB
   # dtb=orin_nx_16g.dtb
   ```

3. Install the DTB, back up `extlinux.conf`, and open it in an editor:

   ```bash
   test -f "$dtb" || { echo "Cannot find $dtb"; exit 1; }
   sudo install -o root -g root -m 0644 "$dtb" "/boot/dtb/$dtb"
   sudo cp -a /boot/extlinux/extlinux.conf \
     "/boot/extlinux/extlinux.conf.backup-$(date +%Y%m%d-%H%M%S)"
   sudo nano /boot/extlinux/extlinux.conf
   ```

4. Configure the `FDT` line inside the `LABEL primary` block to point to `/boot/dtb/<your-selected-dtb>`:
   - **If `LABEL primary` already contains an `FDT` line** (for example added by `jetson-io.py`), **replace the path on that existing `FDT` line** — never leave two `FDT` lines in the same boot entry.
   - **If no `FDT` line exists**, add a new `FDT` line below `APPEND`.
   - **Do not alter or copy `APPEND` from another board** (each board has a unique `root=PARTUUID=...`).

   ```text
   LABEL primary
         MENU LABEL primary kernel
         LINUX /boot/Image
         INITRD /boot/initrd
         APPEND ...keep this board's original APPEND line unchanged...
         FDT /boot/dtb/orin_nano_4g.dtb
   ```

5. Make sure `orin_nano_4g.dtb` is replaced with your actual `$dtb` filename. Save, verify the entry, and reboot:

   ```bash
   grep -A8 -E '^LABEL[[:space:]]+primary$' /boot/extlinux/extlinux.conf
   sudo reboot
   ```

### 3.4 JetPack 7.2

`board_dts` provides verified JetPack 7.2 (`R39.x`) USB DTBs for all four production module SKUs (and retains `orin_nano_8gb.dtb` for the DevKit `p3767-0005` module). Never mix JetPack 6.2 DTBs on JetPack 7.2.

1. Enter `jetpack-7.2` and uncomment the single line matching your module SKU (**set only one `dtb` variable**):

   ```bash
   cd jetpack-7.2

   # Orin Nano 4GB (p3767-0004)
   # dtb=orin_nano_4g_jp7.dtb

   # Orin Nano 8GB (p3767-0003 production module; use orin_nano_8gb.dtb for DevKit p3767-0005)
   dtb=orin_nano_8g_jp7.dtb

   # Orin NX 8GB (p3767-0001)
   # dtb=orin_nx_8g_jp7.dtb

   # Orin NX 16GB (p3767-0000)
   # dtb=orin_nx_16g_jp7.dtb
   ```

2. Install the DTB, back up `extlinux.conf`, and open it for editing:

   ```bash
   test -f "$dtb" || { echo "Cannot find $dtb"; exit 1; }
   sudo install -D -o root -g root -m 0644 "$dtb" "/boot/dtb/$dtb"
   sudo cp -a /boot/extlinux/extlinux.conf \
     "/boot/extlinux/extlinux.conf.backup-$(date +%Y%m%d-%H%M%S)"
   sudo nano /boot/extlinux/extlinux.conf
   ```

3. Set `FDT` under `LABEL primary` (if an `FDT` line already exists, replace its path rather than adding a duplicate `FDT` line; keep `APPEND` intact and optionally preserve the original entry as `LABEL backup`):

   ```text
         FDT /boot/dtb/orin_nano_8g_jp7.dtb
   ```

4. Save, verify the boot entry, and reboot:

   ```bash
   grep -A8 -E '^LABEL[[:space:]]+primary$' /boot/extlinux/extlinux.conf
   sudo reboot
   ```

### 3.5 USB 3.2 + UARTB Merged DTBs (JetPack 6.2 / 7.2)

If you need both **USB 3.2 SuperSpeed** and **UARTB (`serial@3110000` → `/dev/ttyTHS3`)** enabled together (for example, C2401 rear GH1.25 `UART1` or C1903 `UART0`), use the `orin-nano-nx-usb-uartb-config` directory. These DTBs merge explicit `uartb_pinmux` (`uart2_tx_px4` / `rx_px5` / `rts_px6` / `cts_px7`) onto the verified USB DTBs with no extra `OVERLAYS` required and full `__symbols__` preserved for `jetson-io` / `.dtbo` compatibility.

1. Enter the matching JetPack directory and select your DTB (example below uses **JetPack 7.2 + Orin Nano 8GB**):

   ```bash
   cd ../orin-nano-nx-usb-uartb-config/jetpack-7.2
   dtb=orin_nano_8g_jp7_usb_uartb.dtb
   # JetPack 7.2 Orin NX 16GB: dtb=orin_nx_16g_jp7_usb_uartb.dtb
   # For JetPack 6.2, enter ../orin-nano-nx-usb-uartb-config/jetpack-6.2:
   #   Orin Nano 8GB: dtb=orin_nano_8g_usb_uartb.dtb
   #   Orin NX 16GB:  dtb=orin_nx_16g_usb_uartb.dtb

   test -f "$dtb" || { echo "Cannot find $dtb"; exit 1; }
   sudo cp -a /boot/extlinux/extlinux.conf \
     "/boot/extlinux/extlinux.conf.backup-$(date +%Y%m%d-%H%M%S)"
   sudo install -D -o root -g root -m 0644 "$dtb" "/boot/dtb/$dtb"
   sudo nano /boot/extlinux/extlinux.conf
   ```

2. Point `FDT` under `LABEL primary` to the installed DTB and retain the original boot entry as `LABEL backup` (**keep this board's original `APPEND` line unchanged**):

   ```text
   TIMEOUT 30
   DEFAULT primary

   MENU TITLE L4T boot options

   LABEL primary
         MENU LABEL primary kernel (USB3.2 + UARTB)
         LINUX /boot/Image
         FDT /boot/dtb/orin_nano_8g_jp7_usb_uartb.dtb
         INITRD /boot/initrd
         APPEND ${cbootargs} <keep original APPEND arguments>

   LABEL backup
         MENU LABEL original kernel (fallback)
         LINUX /boot/Image
         INITRD /boot/initrd
         APPEND ${cbootargs} <keep original APPEND arguments>
   ```

3. Save, run `sudo reboot`, and verify `/dev/ttyTHS3`, UARTB pinmux, and USB 3.2 after booting:

   ```bash
   ls -l /dev/ttyTHS*
   sudo grep -E "UART2_" /sys/kernel/debug/pinctrl/2430000.pinmux/pinmux-pins
   lsusb -t
   ```

## 4. Verify USB 3.2

After rebooting, plug a USB 3.x device (such as a SuperSpeed flash drive or external SSD) into the USB 3.2 ports and inspect the USB bus tree:

```bash
lsusb -t
```

A link speed of `5000M` (5Gbps) or `10000M` (10Gbps) confirms active USB 3.2 SuperSpeed operation; `480M` indicates USB 2.0 fallback.

![Verify USB SuperSpeed link rates with lsusb -t](/img/usb-01-superspeed-verification.webp)

If a port is still not detected, check the USB host/device controller kernel messages:

```bash
sudo dmesg | grep -i -e xusb -e tegra-xudc
```

## 5. Configure USB Type-C Device Mode

Check the active USB role of the Type-C controller:

```bash
cat /sys/class/usb_role/usb2-0-role-switch/role
```

To switch temporarily to `device` mode for the current boot session:

```bash
sudo bash -c 'echo device > /sys/class/usb_role/usb2-0-role-switch/role'
```

In `device` mode, connecting the Type-C port to a host PC exposes a virtual serial port, a virtual Ethernet adapter at `192.168.55.1` (see [Connect via SSH over USB Type-C](/en/orin-nano-series/connect-jetson#_3-connect-via-ssh-over-usb-type-c)), and NCM networking on Linux/macOS hosts.

To switch to `device` mode automatically on every boot, back up and update NVIDIA's USB device mode startup script:

```bash
sudo cp -a /opt/nvidia/l4t-usb-device-mode/nv-l4t-usb-device-mode-start.sh \
  /opt/nvidia/l4t-usb-device-mode/nv-l4t-usb-device-mode-start.sh.backup
sudo sed -i 's#exit 0#echo device > /sys/class/usb_role/usb2-0-role-switch/role\nexit 0#g' \
  /opt/nvidia/l4t-usb-device-mode/nv-l4t-usb-device-mode-start.sh
```

## 6. Recovery

- **JetPack 5.x**: Restore the timestamped `.backup-*` file under `/boot/dtb/` to its original filename. If the board cannot reach a shell, enter Force Recovery mode and reflash.
- **JetPack 6.2 / 7.2**: Select a fallback boot entry via the UART debug serial console or attached keyboard during UEFI/extlinux boot, restore the timestamped `extlinux.conf.backup-*` file (or remove the faulty `FDT` line), and reboot.
- **USB 3.2 Type-A works, but USB Type-C does not enumerate on PC**: Confirm you are using a data-capable cable, check that `/sys/class/usb_role/usb2-0-role-switch/role` exists, and re-run the `device` role switch command in Section 5.
