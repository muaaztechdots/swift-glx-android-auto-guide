# USB Android Auto

[Back to the guide](../README.md)

## Connect

1. Park the vehicle and open Open Headunit on the car screen.
2. Unlock your Android phone.
3. Connect it to a head unit USB data port with a known data cable.
4. If the phone asks for a USB mode, choose **File transfer / Android Auto**, or **File transfer** if that is the available label.
5. In Open Headunit, select **Connect over USB** or **USB**.
6. Select the **Samsung / Android phone** entry, not a modem or Wi-Fi adapter.
7. Approve the head unit's request to let Open Headunit access the USB device.
8. If you want, select **Always open Open Headunit when this device is connected**.
9. Complete any Android Auto setup or permission prompts on the phone.

The tested unit listed a Fibocom modem and a Realtek Wi-Fi adapter alongside the Samsung phone. Their presence did not mean the wrong cable was connected. Select the actual phone.

## What success looks like

The car screen displays the phone's Android Auto interface. Confirm that touches register and that your preferred navigation and media apps appear.

USB enumeration alone proves only that a USB device was detected. It does not prove projection, audio, calling, or controls are working.

## Check audio separately

Try a short navigation prompt or media playback at a comfortable volume. If the picture works but sound does not, check Open Headunit's **Audio Sink** setting and the car's audio source.

Calls, microphone performance, and steering-wheel buttons were not separately validated in the original test.

## If nothing happens

- Keep the phone unlocked during first setup.
- Confirm the cable carries data and try the other head unit USB port if present.
- Open the app and select the phone manually.
- Look for the USB access prompt on the head unit as well as Android Auto prompts on the phone.
- See [troubleshooting](troubleshooting.md).

Keep this working configuration available while testing wireless.
