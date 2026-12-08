<!-- SPDX-License-Identifier: Apache-2.0 -->

# Contributing — android_device_samsung_milletwifi-common

<a id="english"></a>
## English

## How to contribute

Submit changes as pull requests to the GitHub repository (`github.com/mohammed-abdelghani/android_device_samsung_milletwifi-common`), targeting `lineage-18.1`.

## Change guidelines

- This is a shared tree: changes here affect every milletwifi device. Prefer device-specific changes in the per-device repository.
- Keep `fstab.qcom`, partition sizes in `BoardConfigCommon.mk`, and kernel command-line parameters consistent with the actual eMMC layout of the target SKU.
- Do not commit generated vendor files or blobs; `common-proprietary-files.txt` is the only blob manifest.
- Preserve file-header license conventions; new native code files should carry the same BSD-3-Clause header style used by `init/init_millet.cpp` where applicable, or Apache-2.0.
- Run `scripts/check-docs.sh` before submitting documentation changes.

## Commit style

Follow the existing history: short imperative subjects such as `fstab: reserve metadata space on /data for Android 11`.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## كيفية المساهمة

قدّم التغييرات كطلبات سحب إلى مستودع GitHub (`github.com/mohammed-abdelghani/android_device_samsung_milletwifi-common`) مستهدفًا فرع `lineage-18.1`.

## إرشادات التغيير

- هذه شجرة مشتركة: فالتغييرات هنا تؤثر في كل أجهزة milletwifi. فضّل التغييرات الخاصة بجهاز في مستودع الجهاز.
- حافظ على اتساق `fstab.qcom` وأحجام الأقسام في `BoardConfigCommon.mk` ومعاملات سطر أوامر النواة مع تخطيط eMMC الفعلي للـ SKU المستهدف.
- لا تُودِع ملفات المورد المولّدة أو blobs؛ فـ `common-proprietary-files.txt` هو بيان blobs الوحيد.
- حافظ على اصطلاحات رؤوس التراخيص؛ ويجب أن تحمل ملفات الشيفرة الأصلية الجديدة ترويسة BSD-3-Clause نفسها المستخدمة في `init/init_millet.cpp` حيث ينطبق، أو Apache-2.0.
- شغّل `scripts/check-docs.sh` قبل إرسال تغييرات الوثائق.

## أسلوب الالتزامات

اتبع السجل الحالي: عناوين أمرية قصيرة مثل `fstab: reserve metadata space on /data for Android 11`.

</div>
