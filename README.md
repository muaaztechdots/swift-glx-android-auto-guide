# Suzuki Swift GLX Android Auto Guide

Get Android Auto running on a Suzuki Swift GLX Android head unit using **Open Headunit**—first over USB, then wirelessly through your phone's hotspot.

**Shared by [Techdots](https://techdots.dev/)** · Practical guides from a team that builds digital products, mobile apps, internal platforms, and custom software.

> Tested on one Android 10 PX5/RK3368 head unit with a Samsung Galaxy A55. Both USB and hotspot-based wireless projection worked. This does not establish compatibility with every Swift, model year, or factory stereo.

## Set it up with Codex or Claude

**[Open the detailed AI-assisted setup guide](docs/ai-assisted-setup.md)**

Connect your laptop and head unit to the same trusted Wi-Fi, enable a supported ADB connection, and use a **local Codex or Claude Code desktop session** to help complete setup. The guide includes connection checks, ready-to-copy prompts, permission guidance, and the phone steps you still need to perform.

Codex on Windows was used in the original setup. The Claude instructions are an adaptation and have not been separately tested. Same Wi-Fi alone does not grant device access.

## Start here

1. [Check the tested hardware and requirements](docs/compatibility.md).
2. [Install Open Headunit on the car screen](docs/installation.md).
3. [Connect your phone over USB](docs/usb-setup.md).
4. [Set up wireless through your phone's hotspot](docs/wireless-setup.md).
5. [Fix connection and display problems](docs/troubleshooting.md).

**Already have the app installed?** The working wireless settings were:

| Setting in Open Headunit | Tested value |
| --- | --- |
| Projection platform | Android Auto |
| Connection mode | USB, WiFi |
| Wireless Mode | Headunit Server |
| Server Mode | Auto |
| Connection Method | Phone hotspot |

On the phone, enable Android Auto's developer menu and choose **Start headunit server**. Keep the hotspot on, connect the head unit to it, unplug USB, and tap **WiFi** in Open Headunit.

This is a server-based Wi-Fi setup. It does not establish that fully automatic Bluetooth-triggered wireless Android Auto works on this unit.

## What you need

- An Android-based head unit that can install applications.
- A compatible Android phone with Android Auto available and updated.
- A USB **data** cable for the first test.
- Internet access to obtain the app.
- For the tested wireless method: the phone's mobile hotspot and Android Auto headunit server.

Install the receiver on the **car's head unit**. Android Auto runs on the **phone**. Installing the phone's Android Auto package on the car screen is not the same as installing a receiver.

## Download the tested app

We tested **Open Headunit 4.2.0**:

- [Official 4.2.0 release and assets](https://github.com/andreknieriem/open-headunit/releases/tag/v.4.2.0)
- [Regular APK: com.andrerinas.headunitrevived_4.2.0.apk](https://github.com/andreknieriem/open-headunit/releases/download/v.4.2.0/com.andrerinas.headunitrevived_4.2.0.apk)
- [Upstream project and current documentation](https://github.com/andreknieriem/open-headunit)

Choose the regular APK for this guide. The debug build is unnecessary for normal setup. The APK is linked from its developer's repository; this guide does not redistribute it.

Version 4.2.0 is the tested baseline, not a promise that it will always be the newest or best version. Menu labels can change in later versions.

## What worked, and what remains unverified

| Feature | Result on the tested setup |
| --- | --- |
| USB Android Auto with Galaxy A55 | Confirmed working by the owner |
| Wireless using A55 hotspot + headunit server | Confirmed working by the owner |
| Bluetooth-only Android Auto display | Not the method used; Wi-Fi carries wireless projection |
| Automatic Bluetooth-triggered connection | Not verified |
| Wi-Fi Direct on the tested head unit | App reported failure to create its network |
| Preinstalled ZLINK5 | Found disabled; enabling it did not resolve its startup/activation failure |
| Other phones, head units, or Swift variants | Community testing needed |
| Calls, steering-wheel buttons, microphone quality, and long drives | Not separately validated |

## Do I need root, ADB, or Developer options on the car?

The receiver installation and connection instructions use normal Android app setup. They do not require firmware flashing or permanent root.

During the original troubleshooting session, ADB and temporary root access were used to investigate a separate ZLink problem before Open Headunit was installed. We did **not** repeat the full setup on a pristine head unit afterward. Consequently, we cannot claim a controlled test proving those earlier changes had no effect.

Start with the normal installation guide. If your firmware prevents installation or USB access, report the exact restriction rather than assuming the diagnostic steps are required.

Android Auto's developer menu **on the phone** is required for the tested headunit-server method. That menu is separate from the car's Developer options and the phone's general Android Developer options.

## Daily use

**USB:** open Open Headunit, connect the phone with the data cable, and select the phone if it does not connect automatically.

**Wireless:** turn on the phone hotspot, connect the head unit to it, ensure the phone's headunit server is running, then tap **WiFi** in Open Headunit. Check the server again after a phone restart or Android Auto update. Automatic server startup was not configured or tested.

## Help improve this guide

- [Report compatibility or a setup problem](../../issues/new/choose).
- Read [CONTRIBUTING.md](CONTRIBUTING.md) before posting logs or screenshots.
- See [the test record](docs/test-record.md) for observations and limitations.
- See [references and credits](docs/references.md) for upstream documentation.

## About Techdots

[Techdots](https://techdots.dev/) designs and builds digital products, SaaS platforms, mobile applications, internal tools, and AI integrations.

Have a product or business workflow you want to build? **[Explore Techdots and start a conversation](https://techdots.dev/).**

Techdots is sharing this community guide. Open Headunit is a separate upstream project; credit for its software belongs to its developers and contributors.

## Safety, privacy, and license

Complete setup while parked. Change only settings you understand. Performance varies with hardware, cable quality, wireless conditions, and software versions.

This repository contains documentation, not firmware or activation tools. Do not publish serial numbers, VINs, phone identifiers, Wi-Fi passwords, personal accounts, or unredacted logs.

Documentation is available under the [MIT License](LICENSE). Upstream apps retain their own licenses. This project is not affiliated with Suzuki, Google, Samsung, or the Open Headunit developers.
