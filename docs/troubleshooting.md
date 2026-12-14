# Troubleshooting

[Back to the guide](../README.md)

Change one thing at a time. Record the app version and which connection method you are testing.

## Quick checks

| Symptom | Check first |
| --- | --- |
| Phone only offers charging or file transfer | Select file transfer, open the receiver, and choose the phone under USB |
| USB list shows modem or Wi-Fi hardware | Select the Samsung/Android phone entry |
| No Android Auto prompt | Check the USB access prompt on the head unit |
| WiFi button waits indefinitely | Confirm the phone hotspot, car Wi-Fi connection, and headunit server |
| Wireless stopped after a reboot | Start the phone's headunit server again |
| Wi-Fi Direct creation fails | Use the tested phone-hotspot + Headunit Server method |
| Picture works but sound does not | Check Audio Sink, audio source, and volume |
| Video stutters | Compare USB and wireless before changing decoder settings |
| Remote screenshot is gray | Check the physical car screen before diagnosing a rendering failure |
| ZLink is stuck on startup | This guide uses Open Headunit; ZLink activation was not resolved |

## Phone is detected but projection does not start

USB detection and Android Auto are separate stages. Reopen Open Headunit, select the phone, approve USB access, and inspect the unlocked phone for prompts.

A charging cable may supply power without usable data. In the original test the head unit enumerated a Samsung USB device, which confirmed a data connection.

## Wireless server does not connect

Confirm all three conditions:

1. The head unit is joined to the phone's hotspot.
2. Open Headunit is using Headunit Server / Auto / Phone hotspot.
3. Android Auto's headunit server has actually been started on the phone.

Enabling Android Auto developer mode alone is insufficient. The final **Start headunit server** step was essential in our test.

If Auto still cannot find the server, consult upstream troubleshooting for your app version. Do not reuse someone else's IP address: hotspot addresses change across devices and sessions.

## Video self-test says it failed

Our self-test reported failed clips. The actual phone session nevertheless worked according to the person viewing the head unit.

Do not treat a self-test or screenshot as stronger evidence than a working physical screen. If the display really is broken, note the codec, resolution, and renderer, then consult the upstream [troubleshooting guide](https://github.com/andreknieriem/open-headunit/wiki/Troubleshooting).

Software decoding can use more CPU. It was considered during diagnosis but not confirmed as necessary.

## ZLink is present but disabled

The tested firmware contained ZLINK5 5.4.58. It was disabled by a head unit service. Enabling it through Android App info allowed startup, but the app remained at an activation/permission screen.

A missing cache folder was repaired during diagnosis; that did not produce a confirmed working ZLink session. We did not establish the licensing state or an activation fix. Do not interpret this guide as a ZLink unlock or activation bypass.

Open Headunit was the receiver that produced the confirmed result.

## Optional ADB diagnosis on Windows

ADB is optional for readers who can install the APK normally. See [advanced diagnostics](advanced-diagnostics.md). Never paste full logs into a public issue without reviewing them.

## Returning to a previous setup

Save any settings you want to retain first. You can stop Open Headunit, turn off the phone's headunit server, and disconnect the hotspot or USB cable.

If you uninstall the receiver, Android Auto projection through that app will stop. This does not undo any independent firmware or ZLink changes made during earlier troubleshooting. Do not factory-reset the head unit merely to remove this app.
