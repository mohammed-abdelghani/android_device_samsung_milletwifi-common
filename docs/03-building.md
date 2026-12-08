<!-- SPDX-License-Identifier: Apache-2.0 -->

# Building — android_device_samsung_milletwifi-common

<a id="english"></a>
## English

## Prerequisites

- A synced Pixel Experience Plus (Android 11) source tree.
- This repository at `device/samsung/milletwifi-common`.
- `device/samsung/msm8226-common` (declared in the device manifest) and `android_kernel_samsung_milletwifi` at `kernel/`.
- A per-device tree such as `android_device_samsung_milletwifi` at `device/samsung/milletwifi`.
- `adb` access to a running device or an expanded stock ROM for blob extraction.

## How this tree is included

`Android.mk` includes all subdirectories only when `TARGET_DEVICE` equals `milletwifi`; `Android.bp` declares a Soong namespace importing `device/samsung/msm8226-common`. The per-device `BoardConfig.mk` includes this tree's `BoardConfigCommon.mk`, and its product makefile inherits `millet.mk`.

## Extracting proprietary blobs

The scripts in this tree are invoked by the per-device tree's scripts (`extract-files.sh`/`setup-makefiles.sh` in `device/samsung/milletwifi`), which export `DEVICE_COMMON=milletwifi-common`, `DEVICE=milletwifi`, and `VENDOR=samsung`. They must not be run directly: without those variables the scripts print an error and exit 1.

Expected flow from the device tree:

```bash
cd device/samsung/milletwifi
./extract-files.sh                  # SRC defaults to adb; or pass an expanded ROM path
./setup-makefiles.sh                # regenerates vendor makefiles only
```

This tree's scripts then run `extract`/`write_makefiles` over `common-proprietary-files.txt` and chain into `vendor/samsung/msm8226-common/` scripts. Outside a synced Pixel Experience Plus tree they fail with `Unable to find helper script` — verified in this repository's sibling device tree.

## Blob list format

`common-proprietary-files.txt` uses the Pixel Experience Plus `extract-utils` format: destination path, optional `:vendor/...` source remap, and optional `|<sha1>` pin. Many entries note the Samsung firmware they were taken from (e.g., Galaxy S5 / S5 Mini builds) in comments.

## Building the image

Select `aosp_milletwifi-userdebug` (or `-user`/`-eng`) and build with the standard Android flow (`lunch`/`breakfast`, then `m`); see the [Android source build documentation](https://source.android.com/docs/setup/build/building). A full build was not executed for this documentation because it requires the complete tree set and extracted blobs.

## Verifying this repository alone

```bash
bash -n extract-files.sh setup-makefiles.sh   # script syntax (verified: passes)
git diff main..pe-11 -- rootdir/etc/fstab.qcom   # shows the fstab differences
git diff --check                               # whitespace errors
scripts/check-docs.sh                          # documentation consistency
```

## Troubleshooting

| Symptom | Cause | Action |
| ------- | ----- | ------ |
| `error: This is a script in a common tree` | Script run directly instead of via the device tree | Run `./extract-files.sh` from `device/samsung/milletwifi` |
| `Unable to find helper script` | Missing Pixel Experience Plus `tools/extract-utils` | Run inside a synced source tree |
| Build errors about `msm8226-common` | Missing sibling dependency | Sync `android_device_samsung_msm8226-common` per the device manifest |
| Wrong partition layout at boot | fstab/`BOARD_*PARTITION_SIZE` mismatch with device firmware | Compare `rootdir/etc/fstab.qcom` and `BoardConfigCommon.mk` against the target SKU |

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## المتطلبات المسبقة

- شجرة مصدر Pixel Experience Plus (أندرويد 11) متزامَنة.
- هذا المستودع في المسار `device/samsung/milletwifi-common`.
- `device/samsung/msm8226-common` (مُعلَن في the device manifest) و`android_kernel_samsung_milletwifi` في المسار `kernel/`.
- شجرة جهاز فردية مثل `android_device_samsung_milletwifi` في المسار `device/samsung/milletwifi`.
- وصول `adb` إلى جهاز يعمل أو ROM مصنع مفكوك لاستخراج blobs.

## كيفية ضمّ هذه الشجرة

يضمّن `Android.mk` جميع المجلدات الفرعية فقط عندما يكون `TARGET_DEVICE` هو `milletwifi`؛ ويصرّح `Android.bp` عن نطاق Soong يستورد `device/samsung/msm8226-common`. أما `BoardConfig.mk` في شجرة الجهاز فيتضمّن `BoardConfigCommon.mk` لهذه الشجرة، وملف تعريف منتجه يرث `millet.mk`.

## استخراج الملفات الثنائية المملوكة

تُستدعى السكربتات في هذه الشجرة من سكربتات شجرة الجهاز (`extract-files.sh`/`setup-makefiles.sh` في `device/samsung/milletwifi`) التي تصدّر `DEVICE_COMMON=milletwifi-common` و`DEVICE=milletwifi` و`VENDOR=samsung`. يجب ألا تُشغَّل مباشرة: فبدون تلك المتغيرات تطبع السكربتات خطأ وتخرج بالرمز 1.

التدفق المتوقع من شجرة الجهاز:

```bash
cd device/samsung/milletwifi
./extract-files.sh                  # ‏SRC افتراضيًا adb؛ أو مرّر مسار ROM مفكوكًا
./setup-makefiles.sh                # يعيد توليد ملفات makefiles للمورد فقط
```

تشغّل سكربتات هذه الشجرة عندها `extract`/`write_makefiles` على `common-proprietary-files.txt` وتتصل بسكربتات `vendor/samsung/msm8226-common/`. وخارج شجرة Pixel Experience Plus متزامَنة تفشل بالرسالة `Unable to find helper script` — وقد تم التحقق من ذلك في شجرة الجهاز المرافقة.

## صيغة قائمة blobs

يستخدم `common-proprietary-files.txt` صيغة `extract-utils` الخاصة بـ Pixel Experience Plus: مسار الوجهة، وإعادة توجيه مصدر اختيارية `:vendor/...`، وتثبيت `|<sha1>` اختياري. وتذكر عدة مدخلات في التعليقات إصدار firmware من Samsung الذي أُخذت منه (مثل بناءات Galaxy S5 / S5 Mini).

## بناء الصورة

اختر `aosp_milletwifi-userdebug` (أو `-user`/`-eng`) وابنِ بالتدفق القياسي لأندرويد (`lunch`/`breakfast` ثم `m`)؛ راجع [وثائق بناء مصدر أندرويد](https://source.android.com/docs/setup/build/building). لم يُنفَّذ بناء كامل لأجل هذه الوثائق لأنه يتطلب مجموعة الأشجار كاملة وملفات blobs المستخرجة.

## التحقق من هذا المستودع منفردًا

```bash
bash -n extract-files.sh setup-makefiles.sh   # سلامة السكربتات (تم التحقق: ينجح)
git diff main..pe-11 -- rootdir/etc/fstab.qcom   # يُظهر فروقات fstab
git diff --check                               # أخطاء المسافات البيضاء
scripts/check-docs.sh                          # اتساق الوثائق
```

## استكشاف الأخطاء

| العَرَض | السبب | الإجراء |
| ------ | ----- | ------- |
| `error: This is a script in a common tree` | تشغيل السكربت مباشرة بدلًا من شجرة الجهاز | شغّل `./extract-files.sh` من `device/samsung/milletwifi` |
| `Unable to find helper script` | غياب `tools/extract-utils` الخاص بـ Pixel Experience Plus | شغّل داخل شجرة مصدر متزامَنة |
| أخطاء بناء تتعلق بـ `msm8226-common` | غياب التبعية الشقيقة | زامن `android_device_samsung_msm8226-common` وفق the device manifest |
| تخطيط أقسام خاطئ عند الإقلاع | عدم تطابق fstab/`BOARD_*PARTITION_SIZE` مع firmware الجهاز | قارن `rootdir/etc/fstab.qcom` و`BoardConfigCommon.mk` مع SKU المستهدف |

</div>
