# Patch `init_boot` with a KernelSU LKM

This beginner-friendly guide explains how to patch a stock `init_boot.img` with the KernelSU variant you want. The entire patching process runs in GitHub Actions, so you do not need Linux or a local build environment.

> [!CAUTION]
> Flashing a modified boot image can cause data loss or a boot loop. Unlocking the bootloader usually wipes the device and may permanently trip hardware security flags such as Samsung Knox. Back up your data and keep the original firmware before continuing. You are responsible for your device.

## Compatibility

This repository builds modules for **SM8550 devices using the Android 13 / Linux 5.15 KMI**. This guide uses the `init_boot` partition only; it is not a universal KernelSU patcher.

Do not use these files if your device has a different SoC, kernel family, or KMI. The stock image should come from the **same device model, region, bootloader revision, and firmware build currently installed on your phone**.

## Supported KernelSU variants

| Workflow option | Project |
| --- | --- |
| `kernelsu-next` | [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) |
| `xxkernelsu` | [xxKernelSU](https://github.com/backslashxx/KernelSU) |
| `kernelsu-original` | [KernelSU](https://github.com/tiann/KernelSU) |
| `kowsu` | [KowSU](https://github.com/KOWX712/KernelSU) |
| `mksu` | [MKSU](https://github.com/5ec1cff/KernelSU) |
| `sukisu-ultra` | [SukiSU Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra) |
| `resukisu` | [ReSukiSU](https://github.com/ReSukiSU/ReSukiSU) |

Install the manager app from the same project you select. Do not mix a patched image from one variant with another variant's manager.

## What you need

- A GitHub account
- An unlocked bootloader
- The correct stock `init_boot` image for your currently installed firmware
- A direct HTTP or HTTPS download link to that image
- A reliable USB cable and a way to restore the original firmware

The download may be any of these formats:

- `init_boot.img`
- An LZ4-compressed image such as `init_boot.img.lz4`
- A ZIP or TAR archive containing `init_boot.img` or `init_boot.img.lz4`

For an archive, the image inside it must be named exactly `init_boot.img` or `init_boot.img.lz4`. It may be inside a folder in the archive.

> [!IMPORTANT]
> The URL must download the actual file. A sharing page, sign-in page, expiring private link, or HTML page will not work. Never put a password, access token, or other secret in the URL.

## 1. Prepare the stock `init_boot` image

Extract `init_boot.img` or `init_boot.img.lz4` from the firmware package for your phone. You may also provide the complete ZIP or TAR firmware archive if it contains a correctly named `init_boot` image.

Use the genuine `init_boot` image from the stock firmware. Renaming another partition image does not convert it into `init_boot`.

## 2. Get permission to run the workflow

Repository owners and collaborators can run the workflow here directly:

**[Patch boot image with KernelSU LKM](https://github.com/GoRhanHee/KernelSU_LKM-for-sm8550/actions/workflows/patch-boot-lkm.yml)**

If the **Run workflow** button is not visible, use your own fork:

1. Click **Fork** at the top of the repository page.
2. Open the **Actions** tab in your fork.
3. Click **I understand my workflows, go ahead and enable them** if GitHub asks.
4. Open **Build KernelSU LKM for SM8550** and click **Run workflow**.
5. Wait until the complete build workflow has a green check mark. This creates all required LKM artifacts in your fork.

The build can take a while. You only need to run it again if there is no successful build, the source changed, or its artifacts expired.

## 3. Run the patch workflow

1. Open the **Actions** tab in the repository or your fork.
2. Select **Patch boot image with KernelSU LKM** in the left sidebar.
3. Click **Run workflow**.
4. Leave the branch set to `main`.
5. Fill in the inputs:

   - **image_url**: the direct download link to your stock `init_boot` image or firmware archive
   - **image_type**: select `init_boot`
   - **kernelsu**: the KernelSU variant you want

6. Click the green **Run workflow** button.
7. Open the new run and wait for every step to finish with a green check mark.

The workflow automatically downloads the newest successful LKM build, extracts `init_boot`, builds the matching userspace patcher, injects the module, and repacks the image.

## 4. Download and verify the result

1. Open the completed workflow run.
2. Scroll to **Artifacts** at the bottom of the summary page.
3. Download `patched-init_boot-<kernelsu>`.
4. Extract the downloaded ZIP.

It contains:

| File | Use |
| --- | --- |
| `init_boot.img` | A custom recovery that supports flashing raw images to the `init_boot` partition |
| `init_boot.tar` | Samsung Odin; select this file in the **AP** slot |
| `SHA256SUMS` | Checksums for verifying both output files |

Artifacts are retained for 30 days. If an artifact has expired, run the workflow again.

On Linux or macOS, verify the files from inside the extracted folder:

```bash
sha256sum -c SHA256SUMS
```

On Windows PowerShell, display a file's checksum with:

```powershell
Get-FileHash .\init_boot.img -Algorithm SHA256
```

Compare it with the matching value in `SHA256SUMS`.

## 5. Flash the patched `init_boot`

Keep the original stock `init_boot` image nearby before flashing. Choose either Odin or a compatible custom recovery; do not use both methods.

### Samsung Odin

1. Extract the artifact ZIP downloaded from GitHub Actions.
2. Boot the phone into Download Mode.
3. Open a compatible version of Odin on the computer and connect the phone with a reliable USB cable.
4. Wait until Odin shows a connected COM port.
5. Click **AP** and select the generated `init_boot.tar`. Odin may pause briefly while loading it.
6. Keep the normal Odin options and make sure **Re-Partition** is not selected.
7. Confirm that the phone and file are correct, then click **Start**.
8. Wait for Odin to show **PASS** before disconnecting the phone.
9. Follow any direct-to-recovery, reboot, or factory-reset requirement that applies to your exact device and current setup.

Do not extract `init_boot.tar` for Odin, and do not place it in the BL, CP, CSC, or USERDATA slot.

### Custom recovery

Your custom recovery must support raw image flashing and must show an **Init Boot** or **init_boot** target. Menu names differ between recoveries.

1. Extract the artifact ZIP downloaded from GitHub Actions.
2. Copy `init_boot.img` to the phone's storage, an SD card, or USB OTG storage that the recovery can access.
3. Boot into the custom recovery.
4. Back up the original **Init Boot** partition if the recovery offers partition backup.
5. Open **Install**, then choose **Install Image**, **Flash Image**, or the equivalent option.
6. Select `init_boot.img`.
7. Select **Init Boot** or **init_boot** as the destination partition.
8. Check the filename and destination once more, then confirm the flash.
9. When the flash finishes without errors, reboot to the system.

Do not flash the GitHub artifact ZIP or `init_boot.tar` from recovery. Use the extracted raw `init_boot.img`. If the recovery does not list the `init_boot` partition, stop and use Odin instead; never select another partition as a substitute.

## 6. Finish setup

After the phone boots:

1. Install the manager app that matches the KernelSU variant you selected.
2. Open the manager and confirm that KernelSU is active.
3. Reboot once more if the manager asks you to.

## Troubleshooting

### There is no Run workflow button

You do not have workflow permission in that repository. Fork it, enable Actions in your fork, and run the workflows there.

### `No successful build-lkm.yml run was found on main`

Run **Build KernelSU LKM for SM8550** on the `main` branch and wait for the entire workflow to finish successfully. Then start the patch workflow again.

### The LKM artifact cannot be found

Build artifacts expire after 30 days. Rerun **Build KernelSU LKM for SM8550**, wait for a green check mark, and retry the patch.

### The downloaded file has the wrong magic or format

The URL probably returned a web page instead of the file, or the download is not an `init_boot` image. Use a direct link to `init_boot.img`, `init_boot.img.lz4`, or an archive containing one of those files.

### The archive does not contain the selected image

Check the archive contents. The workflow searches for the exact base filename `init_boot.img` or `init_boot.img.lz4`.

### The phone boot-loops or does not boot

Stop retrying the same patched file. Return to Download Mode or custom recovery and restore the original `init_boot` image from the exact same firmware build. If necessary, flash the complete stock firmware using the device manufacturer's procedure.

### KernelSU Manager says it is not installed

Make sure that:

- You flashed the patched image to the `init_boot` partition.
- The image matches the firmware currently installed on the phone.
- The selected KernelSU variant and installed manager app match.
- Your device and kernel are compatible with this repository's SM8550 Android 13 / Linux 5.15 module.

## Safety checklist

Before pressing **Start** in Odin or confirming the flash in custom recovery, check all of the following:

- [ ] My bootloader is unlocked.
- [ ] The image is from my exact device and current firmware build.
- [ ] My stock file is a genuine `init_boot` image, not a renamed partition image.
- [ ] I downloaded the intended KernelSU variant.
- [ ] I verified the checksum.
- [ ] I saved the original `init_boot` image or complete stock firmware.
- [ ] I know how to enter Download Mode or custom recovery and restore the stock image.
