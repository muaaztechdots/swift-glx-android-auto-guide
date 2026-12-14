# Optional ADB diagnostics

[Back to the guide](../README.md)

These notes are for diagnosing an owner-controlled head unit. They are not prerequisites for normal Open Headunit setup.

## Developer access observed on the tested unit

Repeatedly tapping Build number did not expose developer settings. On this MTCH/HCT-family unit, the owner reported that the Factory settings password entry **ADBON** enabled developer access after it was suggested. The exact accepted case was not independently recorded; related firmware reports also mention lowercase **adbon**.

This behavior is vendor-specific. **Factory settings** is not **Factory reset**. Do not change CAN bus, amplifier, camera, or other vehicle configuration just to obtain debugging access.

Only use this route on a matching, owner-controlled unit after checking its documentation. Do not assume a common processor means identical service menus.

## Network ADB

On the tested device, debugging became reachable on TCP port 5555. Enabling Developer options on an arbitrary Android device does not automatically establish such a listener.

If your unit already exposes authorized network ADB, use a trusted local network and substitute its current address:

```powershell
# Use your actual Android SDK location if this path does not exist.
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
$deviceAddress = Read-Host "Head unit IP address"
$target = "${deviceAddress}:5555"

Test-NetConnection $deviceAddress -Port 5555
& $adb connect $target
& $adb devices -l
& $adb -s $target shell getprop ro.product.model
```

Approve debugging authorization on the head unit if requested. A successful `devices` listing should show `device`, rather than `unauthorized` or `offline`.

## Windows socket error 10013 observed during setup

We saw this combination:

- PowerShell's TCP test succeeded.
- ADB connect reported that socket access was forbidden.
- Restarting the ADB server from a normal, external PowerShell window resolved the error.

The initial server had been launched from a restricted automation environment. That is a plausible explanation for this incident, not proof that every error 10013 has the same cause.

```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
$deviceAddress = Read-Host "Head unit IP address"
$target = "${deviceAddress}:5555"

& $adb kill-server
& $adb start-server
& $adb connect $target
& $adb devices -l
```

Restarting the ADB server interrupts other active ADB sessions on the computer. Do not disable the Windows firewall as a generic response to this error.

A separate command-runner error, `CreateProcessWithLogonW failed: 32`, also occurred. That prevented commands from launching at all and was not evidence of a fault in the car screen.

## Optional APK installation

After downloading the APK from the official release page:

```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
$deviceAddress = Read-Host "Head unit IP address"
$target = "${deviceAddress}:5555"
$apk = Join-Path $env:USERPROFILE "Downloads\com.andrerinas.headunitrevived_4.2.0.apk"

if (-not (Test-Path -LiteralPath $apk)) {
    throw "Download the regular APK from the official release page first."
}

& $adb -s $target install -r $apk
```

## After diagnosis

Disconnect the computer's ADB session and disable debugging on the head unit when it is no longer needed. Disconnecting a client alone does not close a device's network listener.

Do not expose port 5555 to the internet. This repository intentionally omits raw logs, screenshots containing identifiers, root commands, and firmware modification procedures.
