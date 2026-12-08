<!-- SPDX-License-Identifier: Apache-2.0 -->

# Hardware bring-up — android_device_samsung_milletwifi-common

<a id="english"></a>
## English

This checklist covers verification steps that could not be executed during documentation because no physical device was attached. Every command below is **not executed**; run them only on hardware you are prepared to wipe.

## Preconditions

- Unlocked bootloader on a `milletwifi` device.
- Bootable image set built from the full tree (`milletwifi` device tree + this common tree + `msm8226-common` + kernel + vendor blobs).
- `adb`/`fastboot` from Android SDK platform-tools.

## First-boot verification (not executed)

```bash
adb shell getprop ro.build.fingerprint     # expect samsung/milletwifixx/milletwifi:5.1.1/...
adb shell getprop ro.product.model         # expect SM-T330
adb shell getprop wifi.interface           # expect wlan0
adb shell cat /proc/swaps                  # expect zram0 swap entry
adb shell getenforce                       # expect Enforcing
```

## Storage and fstab checks (not executed)

```bash
adb shell cat /proc/mounts | grep -E 'system|data|cache|efs|persist'
adb shell df -h /data
```

Expected: `/data` mounted with `encryptable=footer` metadata reservation (128 MiB reserved on this branch) and zram swap active at 50% of RAM.

## Audio and media checks (not executed)

- Play audio through speaker and headset paths; verify mixer paths apply (`vendor/etc/mixer_paths.xml`).
- Record via microphone; verify `audio_effects.xml` fluence properties take effect.
- Exercise camera HAL via `libshim_sr130pc20` shim and `mm-qcamera-daemon`.

## Radio checks (not executed)

The device is Wi-Fi-only; the single-SIM radio configuration exists for the millet family. Verify `rild` starts (`adb shell getprop init.svc.rild`) and `android.hardware.radio@1.1` HIDL service registers, without expecting cellular service on the Wi-Fi SKU.

## SELinux checks (not executed)

```bash
adb shell dmesg | grep avc | tail -20   # expect no repeated denials for hal_ir_default / tee / kernel
```

## Recovery checks (not executed)

Boot to recovery (`adb reboot recovery`) and confirm the swipe-based UI appears with mdpi layout and `fstab.qcom` mounts.

---

<a id="arabic"></a>

<div dir="rtl" lang="ar">

## العربية

تغطي قائمة التحقق هذه الخطوات التي تعذّر تنفيذها أثناء كتابة الوثائق لعدم توصيل أي جهاز فعلي. كل أمر أدناه **غير منفَّذ**؛ شغّله فقط على عتاد مستعد لمسحه.

## المتطلبات المسبقة

- مُحمِّل إقلاع مفتوح على جهاز `milletwifi`.
- مجموعة صور قابلة للإقلاع مبنية من الشجرة الكاملة (شجرة `milletwifi` + هذه الشجرة المشتركة + `msm8226-common` + النواة + ملفات المورد).
- `adb`/`fastboot` من Android SDK platform-tools.

## التحقق من أول إقلاع (غير منفَّذ)

```bash
adb shell getprop ro.build.fingerprint     # المتوقع samsung/milletwifixx/milletwifi:5.1.1/...
adb shell getprop ro.product.model         # المتوقع SM-T330
adb shell getprop wifi.interface           # المتوقع wlan0
adb shell cat /proc/swaps                  # المتوقع سطر swap لـ zram0
adb shell getenforce                       # المتوقع Enforcing
```

## فحوصات التخزين وfstab (غير منفَّذة)

```bash
adb shell cat /proc/mounts | grep -E 'system|data|cache|efs|persist'
adb shell df -h /data
```

المتوقع: تركيب `/data` مع حجز بيانات `encryptable=footer` الوصفية (‏128 ميغابايت محجوزة في هذا الفرع) ومبادلة zram نشطة بنسبة 50% من RAM.

## فحوصات الصوت والوسائط (غير منفَّذة)

- شغّل الصوت عبر مساري مكبر الصوت والسماعة؛ وتحقق من تطبيق مسارات المزج (`vendor/etc/mixer_paths.xml`).
- سجّل عبر الميكروفون؛ وتحقق من سريان خصائص fluence في `audio_effects.xml`.
- مرّن HAL الكاميرا عبر مكتبة التجسير `libshim_sr130pc20` و`mm-qcamera-daemon`.

## فحوصات الراديو (غير منفَّذة)

الجهاز Wi-Fi فقط؛ وتوجد تهيئة راديو SIM واحدة لعائلة millet. تحقق من بدء `rild` (`adb shell getprop init.svc.rild)` ومن تسجيل خدمة `android.hardware.radio@1.1` بنمط HIDL، دون توقع خدمة خلوية على نسخة Wi-Fi.

## فحوصات SELinux (غير منفَّذة)

```bash
adb shell dmesg | grep avc | tail -20   # المتوقع عدم تكرار رفضات hal_ir_default / tee / kernel
```

## فحوصات الاسترداد (غير منفَّذة)

أقلع إلى الاسترداد (`adb reboot recovery`) وأكّد ظهور واجهة السحب بتخطيط mdpi وتركيبات `fstab.qcom`.

</div>
