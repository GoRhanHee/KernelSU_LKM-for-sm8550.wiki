# Patch Your Boot Image with a KernelSU LKM

This beginner-friendly guide explains how to patch a stock `init_boot`, `boot`, or `vendor_boot` image with the KernelSU variant you want. The entire patching process runs in GitHub Actions, so you do not need Linux or a local build environment.

> [!CAUTION]
> Flashing a modified boot image can cause data loss or a boot loop. Unlocking the bootloader usually wipes the device and may permanently trip hardware security flags such as Samsung Knox. Back up your data and keep the original firmware before continuing. You are responsible for your device.

## Compatibility

This repository builds modules for **SM8550 devices using the Android 13 / Linux 5.15 KMI**. It is not a universal KernelSU patcher.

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
- The correct stock partition image for your currently installed firmware
- A direct HTTP or HTTPS download link to that image
- A reliable USB cable and a way to restore the original firmware

The download may be any of these formats:

- `init_boot.img`, `boot.img`, or `vendor_boot.img`
- An LZ4-compressed image such as `init_boot.img.lz4`
- A ZIP or TAR archive containing the selected image

For an archive, the image inside it must be named exactly `init_boot.img`, `boot.img`, `vendor_boot.img`, or the same name ending in `.lz4`. It may be inside a folder in the archive.

> [!IMPORTANT]
> The URL must download the actual file. A sharing page, sign-in page, expiring private link, or HTML page will not work. Never put a password, access token, or other secret in the URL.

## 1. Choose the correct partition

Check which images are present in your stock firmware:

1. Choose **`init_boot`** if the firmware contains `init_boot.img`. This is the usual first choice on devices that have this partition.
2. Otherwise, choose **`boot`** if the firmware contains `boot.img`.
3. Choose **`vendor_boot`** only when your device-specific instructions explicitly require it.

Never rename one type of image to another, and never flash a patched image to a different partition.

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

   - **image_url**: the direct download link to your stock image or archive
   - **image_type**: `init_boot`, `boot`, or `vendor_boot`
   - **kernelsu**: the KernelSU variant you want

6. Click the green **Run workflow** button.
7. Open the new run and wait for every step to finish with a green check mark.

The workflow automatically downloads the newest successful LKM build, extracts the selected partition image, builds the matching userspace patcher, injects the module, and repacks the image.

## 4. Download and verify the result

1. Open the completed workflow run.
2. Scroll to **Artifacts** at the bottom of the summary page.
3. Download `patched-<image_type>-<kernelsu>`.
4. Extract the downloaded ZIP.

It contains:

| File | Use |
| --- | --- |
| `<image_type>.img` | Fastboot or another tool that accepts raw partition images |
| `<image_type>.tar` | Samsung Odin; select this file in the **AP** slot |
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

Compare it with the matching value in `SHA256SUMS`. Replace `init_boot.img` with your actual filename.

## 5. Flash the patched image

Keep the original stock image nearby before flashing. Use only the method supported by your device.

### Samsung Odin

1. Boot the phone into Download Mode.
2. Connect it to the computer and open Odin.
3. Put the generated `<image_type>.tar` in the **AP** slot.
4. Confirm that the file and device are correct, then start the flash.
5. Follow the recovery or factory-reset requirements for your exact device and firmware.

Do not extract the generated TAR for Odin, and do not place it in the BL, CP, or CSC slot.

### Fastboot-capable devices

If your device officially supports flashing this partition through Fastboot, the basic command is:

```bash
fastboot flash <image_type> <image_type>.img
fastboot reboot
```

For example, when you selected `init_boot`:

```bash
fastboot flash init_boot init_boot.img
fastboot reboot
```

Partition names, slots, Fastboot mode, and verification requirements differ by device. Check your device-specific instructions before running the command.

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

The URL probably returned a web page instead of the file, or `image_type` does not match the downloaded image. Use a direct link and select the partition that is actually present in the firmware.

### The archive does not contain the selected image

Check the archive contents and your `image_type`. The workflow searches for the exact base filename, such as `init_boot.img` or `init_boot.img.lz4`.

### The phone boot-loops or does not boot

Stop retrying the same patched file. Return to Download Mode, Fastboot, or your device's recovery path and restore the original image from the exact same firmware build. If necessary, flash the complete stock firmware using the device manufacturer's procedure.

### KernelSU Manager says it is not installed

Make sure that:

- You flashed the same partition type that you patched.
- The image matches the firmware currently installed on the phone.
- The selected KernelSU variant and installed manager app match.
- Your device and kernel are compatible with this repository's SM8550 Android 13 / Linux 5.15 module.

## Safety checklist

Before pressing **Start** in Odin or running `fastboot flash`, confirm all of the following:

- [ ] My bootloader is unlocked.
- [ ] The image is from my exact device and current firmware build.
- [ ] I selected the correct partition type.
- [ ] I downloaded the intended KernelSU variant.
- [ ] I verified the checksum.
- [ ] I saved the original image or complete stock firmware.
- [ ] I know how to enter Download Mode or Fastboot and restore the stock image.
