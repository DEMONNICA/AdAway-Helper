> `Changelog:`
> - All significant changes to this project will be documented here.
---

> [6.0.0]
>
> - Added hybrid support — the same ZIP installs as a root module or as an `AxManager` plugin (root mode only).
> - Added `uninstall.sh` to unmount the hosts file when the plugin is removed from `AxManager`.
> - Added `Axora`, `AxManager`, `fOxygen`, and `Riku-Manager` detection in plugin mode.
> - Added a check that prevents the module and the plugin from being installed together.
> - Added `SukiSU Nova` (`com.sukisu.nova`) to KernelSU variant detection and the aapt spoofed detection list.
> - Added Android 18 codename `Daifuku` to `device_info`.
> - Changed `post-fs-data.sh` to unmount the old hosts mount before mounting in plugin mode.
> - Changed banner image in `module.prop`, and `description` in `module.prop` and `README.md` to include `AxManager`.
> - Changed `curl` in APatch detection — added `-m 5` timeout and removed `--insecure`.
> - Changed APatch and Magisk output to show `?` when a version value is empty.
> - Changed Android SDK validation in `device_info` — merged the numeric check and minimum version check into a single `abort`.
> - Changed hash lookup order in `verify.sh` to strongest first (`sha512` → `md5`).
> - Changed `verify.sh` to strip carriage returns from the `module.prop` ID and name before comparing.
> - Changed `update-binary` to abort when `MAGISK_VER_CODE` is empty, and reformatted the script.
> - Removed RAM info and `ram_label` from `device_info`.
> - Removed Android 12L codename `Snow Cone [SL]` (SDK 32) from `device_info`.
> - Removed APK label lookup via `strings` for `BakaSU` (`com.resukisu.resukisu`) in KernelSU variant detection — label is now fixed to `BakaSU`.
> - Removed `FolkSU`, `SukiSU Ultra`, `ReSukiSU`, and `Wild KSU` from root manager detection.
> - Removed `KernelSU`, `MamboSU`, `KowSU`, and `Wild KSU` from the aapt spoofed detection list.
> - Removed `Wild KSU` from the `ksud` fallback and the `.method` fallback for `APATCH_KERNEL_VER_CODE`.
---

> [5.0.0]
>
> - Added `module_author` check in `verify_module_id` — aborts if author is not `@illumi`.
> - Added `Aster` (`me.yuki.aster`), `FolkSU` (`me.yuki.folksu`), and `FinaSU` (`me.yuki.fina`) to APatch variant detection.
> - Added `BakaSU` detection for `com.resukisu.resukisu` — label is read from the APK via `strings`, falls back to `BakaSU`, and also added to the aapt spoofed detection list.
> - Changed `get_app_label` merged into `detect_adaway` — no longer a separate function.
> - Changed `device_info` RAM label logic to use nested `ram_label()` function, and SDK validation to check if value is numeric before comparing.
> - Changed file extraction loop in `customize.sh` to compact single-line format.
> - Changed fallback KernelSU spoofed detection — simplified `case` to only match `KernelSU Next` and `Wild KSU`, everything else falls back to `KernelSU Spoofed`.
> - Changed devil names in `print_random_devil_message` — added `Baal`, removed `Lucius`, and sorted alphabetically.
> - Changed `description` in `module.prop` and `README.md` to remove `SukiSU`.
> - Changed `README.md` features, tips, and warning layout, and added AdAway download link.
> - Removed `VortexSU`, `Kokoro Mask`, and `FolkLite` from root manager detection, and `ReSukiSU Spoofed` from `ksud` fallback.
---

> [4.5.0]
>
> - Added `VortexSU` to KernelSU variant detection and `Kokoro Mask` to Magisk variant detection.
> - Added aapt-based spoofed detection fallback for KernelSU variants.
> - Added `APATCH_VER_CODE` retrieval via `/data/adb/ap/version`.
> - Added fallback for `APATCH_KERNEL_VER_CODE` from cached `.method` file.
> - Changed `detect_root_all` detection order to APatch → KernelSU → Magisk.
> - Changed APatch, KernelSU, and Magisk detection to loop-based `for entry in` pattern.
> - Changed curl in APatch detection to use `--insecure` flag for KernelPatch version fetch.
> - Changed `description` in `module.prop` and `README.md` to reflect actual module behavior — removed mention of overlay since it's no longer used.
> - Changed `README.md` feature list.
> - Removed `am start -n org.adaway/org.adaway.ui.MainActivity` from `service.sh` — not recommended to auto-open AdAway after boot.
> - Removed `hjggum.uaqona.iogbgn` package from `KernelSU Next` detection.
---

> [4.0.0]
>
> - Added `detect_adaway` check at the start of `customize.sh` — aborts installation if AdAway (`org.adaway`) is not installed, and retrieves AdAway app name from APK via `strings`.
> - Added `post-fs-data.sh` for early boot bind mount of hosts file.
> - Added boot wait (`sys.boot_completed`) in `service.sh` before refreshing AdAway.
> - Added `restorecon` on `/system/etc/hosts` after bind mount in `post-fs-data.sh`.
> - Changed `service.sh` — mount logic moved to `post-fs-data.sh`, now only handles AdAway refresh and notification.
> - Fixed AdAway unable to write new hosts file on APatch — caused by missing boot wait and mount running too late.
> - Removed `SKIPUNZIP=1` and `DEBUG=false` from `customize.sh`.
> - Removed `zip=$(clean_path "$zip")` from `extract()` in `verify.sh`.
> - Removed overlay mount and `worker` directory from `service.sh` and `prepare_hosts`.
> - Removed download links from `README.md`.
---

> [3.5.0]
>
> - Added `FolkLite` (`mi.yuki.folk`) and `WeaveMask` detection to `detect_root_all`.
> - Added kernel version display to `device_info`.
> - Added numbered comments throughout `customize.sh` for better readability.
> - Added auto-refresh of AdAway after hosts file is mounted.
> - Added system notification in `service.sh` after hosts is applied.
> - Changed license from GNU General Public License to Apache License 2.0.
> - Changed structure of `README.md` for a better impression.
> - Changed `README.md` and `module.prop` description and feature list.
> - Changed device functions merged into a single `device_info`, and root detection output to `<method> | <version>` format.
> - Changed `set_donate_link` timezone detection with multiple fallbacks.
> - Fixed `local var=$(...)` declarations for better shell compatibility.
> - Fixed `post_install_actions` missing `NAME_MODULE` definition.
> - Fixed bind mount not allowing AdAway to write new hosts file by applying `chmod 644` after mounting.
> - Removed `display_soc_info` and `socs.json` dependency.
---

> [3.0.0]
>
> - Added `Donate` action in module.
> - Added `ReSukiSU`, `Kitsune Mask`, and `FolkPatch` detection to `detect_root_all`.
> - Added `display_soc_info` for SoC detection.
> - Added Android 17 codename `Cinnamon Bun`.
> - Changed improved detection of root manager method.
> - Changed RAM info to show labeled GB sizes.
> - Removed emoji and `worker` folder after mounting is complete.
> - Removed kernel version display and unnecessary code in `customize.sh` and `verify.sh`.
---

> [2.5.0]
>
> - Added `verify_module_id` in `verify.sh` — verifies module ID and name from `module.prop`.
> - Added `md5` checksum support and `trap` cleanup in `verify.sh`.
> - Added `detect_root_all` replacing the separate root detection functions, with `KowSU`, `MamboSU`, `Wild KSU`, and spoofed variant detection.
> - Added module name and version display, and Android 12L codename.
> - Changed banner image in `README.md` and `module.prop`, and `description` in both.
> - Changed hash lookup in `verify.sh` to a loop over algorithms.
> - Changed overlay mount name in `service.sh` from `KSU` to `ADH`.
> - Removed `ADH.jpg` from the module package.
---

> [2.0.0]
>
> - Added `prepare_hosts` function to centralize hosts file preparation, copying, and overlay mount setup.
> - Changed extracted files categorization: separated into module files (`service.sh`, `module.prop`) and assets (`ADH.jpg`).
> - Changed hosts file handling, permissions, and worker directory creation moved from main script to `prepare_hosts`.
> - Changed bind mount logic in `service.sh` to conditionally copy if bind fails, without fallback `true`.
> - Changed overlay mount in `service.sh` to remove unconditional `|| true` for better error control.
> - Removed explicit PATH modifications and sdcardfs filesystem check.
> - Removed mandatory dependency checks for `sha1sum`, `sha224sum`, `sha384sum`, `sha512sum`, `awk`, and `sed`.
> - Removed `127.0.0.1 localhost` fallback when system hosts file is missing.
---

> [1.5.0]
>
> - Added `root_detect_magisk`, `root_detect_apatch`, and `root_detect_ksunki` replacing `root_detect` — Magisk variants (Stable, Canary, Kitsune, Alpha), APatch version via `dumpsys`, and `SukiSU Ultra`/`KernelSU Next` detection with `ksud` fallback.
> - Added conditional overlay mount in `service.sh` using `worker` directory.
> - Added error handling for hosts file copy, `chmod 644`, and `worker` directory creation in `customize.sh`.
> - Changed devil messages to 15 names.
> - Changed system image renamed from `AdAway_Helper.jpg` to `ADH.jpg`.
> - Changed hosts mounting to be handled only by `service.sh`; `skip_mount` restored.
> - Removed `[FIX]` version marker from `service.sh`.
> - Removed `support` and `donate` links from `module.prop`.
---

> [1.0.0]
>
> - Added hosts file bind mount in `customize.sh`.
> - Added fallback `cp -f` in `service.sh` for hosts file if `mount -o bind` fails.
> - Changed `busybox chcon` in `customize.sh` to run only when `busybox` is available.
> - Changed `service.sh` to replace `[BETA]` with `[FIX]` in `module.prop`, and to update the author line only if it exists.
> - Removed `skip_mount` file creation in `customize.sh`.
---

> [0.5.0]
>
> - Initial release.
---