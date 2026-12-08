<!-- SPDX-License-Identifier: Apache-2.0 -->

# Architecture — android_device_samsung_milletwifi-common

<a id="english"></a>
## English

## Purpose

This document describes how the files in this common tree participate in a Pixel Experience Plus build for the milletwifi device family. Per-device trees inherit from it; it in turn inherits from `device/samsung/msm8226-common` (see the device manifest).

## Components

| Path | Role |
| ---- | ---- |
| `BoardConfigCommon.mk` | Shared board configuration: includes `msm8226-common`, sets kernel source/image/cmdline, boot image packing (`BOARD_CUSTOM_BOOTIMG`, gzip ramdisk), partition sizes, display density, Bluetooth, radio, recovery, shims, and vendor sepolicy includes. |
| `millet.mk` | Shared product contents: overlays, audio/media/sensor copy files, keylayouts, permissions, packages (FlipFlap, libsuspend, light HAL, libsecnativefeature, shims), screen dimensions, tablet characteristics. |
| `Android.mk` / `Android.bp` | Build guard: subdirectories are only included when `TARGET_DEVICE` is `milletwifi`; the Soong namespace imports `device/samsung/msm8226-common`. |
| `manifest.xml` | HIDL manifest: `android.hardware.light` 2.0 (`ILight`) and `vendor.lineage.livedisplay` 2.0 (`IDisplayColorCalibration`, `IReadingEnhancement`). |
| `radio/single/` | Single-SIM radio configuration: `board.mk` adds the radio system properties and manifest; `manifest.xml` declares `android.hardware.radio` 1.1 (`IRadio`, `ISap` on `slot1`) and `android.hardware.radio.deprecated` 1.0 (`IOemHook`); `system.prop` sets `rild.libpath=/vendor/lib/libsec-ril.so` and related RIL properties. |
| `system.prop` | Runtime properties: audio tuning, Bluetooth profile disables, camera flag, Dalvik heap sizes for the 1.5 GB device, GPS, HDMI, HWUI renderer (`skiagl`), media stagefright flags, `ro.config.low_ram=true`, sensor gesture disables, `ro.pe.build.vendor_security_patch=2017-08-01`, Wi-Fi interface. |
| `rootdir/etc/fstab.qcom` | First-stage fstab for eMMC partitions (`msm_sdcc.1`): system, userdata (with `reservedsize=128M` and `encryptable=footer` on this branch), cache, firmware (apnhlos, modem), persist, efs, misc (fota), boot, recovery; vold-managed SD/USB; zram swap at 50%. |
| `rootdir/etc/init.target.rc` | Init script installed to the ramdisk. |
| `init/init_millet.cpp` | `vendor_load_properties()` hook (BSD-3-Clause): reads `ro.bootloader`; for `T330XX*` bootloaders it sets the build fingerprint, device `milletwifi`, model `SM-T330`, and Wi-Fi-only properties. Built as `libinit_millet` (`TARGET_INIT_VENDOR_LIB`). |
| `audio/` | `audio_policy_configuration.xml`, `audio_effects.xml`, `audio_platform_info.xml`, `mixer_paths.xml` copied to vendor `etc/`. |
| `bluetooth/bdroid_buildcfg.h` | Include directory for the Bluetooth bdroid build config (`BOARD_BLUETOOTH_BDROID_BUILDCFG_INCLUDE_DIR`). |
| `configs/` | `media_profiles_V1_0.xml`, `media_codecs_performance.xml`, `sensors/_hals.conf`, `thermal-engine-8226.conf`. |
| `keylayout/` | `gpio-keys.kl`, `sec_touchkey.kl`, `sec_touchscreen.kl` copied to vendor `usr/keylayout/`. |
| `recovery/recovery_keys.c` | Custom recovery keymapping (`BOARD_CUSTOM_RECOVERY_KEYMAPPING`); recovery uses swipe UI (`BOARD_RECOVERY_SWIPE`), mdpi density, and `fstab.qcom`. |
| `power/power_ext.c` | Power HAL extension compiled via `TARGET_POWERHAL_SET_INTERACTIVE_EXT` (variant `qcom`). |
| `libshims/` | `libshim_binder` and `libshim_sr130pc20` (camera shim for `libmmcamera_sr130pc20.so`); binder shim also mapped for `libperipheral_client.so` via `TARGET_LD_SHIM_LIBS`. |
| `include/` | C headers: `device_perms.h`, `samsung_lights.h`, `telephony/ril.h`. |
| `sepolicy/` | `BOARD_VENDOR_SEPOLICY_DIRS` addition; `kernel.te` allows the kernel domain to write the `audio_device` char device (Samsung firmware upload via `/dev/ttyHS3` for the ES705 codec); `tee.te`/`file.te` define `vfsspi_data_file`; `file_contexts` labels `/firmware-modem` and `/tombstones` as `firmware_file`. |
| `overlay/`, `overlay-lineage/` | Resource overlays for framework, SettingsProvider, Tethering, Wi-Fi service, Settings, Snap, and lineage-sdk config (Pixel Experience Plus fork). |
| `common-proprietary-files.txt` | Blob list (about 175 entries) consumed by `extract-files.sh`/`setup-makefiles.sh`; entries may pin SHA-1 hashes. |
| `extract-files.sh`, `setup-makefiles.sh` | Extraction and makefile generation; require `DEVICE_COMMON`/`DEVICE`/`VENDOR` from the calling device tree, source `tools/extract-utils/extract_utils.sh`, and chain into `msm8226-common` scripts. |

## Inheritance chain

```
android_device_samsung_milletwifi (device tree)
        │  inherits millet.mk + BoardConfigCommon.mk
        ▼
android_device_samsung_milletwifi-common  (this repository)
        │  includes msm8226-common BoardConfigCommon.mk
        ▼
device/samsung/msm8226-common             (external dependency)
```

## Boundaries

- No kernel source, no DTS files, and no binary blobs are stored here; blobs are produced under `vendor/samsung/` by the scripts.
- `msm8226-common` is an external repository required by the device manifest and the script chaining.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الغرض

تصف هذه الوثيقة كيفية مشاركة ملفات هذه الشجرة المشتركة في بناء Pixel Experience Plus لعائلة أجهزة milletwifi. أشجار الأجهزة الفردية ترث منها؛ وهي بدورها ترث من `device/samsung/msm8226-common` (راجع the device manifest).

## المكوّنات

| المسار | الدور |
| ------ | ----- |
| `BoardConfigCommon.mk` | تهيئة اللوحة المشتركة: تتضمّن `msm8226-common`، وتضبط مصدر/صورة/سطر أوامر النواة، وحزم صورة الإقلاع (`BOARD_CUSTOM_BOOTIMG`، ramdisk بضغط gzip)، وأحجام الأقسام، وكثافة الشاشة، والبلوتوث، والراديو، والاسترداد، والمكتبات الوسيطة، وتضمينات sepolicy للمورد. |
| `millet.mk` | محتويات المنتج المشتركة: التراكبات، وملفات نسخ الصوت/الوسائط/الحساسات، وتخطيطات المفاتيح، والأذونات، والحزم (FlipFlap، libsuspend، IR light HAL، libsecnativefeature، shims)، وأبعاد الشاشة، وخصائص الجهاز اللوحي. |
| `Android.mk` / `Android.bp` | حارس البناء: لا تُضمَّن المجلدات الفرعية إلا عندما يكون `TARGET_DEVICE` هو `milletwifi`؛ ونطاق Soong يستورد `device/samsung/msm8226-common`. |
| `manifest.xml` | بيان HIDL: `android.hardware.light` 2.0 (`ILight`) و`vendor.lineage.livedisplay` 2.0 (`IDisplayColorCalibration`، `IReadingEnhancement`). |
| `radio/single/` | تهيئة راديو SIM واحدة: يضيف `board.mk` خصائص راديو النظام والـ manifest؛ ويصرّح `manifest.xml` عن `android.hardware.radio` 1.1 (`IRadio`، `ISap` على `slot1`) و`android.hardware.radio.deprecated` 1.0 (`IOemHook`)؛ ويضبط `system.prop` القيمة `rild.libpath=/vendor/lib/libsec-ril.so` وخصائص RIL ذات الصلة. |
| `system.prop` | خصائص وقت التشغيل: ضبط الصوت، وتعطيل ملفات بلوتوث، وعلم الكاميرا، وأحجام heap لـ Dalvik للجهاز ذا 1.5 جيجابايت، وGPS، وHDMI، وعارض HWUI (`skiagl`)، وأعلام stagefright للوسائط، و`ro.config.low_ram=true`، وتعطيل إيماءات الحساسات، و`ro.pe.build.vendor_security_patch=2017-08-01`، وواجهة Wi-Fi. |
| `rootdir/etc/fstab.qcom` | fstab للمرحلة الأولى لأقسام eMMC (`msm_sdcc.1`): system، وuserdata (مع `reservedsize=128M` و`encryptable=footer` في هذا الفرع)، وcache، وfirmware (‏apnhlos، modem)، وpersist، وefs، وmisc (‏fota)، وboot، وrecovery؛ وأحجام SD/USB عبر vold؛ ومبادلة zram بنسبة 50%. |
| `rootdir/etc/init.target.rc` | سكربت init يُثبَّت في ramdisk. |
| `init/init_millet.cpp` | خطاف `vendor_load_properties()` (‏BSD-3-Clause): يقرأ `ro.bootloader`؛ ولمُحمِّلات `T330XX*` يضبط بصمة البناء والجهاز `milletwifi` والطراز `SM-T330` وخصائص Wi-Fi-only. يُبنى كـ `libinit_millet` (`TARGET_INIT_VENDOR_LIB`). |
| `audio/` | `audio_policy_configuration.xml` و`audio_effects.xml` و`audio_platform_info.xml` و`mixer_paths.xml` تُنسخ إلى `etc/` في المورد. |
| `bluetooth/bdroid_buildcfg.h` | مجلد تضمين لتهيئة بناء bdroid الخاص بالبلوتوث (`BOARD_BLUETOOTH_BDROID_BUILDCFG_INCLUDE_DIR`). |
| `configs/` | `media_profiles_V1_0.xml` و`media_codecs_performance.xml` و`sensors/_hals.conf` و`thermal-engine-8226.conf`. |
| `keylayout/` | `gpio-keys.kl` و`sec_touchkey.kl` و`sec_touchscreen.kl` تُنسخ إلى `usr/keylayout/` في المورد. |
| `recovery/recovery_keys.c` | تعيين مفاتيح استرداد مخصص (`BOARD_CUSTOM_RECOVERY_KEYMAPPING`)؛ الاسترداد يستخدم واجهة السحب (`BOARD_RECOVERY_SWIPE`) وكثافة mdpi و`fstab.qcom`. |
| `power/power_ext.c` | امتداد power HAL يُترجَم عبر `TARGET_POWERHAL_SET_INTERACTIVE_EXT` (‏المتغير `qcom`). |
| `libshims/` | `libshim_binder` و`libshim_sr130pc20` (‏تجسير كاميرا لـ `libmmcamera_sr130pc20.so`)؛ ويُربط تجسير binder أيضًا لـ `libperipheral_client.so` عبر `TARGET_LD_SHIM_LIBS`. |
| `include/` | ترويسات C: `device_perms.h` و`samsung_lights.h` و`telephony/ril.h`. |
| `sepolicy/` | إضافة `BOARD_VENDOR_SEPOLICY_DIRS`؛ يسمح `kernel.te` لنطاق النواة بالكتابة على جهاز `audio_device` الطرفي (‏رفع firmware من Samsung عبر `/dev/ttyHS3` لمرمّز ES705)؛ ويعرّف `tee.te`/`file.te` النوع `vfsspi_data_file`؛ ويضع `file_contexts` تسميات على `/firmware-modem` و`/tombstones` كـ `firmware_file`. |
| `overlay/`، `overlay-lineage/` | تراكبات موارد لـ framework وSettingsProvider وTethering وخدمة Wi-Fi وSettings وSnap وتهيئة lineage-sdk (‏فرع Pixel Experience Plus). |
| `common-proprietary-files.txt` | قائمة blobs (‏نحو 175 مدخلًا) يستهلكها `extract-files.sh`/`setup-makefiles.sh`؛ وقد تثبّت بعض المدخلات بصمات SHA-1. |
| `extract-files.sh`، `setup-makefiles.sh` | الاستخراج وتوليد ملفات makefiles؛ تتطلب `DEVICE_COMMON`/`DEVICE`/`VENDOR` من شجرة الجهاز المستدعية، وتستدعي `tools/extract-utils/extract_utils.sh`، وتتصل بسكربتات `msm8226-common`. |

## سلسلة الوراثة

```
android_device_samsung_milletwifi (شجرة الجهاز)
        │  ترث millet.mk + BoardConfigCommon.mk
        ▼
android_device_samsung_milletwifi-common  (هذا المستودع)
        │  تتضمّن BoardConfigCommon.mk من msm8226-common
        ▼
device/samsung/msm8226-common             (تبعية خارجية)
```

## الحدود

- لا توجد شيفرة نواة ولا ملفات DTS ولا ملفات ثنائية مخزّنة هنا؛ تُنتَج الـ blobs تحت `vendor/samsung/` عبر السكربتات.
- `msm8226-common` مستودع خارجي تتطلبه the device manifest وتسلسل السكربتات.

</div>
