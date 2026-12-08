<!-- SPDX-License-Identifier: Apache-2.0 -->

# Security Policy — android_device_samsung_milletwifi-common

<a id="english"></a>
## English

## Reporting a vulnerability

Report suspected security issues privately via a GitHub security advisory on this repository, or through the maintainer's GitHub profile. Do not open public issues for unpatched vulnerabilities.

Include affected files/components, reproduction steps, and impact. This tree ships SELinux additions (`sepolicy/`) and a vendor init library; policy-weakening and property-injection issues are in scope. Kernel issues belong to the kernel repository; AOSP/Pixel Experience Plus framework issues to upstream.

## Scope notes

- `sepolicy/common/*.te` and `file_contexts` changes that broaden access are security-relevant.
- `system.prop` and `radio/single/system.prop` set security-relevant properties (e.g., the vendor security patch string); misreporting patch levels is in scope.
- The pinned blob hashes in `common-proprietary-files.txt` are part of the supply-chain trust boundary.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

## الإبلاغ عن ثغرة أمنية

أبلغ عن الثغرات الأمنية المشتبه بها بشكل خاص عبر إشعار أمني (security advisory) على GitHub لهذا المستودع، أو عبر ملف المشرف على GitHub. لا تفتح مشاكل عامة للثغرات غير المُصلَحة.

أرفق الملفات/المكونات المتأثرة وخطوات إعادة الإنتاج والأثر. تضم هذه الشجرة إضافات SELinux (`sepolicy/`) ومكتبة init للبائع؛ ومشاكل إضعاف السياسة وحقن الخصائص مشمولة. مشاكل النواة تتبع مستودع النواة؛ ومشاكل إطار AOSP/Pixel Experience Plus للمنبع.

## ملاحظات النطاق

- تغييرات `sepolicy/common/*.te` و`file_contexts` التي توسّع الوصول أمنية الأهمية.
- `system.prop` و`radio/single/system.prop` يضبطان خصائص أمنية الأهمية (مثل سلسلة تصحيح أمان المورد)؛ وسوء الإبلاغ عن مستويات التصحيح مشمول.
- بصمات blobs المثبتة في `common-proprietary-files.txt` جزء من حدود الثقة في سلسلة التوريد.

</div>
