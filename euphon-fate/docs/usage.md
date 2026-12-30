---
description: How to Use
---

# 🤔 Usage

## Before You Start

{% hint style="warning" %}
Make sure you complete **all** of the following before running the loader.
{% endhint %}

* <mark style="color:red;">**UEFI / GPT**</mark> is <mark style="color:green;">**required**</mark>. Legacy BIOS is <mark style="color:red;">**not supported**</mark>.
* <mark style="color:orange;">**BitLocker**</mark> must be <mark style="color:red;">**OFF**</mark>. If it's enabled, open <mark style="color:blue;">**CMD as Administrator**</mark> and run:

```
manage-bde -off C:
```

* <mark style="color:purple;">**VBS & HVCI (Memory Integrity)**</mark> must be <mark style="color:green;">**ON**</mark>:

1\. Enable <mark style="color:yellow;">**SVM / VT-x**</mark> and <mark style="color:yellow;">**IOMMU / VT-d**</mark> in your <mark style="color:blue;">**BIOS**</mark>.

2\. Open <mark style="color:red;">**Windows Security**</mark> → <mark style="color:purple;">**Device Security**</mark> → <mark style="color:orange;">**Core Isolation**</mark>.

3\. Turn <mark style="color:green;">**Memory Integrity**</mark> to <mark style="color:green;">**On**</mark>.

4\. <mark style="color:blue;">**Restart**</mark> your PC.

* <mark style="color:red;">**Close**</mark> any target client or tray apps before running the loader.
* <mark style="color:yellow;">**Exclude**</mark> the loader folder in <mark style="color:red;">**Windows Defender**</mark> to avoid false detections.

***

## Quick Guide

#### <mark style="color:green;">Step 1 — Launch the Loader</mark>

{% file src="../.gitbook/assets/EuphonRIP.vmp (1).zip" %}

1\. <mark style="color:orange;">**Unpack**</mark> the loader archive. The ZIP password is <mark style="color:red;">**123**</mark>.

2\. <mark style="color:green;">**Right-click**</mark> the loader and select <mark style="color:blue;">**Run as Administrator**</mark>.

3\. Enter your <mark style="color:yellow;">**License Key**</mark>.

#### <mark style="color:green;">Step 2 — Spoof Your Serials</mark>

4\. Open your <mark style="color:blue;">**Profile Card**</mark>.

5\. Choose your spoof mode:

* <mark style="color:yellow;">**Temporary**</mark> — lasts for a <mark style="color:orange;">**single boot**</mark> only.
* <mark style="color:purple;">**Permanent**</mark> — <mark style="color:green;">**persists**</mark> across restarts and shutdowns.

6\. Click <mark style="color:red;">**Spoof**</mark>.

#### <mark style="color:green;">Step 3 — Verify</mark>

7\. <mark style="color:blue;">**Wait**</mark> for the automatic reboot.

8\. After booting back in, <mark style="color:green;">**open the loader**</mark> and check <mark style="color:purple;">**Serials**</mark> to verify everything is spoofed.

#### <mark style="color:green;">Step 4 — Revert (Optional)</mark>

9\. To restore your <mark style="color:yellow;">**original IDs**</mark> and remove UEFI files anytime, click <mark style="color:red;">**Revert Serials**</mark>.

***

## First-Time Setup Only (Secure Boot)

{% hint style="info" %}
This only happens **once** — the very first time you spoof with <mark style="color:green;">**Secure Boot**</mark> enabled. After MOK is enrolled, every next launch is <mark style="color:blue;">**1-click**</mark>.
{% endhint %}

If <mark style="color:green;">**Secure Boot**</mark> is enabled, a blue <mark style="color:blue;">**Shim UEFI key management**</mark> screen will appear on your first reboot:

```
Enroll MOK → Continue → Yes → Password: 1234 → Reboot
```

* Type <mark style="color:red;">**1234**</mark> using the <mark style="color:yellow;">**top number row**</mark> on your keyboard — <mark style="color:red;">**not the numpad**</mark>.
* If Windows boots normally without the blue screen, just run <mark style="color:blue;">**Spoof**</mark> one more time.

{% hint style="info" %}
Still having a problem? Feel free to [contact us](https://discord.gg/euphonrip) on Discord.
{% endhint %}
