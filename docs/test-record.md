# Test record and limits of the evidence

[Back to the guide](../README.md)

## Scope

A hands-on setup session on a Suzuki Swift GLX Android 10 PX5/RK3368 unit with a Galaxy A55. This is one successful device report, not a certification matrix.

## Observed sequence

1. The owner enabled head unit developer access using a vendor-specific Factory settings route.
2. Network ADB initially failed on Windows. Restarting the ADB server from an external PowerShell window restored connection.
3. Android properties reported PX5 and RK3368.
4. Installed packages included ZLINK5 5.4.58, which was disabled by a system service.
5. ZLink was enabled through App info. Startup remained stuck during permission/activation checks.
6. A temporary root ADB session was used to create a missing ZLink cache directory and assign it to that app. ADB was then returned to non-root mode. ZLink still did not produce a working session.
7. The regular Open Headunit 4.2.0 APK was installed from the developer's release.
8. Initial setup and USB permissions were completed.
9. The app received video from the Samsung phone, and the owner confirmed Android Auto was working.
10. A contemplated software-decoding change was discarded after that confirmation.
11. Wireless settings were saved as Headunit Server / Auto / Phone hotspot.
12. After the owner enabled Android Auto's developer menu and started the phone's headunit server, the owner confirmed wireless worked.

## Evidence and limitations

| Observation | Interpretation |
| --- | --- |
| Samsung USB enumeration | Data cable and USB device detection worked |
| Projection logs receiving video frames | A phone-to-receiver projection session existed |
| Owner's USB confirmation | The interface worked on the physical screen |
| Owner's wireless confirmation | Hotspot/server method worked without the cable |
| Gray screenshot | Insufficient on its own to diagnose the actual display |
| Failed video self-test | Did not prevent the reported working session |
| ZLink activation-related exceptions | A startup problem was observed; its root cause was not established |

No clean-room reset/reinstall was performed. Earlier diagnostic changes mean the guide cannot claim a controlled proof that every stock unit will work unchanged.

## Not recorded or separately tested

- Exact Galaxy A55 Android, One UI, and Android Auto versions.
- Vehicle model year.
- Extended-drive stability, thermal behavior, and reconnect after ignition cycles.
- Calling, microphone quality, steering-wheel controls, and reverse-camera interaction.
- Native Bluetooth-triggered wireless Android Auto.
- Other phones, MCU families, or app releases.

The public guide uses generic diagnostic examples. Private serials, addresses, screenshots, and logs are not included.
