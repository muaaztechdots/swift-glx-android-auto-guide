# Install Open Headunit

[Back to the guide](../README.md)

## 1. Obtain the APK

Use the developer's [official 4.2.0 release](https://github.com/andreknieriem/open-headunit/releases/tag/v.4.2.0).

Under **Assets**, select:

`com.andrerinas.headunitrevived_4.2.0.apk`

Do not select the debug APK or a source-code archive for this procedure. Downloading on a computer is fine, but the APK must be installed on the **car screen**.

## 2. Install on the head unit

Use whichever normal method your firmware supports:

- Copy the APK to a USB flash drive, open the car's file manager, then open the APK.
- Or download the official APK using the head unit's browser and open it from Downloads.

If Android asks, allow **Install unknown apps** for the file manager/browser you are using. Menu names vary. You can turn that allowance off again after installation.

Our original install was performed through ADB. The file-manager/browser route is a normal alternative and was not separately tested on a clean unit.

Keep the app's package identity in mind: `com.andrerinas.headunitrevived`. The package retains the older name even though the app is called Open Headunit.

## 3. Complete initial setup

1. Open **Open Headunit**.
2. Review the app's terms and setup screens.
3. Choose Android Auto and a connection option that includes USB.
4. Leave **Use as Car Launcher** off unless you specifically want to replace your current home screen.
5. Choose the connected phone for GPS if you want navigation to use the phone's location.
6. Allow microphone access for voice commands. Location while using the app may be requested for wireless functions or location-based features.
7. Finish setup.

Grant permissions for features you intend to use. Do not enable unrelated administrator or accessibility privileges merely to follow this guide.

## 4. Test USB before wireless

Follow [USB setup](usb-setup.md). A working cable connection helps separate receiver and phone problems from wireless networking problems.

## Display settings observed

The setup summary showed H.264 and 720p. The app's video self-test reported a failure, yet the owner subsequently confirmed the actual projected interface worked.

A gray ADB screenshot was also observed while projection logs showed frames being received. A remote screenshot alone was not reliable evidence of what appeared on the physical display. Ask the person looking at the screen before changing a working configuration.

A draft software-decoding change was discarded after the owner confirmed the display worked. Forced software decoding was not validated as a fix.
