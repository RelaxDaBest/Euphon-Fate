---
description: Known Issues & Fixes
---

# 🔧 Common Fixes

---

## 🔵 Blue Screen: Security Violation

If you get a blue screen saying <mark style="color:red;">**Verification failed: (0x1A) Security Violation**</mark>, follow these steps:

1\. Press <mark style="color:green;">**Enter**</mark> on <mark style="color:blue;">**OK**</mark> → press <mark style="color:yellow;">**any key**</mark> to enter MOK Management.

2\. Select <mark style="color:purple;">**Enroll key from disk**</mark> → select your EFI volume (<mark style="color:blue;">**FS0:**</mark>).

3\. Navigate to <mark style="color:orange;">**EFI**</mark> → <mark style="color:orange;">**OEM**</mark> → <mark style="color:yellow;">**oem-mok.cer**</mark>.

4\. Select <mark style="color:green;">**Continue**</mark> → <mark style="color:green;">**Yes**</mark>. If asked for a PIN, type <mark style="color:red;">**1234**</mark>.

5\. Click <mark style="color:blue;">**Reboot**</mark>.

{% hint style="warning" %}
If the <mark style="color:red;">**Security Violation**</mark> appears in **BIOS style** before the blue MOK screen loads: open <mark style="color:blue;">**BIOS**</mark> → <mark style="color:purple;">**Secure Boot**</mark> → set Mode to <mark style="color:green;">**Standard**</mark> (*Restore Factory Keys* / enable *Allow Microsoft 3rd Party UEFI CA*), or temporarily set <mark style="color:red;">**Secure Boot = Disabled**</mark>.
{% endhint %}

---

## 🔒 Please Turn Off BitLocker!

If you see <mark style="color:red;">**Please turn off Bitlocker!**</mark>, your drive is still encrypted.

1\. Open <mark style="color:blue;">**CMD as Administrator**</mark>.

2\. Run the following command:

```
manage-bde -off C:
```

3\. <mark style="color:yellow;">**Wait**</mark> until decryption reaches <mark style="color:green;">**0%**</mark>.

{% hint style="info" %}
You can also disable it via <mark style="color:purple;">**Windows Settings**</mark> → <mark style="color:orange;">**Device Encryption**</mark> → <mark style="color:red;">**Off**</mark>.
{% endhint %}

---

## 🛡️ Please Turn On HVCI and VBS!!!

If you see <mark style="color:red;">**Please turn on HVCI and VBS!!!**</mark>, you need to enable virtualization features.

1\. Open your <mark style="color:blue;">**BIOS**</mark>.

2\. Enable <mark style="color:yellow;">**SVM / VT-x**</mark> and <mark style="color:yellow;">**IOMMU / VT-d**</mark>.

3\. Boot into Windows. Open <mark style="color:red;">**Windows Security**</mark> → <mark style="color:purple;">**Device Security**</mark> → <mark style="color:orange;">**Core Isolation**</mark>.

4\. Turn <mark style="color:green;">**Memory Integrity**</mark> to <mark style="color:green;">**On**</mark>.

5\. <mark style="color:blue;">**Reboot**</mark> once before running the loader.

---

## 💀 Stuck / Boot Issue After Spoof (WinRE Recovery)

If your PC is <mark style="color:red;">**stuck**</mark> or won't boot properly after applying a spoof:

#### <mark style="color:green;">Option 1 — BIOS Fix</mark>

1\. Enter your <mark style="color:blue;">**BIOS**</mark>.

2\. Go to <mark style="color:purple;">**Boot Priority**</mark>.

3\. Move <mark style="color:yellow;">**Windows Boot Manager**</mark> back to <mark style="color:green;">**#1**</mark>.

#### <mark style="color:green;">Option 2 — WinRE Command Prompt</mark>

1\. Boot into <mark style="color:orange;">**Windows Recovery Environment**</mark>.

2\. Open <mark style="color:blue;">**Command Prompt**</mark> and run:

```
mountvol S: /S
rmdir /S /Q S:\\EFI\\OEM
bcdedit /deletevalue {fwbootmgr} bootsequence
bcdedit /set {fwbootmgr} displayorder {bootmgr} /addfirst
```

3\. <mark style="color:green;">**Continue to Windows**</mark>.

4\. Open the loader and run <mark style="color:red;">**Revert Serials**</mark>.

5\. If sending logs to support, also click <mark style="color:yellow;">**Dump Info**</mark>.

{% hint style="info" %}
Still having a problem? Feel free to [contact us](https://discord.gg/euphonrip) on Discord.
{% endhint %}
