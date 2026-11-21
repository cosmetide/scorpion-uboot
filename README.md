# scorpion-uboot

Experimental mainline U-Boot port for Infinix Note 12 G96 (X670, MT6781).

The first milestone uses LK's Android boot flow to start U-Boot, reuses LK's
initialized DRAM and command-mode display pipeline, and draws a labeled screen.
That handoff and display test succeeded on the phone. The current build
attempts USB device mode through the MT6781 MUSB controller, implements the
MTK USB device-role PHY operation, and exposes U-Boot Fastboot for RAM
downloads. It also includes HakiOS's in-memory loader command and EFI USB
device protocol. USB enumeration, the Fastboot-to-loader handoff, and XNU
startup still need on-device validation. X670 uses eMMC for Android A/B and a
removable SD card for experiments.

The boot screen offers Windows EFI from SD, SD `.img` boot, mainline Linux,
USB Fastboot, Android slot A, Android slot B, and return to Android. Volume
keys move and power selects; after ten seconds it loads
`EFI/BOOT/BOOTAA64.EFI` from the first SD FAT partition and launches it with
U-Boot's `bootefi`. This reads the FAT filesystem and does not rewrite the
card's partition table. Windows PE may still require an ACPI-producing EFI
shim; this change only loads the EFI application and passes the X670 device
tree.

For Linux, put an arm64 kernel named `Image` and a full X670 device tree named
`x670.dtb` in the SD card's first FAT partition. Put the Debian root filesystem
on the second partition. The current command line uses
`root=/dev/mmcblk1p2`; adjust it in the board menu code if Linux enumerates the
card differently. The kernel and DTB must describe the X670 hardware and
enable the SD controller and the root filesystem driver. This U-Boot menu
only loads the kernel and DTB; it does not create the card layout or Debian
root filesystem.

The A/B entries update Android's standard boot-control metadata in the eMMC
`misc` partition. They require valid metadata and leave it untouched if its
magic or CRC is invalid. The selected slot is rebooted through the existing
LK/Android path. This does not flash either slot.

## Build

Pushing to `main` or running **Actions → Build X670 U-Boot → Run workflow**
builds the U-Boot ELF, raw binary and gzip binary. Download the
`scorpion-uboot-x670` artifact from the workflow run.

The workflow builds pinned U-Boot commit
[`ece349ade2973e220f524ce59e59711cc919263f`](https://github.com/u-boot/u-boot/commit/ece349ade2973e220f524ce59e59711cc919263f)
with the X670 changes in the patches under
[`bootloader/x670`](bootloader/x670/).

## Package locally with the phone's stock boot image

The stock boot image contains device-specific firmware data and is not stored
in this repository or uploaded to Actions. After downloading the workflow
artifact, package the gzip binary locally using your own stock image:

```powershell
python tools/bootimg.py repack C:\path\to\stock-boot.img `
  C:\path\to\artifact\u-boot.bin.gz C:\path\to\x670-uboot-screen-test.img
```

This only creates an image file. It does not flash or reboot the phone.

## SD boot behavior

The X670 build scans the root of the first FAT partition on MSDC1 for the
first regular `.img` file, loads it into RAM, and starts it with U-Boot `bootm`
using the retained device tree. It does not show the boot device chooser. Keep
only the intended image in the FAT root; the card preparation script names it
`scorpion-boot.img`.
## Next work

The HakiOS command accepts an HKUB container from Fastboot's high-RAM download
buffer and starts its EFI loader. The multi-gigabyte iOS system image is a
separate RAM transfer. The loader still needs an X670 platform profile for the
MT6781 GIC, framebuffer and CPU map before it can prepare this phone's XNU
handoff. Fastboot enumeration and USB controller reinitialization after the
loader takes over also need on-device validation.
