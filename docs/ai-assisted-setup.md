# Set up Android Auto with Codex or Claude

[Back to the main guide](../README.md)

Use a local AI coding assistant to inspect your head unit, install Open Headunit, and help configure USB and wireless Android Auto. The assistant runs Android Debug Bridge (ADB) on your laptop and communicates with your car screen over your local network.

**Connect the laptop and head unit to the same trusted Wi-Fi first.** That is necessary, but it is not sufficient: debugging must be enabled and reachable, the head unit must authorize the connection where required, and the assistant needs local command and network access.

The original setup was completed with Codex on Windows. **The Claude workflow below is an adaptation, not a separately tested installation.** Hardware compatibility still depends on the head unit.

Shared by **[Techdots](https://techdots.dev/)**.

## 1. Understand what the assistant can do

| The assistant can help with, when its tools allow | You may still need to do physically |
| --- | --- |
| Find or install official Android Platform Tools | Enable the head unit's developer/debugging access |
| Check the specific IP and debugging port you provide | Read the car screen's current Wi-Fi IP |
| Connect with ADB and identify the platform | Accept any debugging authorization prompt |
| Install the official receiver APK | Download an APK manually if the assistant cannot |
| Open the receiver and inspect settings through ADB | Review app terms and approve phone-side prompts |
| Apply the receiver settings you authorize | Connect/unplug the USB data cable |
| Check logs for a connection failure | Start Android Auto's headunit server on the phone |
| Verify package installation and projection logs | Confirm the actual picture, sound, and touch work |

ADB access to the **car screen** does not grant control of your phone. An AI chat also cannot reach your head unit simply because you type its IP.

This guide uses app installation and configuration. It does not require the assistant to flash firmware, root the device, or patch ZLink.

## 2. Prepare the three devices

You need:

- Your Android head unit, powered on while the vehicle is parked.
- A laptop with a local Codex or Claude Code session.
- An Android Auto-compatible phone, such as the Galaxy A55 used in our test.
- A trusted Wi-Fi network that allows communication between connected devices.
- A USB data cable for the first phone-to-car test.

For a convenient setup, turn on the phone's **mobile hotspot** and connect both the laptop and the car screen to it. A trusted home router is another option for the initial ADB setup.

Some guest networks and hotspots isolate clients. Devices can show the same Wi-Fi name yet still be unable to communicate. If the connection fails, have the assistant check that specific network path; do not assume a firmware fault.

Keep the laptop awake during setup. Do not publish your real IP, hotspot name/password, serial numbers, or screenshots containing personal information in a public issue.

## 3. Enable debugging on the head unit

### On a normal Android settings interface

Look for **Settings → About device → Build number**. Repeated taps, commonly seven, may reveal Developer options. Then check the available debugging settings.

### On the tested Swift GLX HCT/MTCH unit

The normal Build number method did not work. The owner obtained developer access through the unit's **Factory settings** password field after being advised to try `ADBON`. The exact accepted case was not recorded; related HCT firmware also documents `adbon`.

This is specific to a firmware family. See [advanced diagnostics](advanced-diagnostics.md) and [the compatibility record](compatibility.md) before trying it on a different unit.

**Factory settings is not Factory reset.** Leave CAN bus, camera, amplifier, and other vehicle settings alone.

### Check the actual ADB connection method

On our Android 10 unit, network ADB was reachable at port **5555** after developer access was enabled. Do not assume every head unit does this.

- If your unit exposes network ADB, use its documented port.
- If it offers Android's newer **Wireless debugging** pairing interface, record the pairing and connection ports it shows. These can differ and are not necessarily 5555.
- If it only supports USB debugging, an initial laptop-to-head-unit USB debugging connection may be needed to establish network debugging. Many head unit USB sockets are host-only; do not improvise cables or assume every socket supports that connection.
- If no supported debugging route is available, use the [normal APK installation guide](installation.md). The AI can still guide you through the menus manually.

Do not scan unrelated devices or guess unlock codes. Ask the assistant to identify your unit from its Android version, MCU family, and platform.

## 4. Find the head unit's IP address

On the car screen, open **Wi-Fi → connected network → details**, or the device's network/status page. Record its current **IPv4 address**.

Give the assistant that IP privately. Do not copy an address from a tutorial or another person's screenshot.

If the phone hotspot or router restarts, the address may change. Recheck it before reconnecting.

## 5. Choose a local assistant session

### Option A: Codex

1. Install and sign in to the official Codex-capable desktop application available for your operating system.
2. Create a local folder, for example `headunit-setup`.
3. Open that folder as a local project/session.
4. Select **Local / This computer** where the app offers an environment choice.
5. Allow the scoped local commands, file access, and head-unit network connection needed for this task through the app's normal permission controls.
6. Send the connection-check prompt below.

A cloud session usually cannot reach a private address on your home Wi-Fi. The important setting is **where commands execute**, not whether the chat window is open on your laptop.

Names and availability vary by app release, plan, and organization policy. See [official Codex desktop documentation](https://developers.openai.com/codex/app/).

### Option B: Claude

1. Install and sign in to official Claude Desktop.
2. Open **Claude Code / the Code workspace**, where available, rather than relying on an ordinary chat-only session.
3. Select a **local** environment and your `headunit-setup` folder.
4. Confirm Claude can run a local shell and use the laptop's network.
5. Review command and file permissions through Claude's normal controls.
6. Send the same connection-check prompt.

A chat-only session without shell tools can explain commands but cannot run ADB. A cloud or isolated runtime is not automatically on your laptop's LAN. If the selected mode cannot reach local devices, use an available local Claude Code environment or run the supplied commands yourself.

You do not need a random third-party MCP server for this workflow when the assistant already has a suitable local command tool.

See [official Claude Code desktop documentation](https://code.claude.com/docs/en/desktop).

### Confirm capabilities before setup

Ask the assistant to report:

- Whether its shell runs on your laptop.
- The operating system and selected folder.
- Whether `adb` is installed and where.
- Whether local network access to your head unit is permitted.

Internet browsing ability does not prove local ADB access.

## 6. Copy this connection-check prompt

Fill in the placeholders before sending. These details belong in your private local session.

```text
Help me connect to my own Android car head unit using ADB.

Work locally on this laptop in the current project folder. First confirm
that your commands run on this laptop and that the environment allows
access to my head unit's private network address.

Head unit IP: <CURRENT_HEAD_UNIT_IP>
ADB connection port: <DOCUMENTED_PORT>
Head unit Android version: <VERSION>
MCU / platform, if known: <MCU_OR_PLATFORM>
Phone model: <PHONE_MODEL>

Read this repository's README, compatibility guide, and AI-assisted setup
guide. Use official Android Platform Tools and official Open Headunit
downloads only.

For now, perform connection and identification checks only:
1. Find adb, or explain/install the official Platform Tools if permitted.
2. Test only the IP and port I supplied.
3. Connect and check adb devices -l.
4. Ask me to accept any on-device authorization prompt.
5. Confirm the model, Android version, and connection state.
6. Stop before installing or changing apps, and report the result.

Do not scan the network, root the unit, flash firmware, factory-reset it,
change vehicle settings, disable the firewall, or bypass sandbox policy.
If your tool cannot run or network access is blocked, explain the exact
blocker and give me the equivalent manual command.

Keep identifiers and logs private. Do not publish anything.
```

If the head unit uses Wireless debugging pairing, tell the assistant and follow the device's displayed pairing flow. A connection IP/port and a pairing IP/port are different pieces of information.

## 7. What a successful connection looks like

The assistant should see an entry similar to:

```text
<HEAD_UNIT_IP>:<PORT>    device
```

| Result | Meaning / next action |
| --- | --- |
| `device` | An ADB transport is available; verify the model |
| `unauthorized` | Check the head unit for an authorization prompt |
| `offline` | Recheck the connection and restart/reconnect as appropriate |
| Empty device list | ADB has not established a device connection |
| Connection refused or timeout | Check IP, documented port, debugging listener, and network path |
| Socket access denied | Check the laptop's environment and network permission policy |

Do not proceed just because ping succeeds. Require the ADB connection and identity check.

### Optional Windows manual check

If the assistant can locate ADB, let it use the actual installed path. If you already installed Android Studio in its default location, this example may apply:

```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
$deviceAddress = Read-Host "Head unit IP"
$devicePort = Read-Host "Documented ADB port"
$target = "${deviceAddress}:${devicePort}"

Test-NetConnection $deviceAddress -Port ([int]$devicePort)
& $adb connect $target
& $adb devices -l
& $adb -s $target shell getprop ro.product.model
```

If the file does not exist, download [official Android Platform Tools](https://developer.android.com/tools/releases/platform-tools), extract them, and use that actual path. On macOS/Linux, ask the assistant to adapt the command to your shell. Our tested laptop workflow was Windows.

## 8. Copy this installation and setup prompt

Send this after the assistant confirms the correct device:

```text
The ADB connection is authorized and the correct head unit is identified.
Continue with Open Headunit app installation and configuration.

I authorize you to download the regular official Open Headunit 4.2.0 APK,
install it on this head unit, open it, and configure the receiver for the
USB and phone-hotspot methods documented in this repository.

Use this official release:
https://github.com/andreknieriem/open-headunit/releases/tag/v.4.2.0
APK: com.andrerinas.headunitrevived_4.2.0.apk

Check whether the app is already installed before changing it. Preserve
an existing working configuration and do not downgrade a newer version
without discussing that specific change with me.

Use app menus or supported ADB operations. Guide me through any terms,
permission prompts, and physical cable steps that need my attention.
Ask before replacing my launcher or making unrelated changes.

Test USB first with my unlocked Android phone and a data cable. Choose
the actual phone in the USB list, not the modem or Wi-Fi adapter.
Have me confirm the physical picture, touch, and sound.

Then configure:
- Projection platform: Android Auto
- Connection mode: USB, WiFi
- Wireless Mode: Headunit Server
- Server Mode: Auto
- Connection Method: Phone hotspot

Save the settings. Guide me through enabling Android Auto's developer
menu on the phone and selecting Start headunit server. Confirm the head
unit is joined to that phone's hotspot. Test with USB unplugged.

Do not root, flash firmware, factory-reset, modify vehicle controls, or
patch/activate ZLink. If the normal app workflow is blocked, explain
the restriction before attempting a different approach.

Do not claim success from an install result or screenshot alone. Ask
me to confirm Android Auto works on the physical head unit, and finish
with a short reconnect guide and a list of anything not tested.
```

If the assistant cannot download the APK, obtain the regular APK yourself from the official release page and give it the saved path. Installing the debug APK is not required.

This prompt authorizes a specific app workflow, not unlimited control of the car or laptop.

## 9. Complete the phone steps

The laptop assistant cannot ordinarily press these phone controls for you:

1. Open Android Auto settings on the phone.
2. Tap **Version** repeatedly, usually ten times, and confirm developer mode.
3. In the three-dot menu, select **Start headunit server**.
4. Keep the mobile hotspot enabled and the car screen connected to it.
5. Unplug the phone's USB cable.
6. In Open Headunit, tap **WiFi**.
7. Confirm the interface works without the cable.

Phone developer mode here means **Android Auto's** developer menu. It does not mean enabling general USB debugging on the phone.

For the Galaxy A55 test, the final server-start step was what enabled the working wireless connection.

## 10. When the assistant gets stuck

### ADB fails but a normal PowerShell TCP test succeeds

In our original setup, ADB reported Windows socket error 10013 even though the port was reachable. Restarting the ADB server from an external PowerShell window restored connection.

See [advanced diagnostics](advanced-diagnostics.md) for commands and limits of this observation. Restarting the server disconnects other ADB sessions. Do not treat that workaround as permission to bypass an enforced network policy.

### The assistant cannot start any command

A failure such as `CreateProcessWithLogonW failed: 32` occurred before ADB ran. That is an assistant/runtime launch problem, not evidence that the head unit is broken.

Ask for the exact failing layer. Check the local runtime's status or restart the application if appropriate. Until command execution is restored, use the equivalent commands in a normal terminal. Repeatedly changing the car's settings will not repair a command launcher.

### The assistant has cloud access but not LAN access

Choose a local session. If your organization blocks local networking, use an approved route or ask its administrator. Do not disable security controls or give the assistant unrestricted access simply to make a local socket work.

### The picture looks gray in an ADB screenshot

Check the real car display. Our remote screenshot appeared gray while the owner confirmed the physical projected interface worked. The video self-test also reported problems without preventing the confirmed session.

Ask the assistant to preserve a working configuration instead of applying speculative decoder changes.

### There is no supported network debugging listener

Use the manual installation path and let the AI coach you through the menus. Being on the same Wi-Fi cannot create missing vendor debugging support.

### The assistant proposes ZLink activation or firmware flashing

Return to the scope in the prompt. ZLink did not produce the successful session documented here; Open Headunit did. No firmware update was used to obtain the confirmed result.

## 11. Verify, then close debugging access

Before ending setup, check:

- Android Auto is visible on the physical screen.
- Touch and the apps you need respond.
- Audio works for your intended use.
- USB and wireless outcomes are recorded separately.
- The wireless test was performed with USB unplugged.
- Any untested features are clearly listed.

Then ask:

```text
Summarize the settings you changed and how I reconnect next time.
Keep my device identifiers out of the summary.

Disconnect the laptop's ADB session. Guide me through turning off
the head unit's network/USB debugging when it is no longer needed.
Do not turn off Wi-Fi or my phone's Android Auto headunit server as
part of closing ADB, because those are used for wireless projection.
Do not make persistent changes outside the agreed setup.
```

ADB debugging access and Android Auto's headunit server are separate services. Disconnecting the laptop's ADB client does not itself close the head unit's debugging listener.

## 12. What remains manual in daily use

For the tested wireless method:

1. Enable the phone hotspot.
2. Ensure the phone's Android Auto headunit server is running.
3. Let the head unit join that hotspot.
4. Open Open Headunit and tap WiFi.

The laptop and AI assistant are no longer required after setup. Automatic Bluetooth-triggered startup and automatic phone-server startup were not tested.

## References

- [Official Codex desktop documentation](https://developers.openai.com/codex/app/)
- [Official Codex permission documentation](https://learn.chatgpt.com/docs/permissions)
- [Official Claude Code desktop documentation](https://code.claude.com/docs/en/desktop)
- [Android Debug Bridge](https://developer.android.com/tools/adb)
- [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools)
- [Open Headunit release used in the test](https://github.com/andreknieriem/open-headunit/releases/tag/v.4.2.0)
- [Open Headunit wireless documentation](https://github.com/andreknieriem/open-headunit/wiki/Wireless)

Interface labels and assistant capabilities change over time. Use the current official documentation if your application differs from these steps.

## Shared by Techdots

Want help building a mobile app, internal platform, custom integration, or AI-assisted workflow? **[Explore Techdots](https://techdots.dev/).**

This is a community setup guide, not a Suzuki service procedure or a guarantee that every head unit supports remote setup.
