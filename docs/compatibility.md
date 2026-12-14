# Compatibility and prerequisites

[Back to the guide](../README.md)

## Tested setup

| Component | Tested value |
| --- | --- |
| Vehicle | Suzuki Swift GLX |
| Head unit's displayed model | SUZUKI |
| Model reported through Android properties | PX5 |
| Processor/platform | Rockchip RK3368 |
| Android version | 10 |
| MCU version supplied by the owner | MTCH_HZC4_V3.95_1 |
| MCU timestamp supplied by the owner | Nov 2 2022, 09:32:25 |
| Screen | 1024 × 600 |
| Receiver | Open Headunit 4.2.0 |
| Phone | Samsung Galaxy A55 |
| Wireless topology | A55 hotspot → head unit as Wi-Fi client |
| Android Auto version on phone | Not recorded |
| Phone Android / One UI version | Not recorded |
| Vehicle model year | Not recorded |

The head unit build string supplied during diagnosis began with `rk3368-userdebug 10 QQ2A.200305.004.A1`. Exact firmware identity was not independently archived.

These are identifiers for comparison, not firmware download instructions. Do not install firmware simply because it mentions PX5 or RK3368.

## Check your unit

Open the car screen's **Settings → About device / System information**. Record its Android version, platform, and MCU version. A Suzuki badge alone does not establish that two head units use the same hardware.

An Android Auto-compatible phone does not make every car screen an Android Auto receiver. The head unit must run a receiver app or have supported native receiver hardware.

The upstream project documents Android 5.0+ for its Play Store build and Android 4.1+ for GitHub builds. That is an app installation baseline, not proof that every device's USB, Bluetooth, and video implementation works.

## Installation paths

| Situation | Next step |
| --- | --- |
| Apps can be installed from USB storage or a browser | Follow the normal installation guide |
| App installation is blocked by the vendor | Identify the exact restriction; consult the vendor |
| The unit is a closed infotainment system without Android app installation | This guide may not apply |
| USB works but wireless does not | Keep USB working and troubleshoot wireless separately |

## Wireless expectations

We confirmed the phone-hotspot method with a manually started Android Auto server. We did not confirm automatic native Bluetooth handshaking.

The app displayed a warning about 2.4 GHz performance. Treat lag or stutters as a reason to compare with USB. No 5 GHz compatibility or sustained bandwidth benchmark was recorded.

## Community reports

A useful report includes the MCU family, Android version, receiver version, phone model, Android Auto version, connection method, and observed outcome.

Do not include your unit's serial number, phone serial/IMEI, VIN, Bluetooth MAC address, hotspot name/password, or account details.
