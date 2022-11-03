## Instructions
This guide will be "newbie" friendly, as detailed as possible. The config was built only for TWRP, configure it on your own if you want to use other custom recovery manifest (such as PithcBlack and SkyHawk), except OrangeFox, it won't work.

First things first, fork this [repository](https://github.com/cd-Spidey/Custom-Recovery-Builder).
Then, follow this:
- Click **Action Tab**
![Click Action](https://github.com/cd-Spidey/Random/blob/main/screenshots/photo_2022-11-03_12-52-54.jpg)
- Click **Recovery Builder - TWRP**
![Click Recovery Builder - TWRP](https://github.com/cd-Spidey/Random/blob/main/screenshots/photo_2022-11-03_12-49-08.jpg)
- Click **Run workflow** dropdown
![Click Run workflow](https://github.com/cd-Spidey/Random/blob/main/screenshots/photo_2022-11-03_12-49-04.jpg)
- Now edit/fill based on what you need:
![Click Edit/ Fill](https://github.com/cd-Spidey/Random/blob/main/screenshots/photo_2022-11-03_12-48-55.jpg)
- Manifest:
  - https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git (for twrp-12.1 and twrp-11, Android 10+)
  - https://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git (for twrp-10 and below, Android 9 and below)
    - I removed the support for twrp-10 in dropdown, as it was already deprecated. But you can edit the .yml file if you want to use it.
- Manifest Branch:
  - twrp-12.1 (.aosp)
  - twrp-11 (.aosp)
  - twrp-9 (.omni)
- Custom Recovery Tree:
  - Paste your Device Tree / TWRP Tree / Custom Recovery URL. Make sure that it was properly configured for the branch you want to use.
- Custom Recovery Branch:
  - Paste your Device Tree / TWRP Tree / Custom Recovery Branch. Some devices have a lot of branches, with different patches, make sure to paste the right one.
- Device Codename:
  - Paste your Device Codename. (Double check your tree, your device codename should be there.)
- Makefile Name:
  - Usually starts with twrp_ (for twrp-12.1 and twrp-11) and omni_ (for twrp-9.0 and below), followed by your device codename.
- Build Target:
  - recovery (For A-Only Devices, and A/B Devices that uses Legacy Partition, has recovery partition still.)
  - boot (For A/B Devices)
  - vendor_boot (For A/B Devices that uses vendor_boot as ramdisk.)

## Custom Recovery Tree
If your tree generated using twrpdtgen, then it is most likely using omni_ even if your device is Android 10 and up. If so, you'll face obvious error when you tried to compile using twrp-11 and twrp-12.1.
- Here's what you need to do:
  - Edit all omni word into twrp. Like, omni_codename.mk into twrp_codename.mk and every omni in your tree.







