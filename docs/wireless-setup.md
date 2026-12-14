# Wireless Android Auto through the phone hotspot

[Back to the guide](../README.md)

This is the method the owner confirmed worked with the Galaxy A55. It requires a running Android Auto **headunit server** on the phone. It is not a claim of automatic Bluetooth-triggered connection.

## 1. Establish the network

1. On the A55, turn on **Mobile Hotspot**.
2. On the head unit, open Wi-Fi settings and join that hotspot.
3. Confirm the head unit has a network connection.
4. Leave the phone hotspot enabled for the projection session.

The phone provides the network; the car screen joins it as a client. The phone does not need to join its own hotspot.

A laptop and ADB connection are not needed for day-to-day use.

## 2. Configure the car screen

In **Open Headunit → Settings**:

| Setting | Value |
| --- | --- |
| Projection platform | Android Auto |
| Connection mode | USB, WiFi |
| Wireless Connection → Wireless Mode | Headunit Server |
| Server Mode | Auto |
| Connection Method | Phone hotspot |

Press **Save**. Some rows require scrolling. If your version uses different labels, consult the [upstream wireless guide](https://github.com/andreknieriem/open-headunit/wiki/Wireless).

## 3. Enable Android Auto's developer menu on the phone

1. Open the A55's Android Auto settings. Search for **Android Auto** in Samsung Settings if the menu location differs.
2. Scroll to the **Version** entry. Expand version information if needed.
3. Tap the Version entry repeatedly, typically ten times, until developer mode is offered.
4. Confirm the prompt.
5. Open the **three-dot menu** in Android Auto settings.
6. Select **Start headunit server**.

This is the developer menu inside Android Auto. It is separate from Android's general Developer options. You do not need to enable USB debugging on the phone for this Wi-Fi method.

If the server option is missing, verify you are in Android Auto's own settings and that developer mode was confirmed.

## 4. Start wireless projection

1. Disconnect the USB cable so the test is genuinely wireless.
2. Keep the phone hotspot and headunit server running.
3. Open Open Headunit on the car screen.
4. Tap **WiFi**.
5. Complete any phone-side prompts.
6. Confirm Android Auto remains usable with USB unplugged.

The owner confirmed this sequence worked after starting the server.

## Reconnecting later

Repeat the hotspot and server checks, then tap WiFi. The server may need restarting after a phone reboot, Android Auto restart, or software update. We did not configure or test automatic phone-side server startup.

Do not expose the server or ADB port through router port forwarding. Use your trusted local hotspot.

## Where Bluetooth fits

Native wireless Android Auto generally starts negotiation over Bluetooth and carries projection over Wi-Fi. This server-based method uses the hotspot path instead.

Open Headunit documents native Bluetooth routes, including HCT service support, but those were not confirmed working here. Pairing the phone for ordinary Bluetooth calls does not prove native wireless projection will start.

## Wi-Fi Direct and alternatives

On the tested unit, the app reported that it could not create a Wi-Fi Direct network. The phone-hotspot method avoided that dependency.

Native mode, head unit hotspot mode, helper apps, and wireless dongles are separate options with their own requirements. They were not validated by this guide. Use the upstream documentation before experimenting, and keep the working USB path.
