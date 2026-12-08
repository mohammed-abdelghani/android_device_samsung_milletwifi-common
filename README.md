<!-- SPDX-License-Identifier: Apache-2.0 -->

# android_device_samsung_milletwifi-common

<a id="english"></a>
## English

Shared device configuration for Samsung Galaxy Tab 4 (millet) devices on LineageOS 18.1.

[العربية](#arabic)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

## Overview

This repository is the common (shared) device tree for the Samsung Galaxy Tab 4 family, internally named `milletwifi-common`. It is consumed by per-device trees such as `android_device_samsung_milletwifi` and holds everything the devices share: board configuration (`BoardConfigCommon.mk`), product contents (`millet.mk`), audio and media configuration, keylayouts, recovery settings, SELinux additions, init hooks, library shims, system properties, the proprietary blob list, and the extraction scripts.

It builds on `device/samsung/msm8226-common` (per `lineage.dependencies`) and the milletwifi kernel repository. The branch tracks LineageOS 18.1 (Android 11).

## Status and verification scope

- Verified in this repository: file contents, `bash -n` script syntax, and the diff between `main` and `lineage-18.1` (two fstab commits ahead).
- Not verified: a full build (requires the synced LineageOS tree, the `msm8226-common` tree, the kernel tree, and extracted vendor blobs) and any on-device test. No hardware was attached.

## Features

- Shared board configuration: kernel image/cmdline, boot image layout, partition sizes, display density.
- Audio policy, mixer paths, media profiles, and codec configuration for MSM8226.
- Radio (single-SIM) configuration and HIDL manifests for radio, light, and LineageOS live-display features.
- SELinux additions covering firmware partitions, TEE SPI data, and a kernel UART workaround.
- Zram-backed swap tuning and low-RAM properties for the 1.5 GB device.
- Proprietary blob manifest with pinned SHA-1 hashes.

See [docs/01-architecture.md](docs/01-architecture.md) for component roles.

## Architecture

```
+---------------------+     +--------------------------+     +----------------------+
| Per-device tree     | --> |  milletwifi-common       | --> | msm8226-common       |
| (e.g. milletwifi)   |     |  (this repository)       |     | (BoardConfig, radio) |
+---------------------+     +--------------------------+     +----------------------+
          |                            |                              |
          v                            v                              v
   product makefiles            shared config, blobs,          base MSM8226
   + overlays                   audio/media/sepolicy          platform files
```

This repository is the middle layer: device trees inherit `millet.mk` and `BoardConfigCommon.mk` from it, while it in turn inherits from `msm8226-common`.

## Devices

| Device (codename / model) | SoC | Architecture | DTS file (kernel repo) | defconfig (kernel repo) | UART / console | Storage | Build verified | Runtime verified | Hardware status |
| ------------------------- | --- | ------------ | ---------------------- | ----------------------- | -------------- | ------- | -------------- | ---------------- | --------------- |
| milletwifi / SM-T330 (Tab 4 8.0 Wi-Fi); millet family shared | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` (SKU variants r00–r05) | `arch/arm/configs/lineage_milletwifi_defconfig` | Not documented in this repository | eMMC | No — full tree not available | No — no emulator target | Not tested on hardware |

## Getting started

Place this repository at `device/samsung/milletwifi-common` inside a synced LineageOS 18.1 tree, alongside the per-device tree and the kernel repository (see `lineage.dependencies`). The extraction scripts must run from a device tree directory, not from this common tree:

```bash
# From device/samsung/milletwifi (the device tree):
./extract-files.sh            # pulls blobs via adb, or pass an expanded ROM path
./setup-makefiles.sh          # regenerates vendor makefiles without a device
```

Both chain into this tree's `extract-files.sh`/`setup-makefiles.sh`, which require `DEVICE_COMMON`, `DEVICE`, and `VENDOR` environment variables set by the caller and `tools/extract-utils/extract_utils.sh` from the source tree. A full image build was not executed for this documentation.

## Repository layout

```
android_device_samsung_milletwifi-common/
├── BoardConfigCommon.mk      # shared board configuration
├── millet.mk                 # shared product contents
├── Android.mk / Android.bp   # build inclusion guard (TARGET_DEVICE=milletwifi)
├── manifest.xml              # HIDL: light 2.0, livedisplay 2.0
├── system.prop               # system/vendor properties
├── common-proprietary-files.txt  # blob list with pinned hashes
├── extract-files.sh / setup-makefiles.sh  # blob extraction / makefile generation
├── audio/                    # audio policy, mixer paths, platform info
├── bluetooth/                # bdroid build config header
├── configs/                  # media profiles, codec performance, sensors, thermal
├── include/                  # C headers for init/power HAL
├── init/                     # init_millet.cpp vendor property hook (BSD-3)
├── keylayout/                # gpio-keys, touchkey, touchscreen layouts
├── libshims/                 # binder and camera library shims
├── overlay/ overlay-lineage/ # resource overlays
├── power/                    # power HAL extension (power_ext.c)
├── radio/single/             # single-SIM radio config + manifest
├── recovery/                 # custom recovery keymapping
├── rootdir/etc/              # fstab.qcom, init.target.rc
├── sepolicy/                 # vendor SELinux additions
├── docs/ scripts/            # documentation and tooling
└── LICENSE                   # Apache-2.0 license text
```

## Customizing shared configuration

Changes that affect all milletwifi devices belong here; device-specific changes belong in the per-device tree. Key entry points: `BoardConfigCommon.mk` (hardware abstraction), `millet.mk` (packages and copy files), `system.prop` (runtime properties), `rootdir/etc/fstab.qcom` (partition mounting), and `sepolicy/` (SELinux).

## Known limitations

- Requires `android_device_samsung_msm8226-common`, which is not part of this workspace; builds fail without it.
- Proprietary blobs must be extracted on a running device or from an expanded ROM; the blob list pins specific Samsung firmware versions.
- The vendor security patch property is set to `2017-08-01`; current patch level is unverified.
- `main` is two fstab commits behind `lineage-18.1`.

## Safety and disclaimer

Editing `fstab.qcom`, partition sizes, or boot-image parameters can make the device unbootable. Flashing requires an unlocked bootloader and wipes user data; AVB may reject modified images. No command touching physical hardware was executed during documentation. Proceed at your own risk.

## Documentation index

| Document | Description |
| -------- | ----------- |
| [docs/01-architecture.md](docs/01-architecture.md) | Role of each component in the shared device configuration |
| [docs/03-building.md](docs/03-building.md) | Source-tree placement, blob extraction, and build entry points |
| [docs/06-device-tree-and-config-reference.md](docs/06-device-tree-and-config-reference.md) | Reference for BoardConfigCommon, millet.mk, fstab, system.prop, sepolicy |
| [docs/09-hardware-bring-up.md](docs/09-hardware-bring-up.md) | Unexecuted checklist for verifying on real hardware |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute changes and submit patches |
| [SECURITY.md](SECURITY.md) | How to report security issues |
| [NOTICE](NOTICE) | Copyright and attribution notices |

## Contributing and security reporting

Contributions are submitted as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_device_samsung_milletwifi-common`). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).

## License

Code is licensed under Apache-2.0 (see [LICENSE](LICENSE)); `init/init_millet.cpp` carries a BSD-3-Clause header. Proprietary blobs listed in `common-proprietary-files.txt` are Samsung binaries governed by their own terms and are not covered by this license. Kernel components carry GPL-2.0 obligations when distributed; no legal review has been performed.

## Credits

LineageOS and CyanogenMod projects per file headers; Samsung for device firmware and blobs; The Linux Foundation for the init hook license lineage.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

تهيئة أجهزة مشتركة (Common Device Configuration) لأجهزة Samsung Galaxy Tab 4 (‏millet‏) على LineageOS 18.1.

[English](#english)

## نظرة عامة

هذا المستودع هو شجرة الأجهزة المشتركة لعائلة Samsung Galaxy Tab 4، باسمها الداخلي `milletwifi-common`. تستهلكه أشجار الأجهزة الفردية مثل `android_device_samsung_milletwifi`، ويضم كل ما تتشاركه الأجهزة: تهيئة اللوحة (`BoardConfigCommon.mk`)، ومحتويات المنتج (`millet.mk`)، وتهيئة الصوت والوسائط، وتخطيطات المفاتيح، وإعدادات الاسترداد، وإضافات SELinux، وخطافات init، ومكتبات التجسير (shims)، وخصائص النظام، وقائمة الملفات الثنائية المملوكة، وسكربتات الاستخراج.

يبني على `device/samsung/msm8226-common` (وفق `lineage.dependencies`) وعلى مستودع نواة milletwifi. الفرع يتتبع LineageOS 18.1 (أندرويد 11).

## حالة المشروع ونطاق التحقق

- تم التحقق في هذا المستودع: محتويات الملفات، وسلامة بناء السكربتات (`bash -n`)، والفرق بين `main` و`lineage-18.1` (متقدّم بcommitين خاصين بـ fstab).
- لم يتم التحقق من: بناء كامل (يتطلب شجرة LineageOS متزامَنة وشجرة `msm8226-common` وشجرة النواة وملفات المورد المستخرجة)، وأي اختبار على جهاز. لم يُوصَل عتاد.

## المزايا

- تهيئة لوحة مشتركة: صورة النواة وسطر الأوامر، وتخطيط صورة الإقلاع، وأحجام الأقسام، وكثافة الشاشة.
- سياسة صوت ومزج مسارات وملفات وسائط وتهيئة مرمّزات لـ MSM8226.
- تهيئة راديو (شريحة SIM واحدة) وبيانات HIDL للراديو والإضاءة وميزات LiveDisplay من LineageOS.
- إضافات SELinux تغطي أقسام البرنامج الثابت وبيانات TEE SPI وحل بديل لنواة UART.
- ضبط zram والخصائص منخفضة الذاكرة (low-RAM) للجهاز ذا الـ 1.5 جيجابايت.
- بيان blobs مملوكة ببصمات SHA-1 مثبتة.

راجع [docs/01-architecture.md](docs/01-architecture.md) لأدوار المكوّنات.

## المعمارية

```
+---------------------+     +--------------------------+     +----------------------+
| Per-device tree     | --> |  milletwifi-common       | --> | msm8226-common       |
| (e.g. milletwifi)   |     |  (this repository)       |     | (BoardConfig, radio) |
+---------------------+     +--------------------------+     +----------------------+
          |                            |                              |
          v                            v                              v
   product makefiles            shared config, blobs,          base MSM8226
   + overlays                   audio/media/sepolicy          platform files
```

هذا المستودع هو الطبقة الوسطى: أشجار الأجهزة ترث `millet.mk` و`BoardConfigCommon.mk` منه، وهو بدوره يرث من `msm8226-common`.

## الأجهزة

| الجهاز (الاسم الرمزي / الطراز) | المعالج | المعمارية | ملف DTS (مستودع النواة) | defconfig (مستودع النواة) | UART / وحدة التحكم | التخزين | التحقق من البناء | التحقق من التشغيل | حالة العتاد الفعلي |
| ----------------------------- | ------ | --------- | ---------------------- | ------------------------ | ------------------ | ------- | ---------------- | ----------------- | ----------------- |
| milletwifi / SM-T330 (‏Tab 4 8.0 Wi-Fi)؛ ‏مشترك لعائلة millet | Qualcomm MSM8226 (Snapdragon 400) | ARM | `arch/arm/boot/dts/msm8226/msm8226-sec-milletwifieur-r00.dts` (‏متغيرات SKU‏ r00–r05) | `arch/arm/configs/lineage_milletwifi_defconfig` | غير موثّق في هذا المستودع | eMMC | لا — الشجرة الكاملة غير متوفرة | لا — لا يوجد هدف محاكاة | لم يُختبر على عتاد فعلي |

## البدء السريع

ضع هذا المستودع في المسار `device/samsung/milletwifi-common` داخل شجرة LineageOS 18.1 متزامَنة، بجانب شجرة الجهاز ومستودع النواة (راجع `lineage.dependencies`). يجب تشغيل سكربتات الاستخراج من مجلد شجرة الجهاز وليس من هذه الشجرة المشتركة:

```bash
# من داخل device/samsung/milletwifi (شجرة الجهاز):
./extract-files.sh            # يسحب blobs عبر adb، أو مرّر مسار ROM مفكوكًا
./setup-makefiles.sh          # يعيد توليد ملفات makefiles للمورد دون جهاز
```

كلاهما يتصل بـ `extract-files.sh`/`setup-makefiles.sh` في هذه الشجرة، والتي تتطلب متغيرات البيئة `DEVICE_COMMON` و`DEVICE` و`VENDOR` يضبطها المستدعي، والأداة `tools/extract-utils/extract_utils.sh` من شجرة المصدر. لم يُنفَّذ بناء صورة كاملة لأجل هذه الوثائق.

## هيكل المستودع

```
android_device_samsung_milletwifi-common/
├── BoardConfigCommon.mk      # تهيئة اللوحة المشتركة
├── millet.mk                 # محتويات المنتج المشتركة
├── Android.mk / Android.bp   # حارس البناء (‏TARGET_DEVICE=milletwifi)
├── manifest.xml              # ‏HIDL: إضاءة 2.0، livedisplay 2.0
├── system.prop               # خصائص النظام/المورد
├── common-proprietary-files.txt  # قائمة blobs ببصمات مثبتة
├── extract-files.sh / setup-makefiles.sh  # استخراج blobs / توليد makefiles
├── audio/                    # سياسة الصوت، مسارات المزج، معلومات المنصة
├── bluetooth/                # ترويسة تهيئة bdroid
├── configs/                  # ملفات وسائط، أداء مرمّزات، حساسات، حراري
├── include/                  # ترويسات C لـ init وpower HAL
├── init/                     # خطاف خصائص البائع init_millet.cpp (‏BSD-3)
├── keylayout/                # تخطيطات gpio-keys واللمس
├── libshims/                 # مكتبات تجسير binder والكاميرا
├── overlay/ overlay-lineage/ # تراكبات الموارد
├── power/                    # امتداد power HAL (‏power_ext.c)
├── radio/single/             # تهيئة راديو SIM واحدة + manifest
├── recovery/                 # تعيين مفاتيح الاسترداد المخصص
├── rootdir/etc/              # ‏fstab.qcom، init.target.rc
├── sepolicy/                 # إضافات SELinux للبائع
├── docs/ scripts/            # الوثائق والأدوات
└── LICENSE                   # رخصة Apache-2.0
```

## تخصيص التهيئة المشتركة

التغييرات المؤثرة في كل أجهزة milletwifi تنتمي إلى هنا؛ وتغييرات الجهاز المحدد تنتمي إلى شجرة الجهاز. نقاط الدخول الرئيسية: `BoardConfigCommon.mk` (تجريد العتاد)، `millet.mk` (الحزم وملفات النسخ)، `system.prop` (خصائص وقت التشغيل)، `rootdir/etc/fstab.qcom` (تركيب الأقسام)، و`sepolicy/` (SELinux).

## القيود المعروفة

- يتطلب `android_device_samsung_msm8226-common` وهو غير موجود في مساحة العمل هذه؛ وتفشل عمليات البناء دونه.
- يجب استخراج الملفات الثنائية المملوكة من جهاز يعمل أو ROM مفكوك؛ وقائمة blobs تثبّت إصدارات firmware محددة من Samsung.
- خاصية تصحيح أمان المورد مضبوطة على `2017-08-01`؛ مستوى التصحيح الحالي غير متحقق منه.
- فرع `main` متأخر عن `lineage-18.1` بcommitين في fstab.

## السلامة وإخلاء المسؤولية

تعديل `fstab.qcom` أو أحجام الأقسام أو معاملات صورة الإقلاع قد يجعل الجهاز غير قابل للإقلاع. الفلاش يتطلب مُحمِّل إقلاع مفتوحًا ويمسح بيانات المستخدم؛ وقد يرفض AVB الصور المعدّلة. لم يُنفَّذ أي أمر يمس عتادًا فعليًا أثناء كتابة الوثائق. تابع على مسؤوليتك الخاصة.

## فهرس الوثائق

| الوثيقة | الوصف |
| ------- | ----- |
| [docs/01-architecture.md](docs/01-architecture.md) | دور كل مكوّن في التهيئة المشتركة لأجهزة الجهاز |
| [docs/03-building.md](docs/03-building.md) | مواضع شجرة المصدر، واستخراج blobs، ونقاط البناء |
| [docs/06-device-tree-and-config-reference.md](docs/06-device-tree-and-config-reference.md) | مرجع BoardConfigCommon وmillet.mk وfstab وsystem.prop وsepolicy |
| [docs/09-hardware-bring-up.md](docs/09-hardware-bring-up.md) | قائمة تحقق غير منفَّذة للتحقق على عتاد حقيقي |
| [CONTRIBUTING.md](CONTRIBUTING.md) | كيفية المساهمة وإرسال التصحيحات |
| [SECURITY.md](SECURITY.md) | كيفية الإبلاغ عن الثغرات الأمنية |
| [NOTICE](NOTICE) | إشعارات حقوق النشر والإسناد |

## المساهمة والإبلاغ الأمني

تُقدَّم المساهمات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_device_samsung_milletwifi-common`). راجع [CONTRIBUTING.md](CONTRIBUTING.md) و[SECURITY.md](SECURITY.md).

## الترخيص

الشيفرة مرخّصة بـ Apache-2.0 (راجع [LICENSE](LICENSE))؛ ويحمل `init/init_millet.cpp` ترويسة BSD-3-Clause. الملفات الثنائية المملوكة المدرجة في `common-proprietary-files.txt` ثنائيات Samsung تخضع لشروطها الخاصة ولا يشملها هذا الترخيص. ومكوّنات النواة تحمل التزامات GPL-2.0 عند التوزيع؛ ولم تتم مراجعة قانونية.

## الاعتمادات

مشروعا LineageOS وCyanogenMod وفق رؤوس الملفات؛ وSamsung لبرنامجها الثنائي وملفات blobs؛ ومؤسسة Linux لأصل ترخيص خطاف init.

</div>
