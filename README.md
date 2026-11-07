# scorpion-uboot

Experimental mainline U-Boot port for Infinix Note 12 G96 (X670, MT6781).

The first milestone uses LK's Android boot flow to start U-Boot, reuses LK's
initialized DRAM and command-mode display pipeline, and draws a labeled screen.
That handoff and display test succeeded on the phone. The next build attempts
USB device mode through the MT6781 MUSB controller and exposes U-Boot Fastboot
for RAM downloads. USB enumeration and image transfer still need on-device
validation; UFS storage is not initialized by this port.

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

## Next work

After Fastboot enumerates reliably, extend the RAM download path for the XNU
kernel and iOS root image and add the HakiOS handoff protocol. The current
Android boot image's initrd window is only 64 MiB, so it cannot carry the
system image itself.
