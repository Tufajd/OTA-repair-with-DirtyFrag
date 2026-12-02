<div align="center">

# OTA repair with DirtyFrag

**Reference: restoring OTA/FOTA after kernel injection via DirtyFrag (and its forks)**

[🇷🇺 Русский](README.md) · [🇬🇧 English](README.en.md) · [🇪🇸 Español](README.es.md)

</div>

---

> [!WARNING]
> **The patcher may stop working if you install updates.**
> An OTA update may raise the bootloader version (on the tested device — U5 → S6). Not every OTA bumps the bootloader revision. If you still need the patcher, check compatibility first — and only then update.

---

## What this is

A reference cheat-sheet for the case where your OTA updates stopped working after kernel injection via **DirtyFrag** (or its forks). It covers how to restore the OTA/FOTA packages **directly from within the running system**, without reflashing — and what to do if that fails.

---

## Navigation cards

| | Step | What it does |
|:--:|---|---|
| ⚡ | [Quickly re-enable OTA packages](#1-quickly-re-enable-ota-packages) | Enable all OTA/FOTA packages |
| 🧩 | [“Package not found” error](#2-package-not-found-error) | Restore the removed system APK |
| ✅ | [Verify packages](#3-verify-packages) | Make sure everything is in place |
| 🔄 | [Reboot](#4-reboot) | System and OTA validation |
| 🆘 | [If it didn’t help](#5-if-it-didnt-help) | Smart Switch / Odin |

---

## 1. Quickly re-enable OTA packages

Connect the phone over ADB and enable all packages responsible for OTA/FOTA:

```bash
adb shell pm enable --user 0 com.sec.android.soagent
adb shell pm enable --user 0 com.wssyncmldm
adb shell pm enable --user 0 com.samsung.android.app.updatecenter
adb shell pm enable --user 0 com.sec.android.app.updater
adb shell pm enable --user 0 com.samsung.sdm
```

`com.samsung.sdm` is a spare package — enable it just in case.

This activates all the packages needed for OTA/FOTA. This list comes from the tested device: the presence and names of the packages may vary between One UI firmware versions and regions.

---

## 2. “Package not found” error

If a huge **Java log** shows up, then in 60–70% of cases it contains the error that the package was not found. The fix:

```bash
adb shell cmd package install-existing com.wssyncmldm
```

Why this works: most likely the script simply **removes the app** to prevent updates. But the app should be restored, since it lives in the system partition.

If it didn’t install — flash the kernel / stock firmware. Or try to find the APK package separately, but that is unlikely to succeed.

---

## 3. Verify packages

After installing, check that the packages are in place.

System packages:

```bash
adb shell pm list packages -s | grep -iE "wssyncmldm|sdm|updater|soagent"
```

Enabled packages:

```bash
adb shell pm list packages -e | grep -iE "wssyncmldm|soagent|updatecenter|sdm"
```

If every package we enabled/installed shows up, the estimated success rate is about **80%** (the author’s rough estimate on the tested device, not a statistical measurement).

---

## 4. Reboot

> [!CAUTION]
> **The next step is critical.**

Once package verification is complete, reboot the device.

> [!WARNING]
> You may get a bootloop once or twice, or a long boot on the **“Samsung Galaxy Knox”** splash — due to the re-validation of the system and the OTA check. This behavior was observed on the tested device; it is not guaranteed on other devices. Give the device time.

Once the device has rebooted successfully, try installing the update.

---

## 5. If it didn’t help

If the update won’t install and throws errors — the only ways out are:

- **Smart Switch**
- **Odin** + stock firmware

---

## Tested

Tested on **Samsung Galaxy S26, One UI 9** — the update with the **November 2026** security patch. Validation passed and the update downloaded.

> [!IMPORTANT]
> On the tested device the update raised the bootloader **U5 → S6**; the exploit may stop working because of it.
