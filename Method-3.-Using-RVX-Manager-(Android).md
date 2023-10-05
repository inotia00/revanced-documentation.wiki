Information
==
### 1. This document is a guide on how to build ReVanced Extended apps using the RVX Manager.


### 2. To use the RVX Manager, the following conditions must be met:
- Your device must use the arm64-v8a architecture.
- Your device must be running Android 8.0+



Common
==
### 0. If you are preparing to install in **ROOT environment**, follow the method below
- remove all YouTube / YT Music related modules
- remove directories: `/data/adb/service.d`, `/data/adb/post-fs-data.d`, `/data/adb/revanced`
- reboot device

​
### 1. Check the [README.md](https://github.com/inotia00/revanced-patches/tree/revanced-extended#-json-format) of revanced-patches for supported YouTube / YT Music version.

![support_version](https://github.com/inotia00/revanced-documentation/assets/108592928/4d246d7d-9528-4691-b9d2-003a85a2d627)

※ For Reddit, all versions are supported
​

### 2. Download the supported version of YouTube / YouTube Music / Reddit from APKMirror and **_install it on your device._**

![apkmirror2](https://github.com/inotia00/revanced-documentation/assets/108592928/48dd9182-7938-4e8e-a025-73327ff7a6a4)

※ You must download the `nodpi` version and the architecture must be compatible with your device.


### 3. Download [RVX Manager](https://github.com/inotia00/revanced-manager/releases/latest) from the github and install it on your device.


### 4. Launch RVX Manager, click `Patcher` and then `Select an application`.

![1](https://github.com/inotia00/revanced-documentation/assets/108592928/22ca109b-abd6-4d1a-95e9-1576c0bcb205)


### 5. Click the card for the application you installed in step 2.

![2-1](https://github.com/inotia00/revanced-documentation/assets/84587632/1e169e2c-4cda-4799-aa9e-11a42c31c939)



### 6. Click `Selected patches` and include or exclude the patches you want

![3-1](https://github.com/inotia00/revanced-documentation/assets/108592928/6c0bcd02-93e6-44eb-abeb-30ab1e3081cb)

- If you don't know what to decide, just click the `Default` button

- When selected, click the `Done` button


※ Read [this document](https://github.com/inotia00/revanced-documentation/wiki/Options-Information-about-the-patch) for a list of patches you can include or exclude.

※ Read [this document](https://github.com/ReVanced-Extended-Community/Patches-Documentation) to see a screenshot of each patch


NON-ROOT environment
==
When patching, **include** the following patches

- **`MicroG Support`**


ROOT environment
==
When patching, **exclude** the following patches

- **`MicroG Support`**


I recommend installing the [Detach Magisk module](https://forum.xda-developers.com/t/module-detach3-detach-market-links.3447494/) after patching.

※ [Detach Magisk module](https://forum.xda-developers.com/t/module-detach3-detach-market-links.3447494/) prevents automatic updates by Google Playstore. (Prevent crashes from occurring in the ROOT environment)