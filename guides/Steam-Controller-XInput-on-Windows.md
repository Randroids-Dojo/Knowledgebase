# Use a Steam Controller as an Xbox/XInput Controller on Windows

This guide documents two independent ways to make a Steam Controller appear to Windows games as a standard Xbox 360/XInput controller. Both work with Xbox app and Microsoft Store games that Steam cannot own as normal Steam processes, including Halo: Campaign Evolved.

Keep both setups available if the OpenPuck may be used with another computer or project:

1. **SISR and VIIPER:** Software translation that works with the official puck, Bluetooth, or a USB connection.
2. **OpenPuck:** A separate nRF52840 receiver that performs the XInput conversion in its firmware.

Do not run both translation paths at the same time. Quit SISR and VIIPER when using OpenPuck in Xbox mode to avoid duplicate or keyboard-and-mouse input.

## Alternative 1: SISR and VIIPER software translation

The software chain is:

`Steam Controller -> Steam Input gamepad layout -> SISR -> VIIPER/USBip -> Xbox 360 Controller for Windows -> game`

Use this path when OpenPuck is unplugged or being used elsewhere.

### 1. Install the prerequisites

1. Install all pending Windows updates.
2. Install Steam and sign in.
3. Install the Xbox app, Gaming Services, and the target game.
4. Connect the Steam Controller through its wireless receiver, Bluetooth, or USB.
5. Confirm Steam detects the physical Steam Controller.

Keep the controller connected and Steam running before starting SISR. This avoids controller duplication and is SISR's default operating model.

### 2. Install SISR and the virtual controller driver

Use SISR's current stable installer from its official documentation:

```powershell
irm https://alia5.github.io/SISR/stable/install.ps1 | iex
```

This command downloads and executes a PowerShell script. Confirm that the URL is exactly the official `alia5.github.io` address before running it.

Run PowerShell as your normal user. Approve elevation only when Windows asks to install the USBip driver.

The installer should:

- Install SISR under `%LOCALAPPDATA%\SISR`.
- Install VIIPER, the local virtual device bridge.
- Install the signed USBip-win2 virtual USB driver.
- Enable Steam's local CEF debugging interface.
- Create SISR shortcuts.

Restart Windows after installation, especially if the driver installer requests it.

### Security checks

USBip-win2 is a kernel-mode driver. Download it only through the SISR installer or the official usbip-win2 release page. Do not disable Secure Boot, Memory Integrity, driver signature enforcement, antivirus, or Windows test-signing.

Verify the installed components in PowerShell:

```powershell
Get-AuthenticodeSignature 'C:\Program Files\USBip\usbip.exe' |
    Format-List Status,SignerCertificate

Get-AuthenticodeSignature "$env:WINDIR\System32\drivers\usbip2_ude.sys" |
    Format-List Status,SignerCertificate
```

Expect `Status : Valid`. SISR and VIIPER use localhost, so this setup does not need an inbound firewall exception.

### 3. Configure Steam Input for SISR

1. Turn on the Steam Controller and start Steam.
2. Start SISR from its desktop or Start Menu shortcut.
3. Allow SISR to create a Steam library shortcut named **SISR Marker**.
4. In Steam, open **Library -> SISR Marker -> Properties**.
5. Confirm its launch option is `--marker`. Keep only one SISR shortcut with this argument.
6. Under **Controller**, force **Enable Steam Input**.
7. Open **Controller Layout** for the Steam Controller and select the built-in **Gamepad with Joystick Camera** template.
8. From the SISR tray menu, make sure **Allow Desktop Config** is unchecked. When unchecked, SISR enforces the marker's gamepad layout instead of Steam's mouse-and-keyboard desktop layout.

Do not add a protected Xbox/MSIX game executable to Steam. Launching its helper through Steam does not make Steam own the packaged game process, so the Steam overlay and per-game Steam Input layout do not reliably follow it.

### 4. Normal launch sequence

Use this order each time:

1. Connect and turn on the Steam Controller.
2. Start Steam and wait until it detects the controller.
3. Start SISR outside Steam using its desktop or Start Menu shortcut.
4. Wait for Windows or Steam to report an Xbox controller connection.
5. Launch the game normally from the Xbox app.

Stop SISR before launching an ordinary Steam game that already works correctly with Steam Input.

### 5. Verify the result

Press `Win+R`, run `joy.cpl`, and look for an Xbox 360 controller. You can also run:

```powershell
Get-PnpDevice -PresentOnly |
    Where-Object FriendlyName -eq 'Xbox 360 Controller for Windows' |
    Format-List Status,Class,FriendlyName,InstanceId
```

Expected result:

- `Status` is `OK`.
- The device is named **Xbox 360 Controller for Windows**.
- Pressing buttons in `joy.cpl` changes the Xbox controller test indicators.
- In the game, moving the left stick or pressing A navigates the menu and changes prompts to Xbox button glyphs. It must not merely move the mouse cursor or send keyboard keys.

### 6. Tested fix for VIIPER/USBip attach failures

Use this only if SISR reports VIIPER unavailable, no Xbox controller appears, or the VIIPER log says it cannot find `usbip.exe`.

1. Install the latest full x64 release of USBip-win2 from its official GitHub release page.
2. Confirm `C:\Program Files\USBip\usbip.exe` exists and has a valid signature.
3. Save the following as `%LOCALAPPDATA%\SISR\Start-Steam-Controller-XInput.cmd`:

```batch
@echo off
setlocal
set "PATH=C:\Program Files\USBip;%PATH%"

set "VIIPER=%LOCALAPPDATA%\VIIPER\viiper.exe"
if not exist "%VIIPER%" set "VIIPER=%LOCALAPPDATA%\SISR\viiper.exe"

taskkill /IM SISR.exe /F >nul 2>&1
taskkill /IM viiper.exe /F >nul 2>&1

start "VIIPER" /B "%VIIPER%" server --log.file="%LOCALAPPDATA%\SISR\viiper.log"

powershell.exe -NoProfile -WindowStyle Hidden -Command "$deadline=(Get-Date).AddSeconds(15); while((Get-Date) -lt $deadline) { if(Get-NetTCPConnection -State Listen -LocalPort 3242 -ErrorAction SilentlyContinue) { exit 0 }; Start-Sleep -Milliseconds 250 }; exit 1"
if errorlevel 1 (
  echo VIIPER did not become ready. Check "%LOCALAPPDATA%\SISR\viiper.log".
  pause
  exit /b 1
)

start "SISR" "%LOCALAPPDATA%\SISR\SISR.exe"
endlocal
```

Create a desktop shortcut to that file and use it instead of the standard SISR shortcut. The USBip path applies only to these two launched processes. It does not modify the machine-wide PATH.

If multiple virtual controllers appear, close SISR, turn off **Enable Steam Input for Xbox controllers** under Steam's controller settings, reconnect the physical Steam Controller, and start SISR again. Do not disable Steam Input for the physical Steam Controller or the SISR Marker.

### 7. Removal and rollback

1. Quit SISR from its tray icon and stop VIIPER.
2. Remove **SISR Marker** from the Steam library.
3. Delete any custom SISR launcher shortcuts.
4. Run SISR's installed uninstaller if present, or remove `%LOCALAPPDATA%\SISR` and `%LOCALAPPDATA%\VIIPER` after closing their processes.
5. Uninstall USBip from **Settings -> Apps -> Installed apps**.
6. Remove `.cef-enable-remote-debugging` from the Steam installation directory.
7. Restart Windows.

Do not delete unrelated Steam shortcuts or controller layouts when rolling this back.

## Alternative 2: OpenPuck hardware XInput

OpenPuck performs the conversion on the receiver itself:

`Steam Controller -> OpenPuck radio link -> Xbox 360/XInput USB device -> game`

SISR, VIIPER, USBip, and Steam Input translation are not required for normal play through this path. Steam is still required during initial controller pairing.

### 1. Tested hardware and firmware

The tested receiver is:

- Adafruit product 5199.
- Raytac MDBT50Q-RX.
- USB-A.
- Nordic nRF52840.
- Adafruit TinyUF2 bootloader.
- OpenPuck 0.9.31 standard firmware.

Do not substitute a bare MDBT50Q-RX without TinyUF2, MDBT50Q-CX or CX-40, Nordic PCA10059, or an unrelated nRF52840 dongle when following these exact steps.

### 2. Back up the factory TinyUF2 files

Before flashing, enter the TinyUF2 bootloader and copy these files from the `MDBT50QBOOT` drive to a safe folder:

- `CURRENT.UF2`
- `INDEX.HTM`
- `INFO_UF2.TXT`

The tested board reported TinyUF2 bootloader 0.5.1 and board ID `nRF52840-MDBT50Q_RX-verD`.

### 3. Flash OpenPuck

1. Download `OpenPuck-0.9.31-standard.uf2` from the OpenPuck releases page.
2. Hold the button on the Raytac receiver while plugging it into the PC.
3. Wait for the `MDBT50QBOOT` drive to appear.
4. Copy the UF2 file onto that drive.
5. Let the receiver reboot automatically.
6. Unplug it, wait five seconds, and plug it back in normally without holding the button.

Windows may show error `0x800701B1` or report that the drive is unavailable while copying. This can happen because TinyUF2 accepts the firmware, reboots immediately, and removes the temporary drive before Explorer finishes its bookkeeping. Do not repeatedly reflash it if Windows subsequently identifies the device as **Steam Controller Puck**.

### 4. Pair the controller while preserving the official puck

A controller can retain two receiver slots. Use slot 2 for OpenPuck if slot 1 already belongs to the official Valve puck.

1. Plug OpenPuck into the PC.
2. Start Steam.
3. Turn the Steam Controller completely off.
4. Hold **LB + A + Steam** to start the controller in slot 2.
5. Connect the controller to the same PC with a USB-C data cable.
6. Accept Steam's pairing prompt. If it does not appear, open **Steam -> Settings -> Controller -> Add Controller**.
7. Finish pairing and unplug the USB-C cable.
8. Turn the controller off, then start it again with **LB + A + Steam**.

Use **RB + A + Steam** at startup to return to slot 1 and the official Valve puck.

### 5. Switch OpenPuck to Xbox mode

OpenPuck defaults to its Steam Controller puck personality. In that mode, Halo may receive Steam's desktop mouse-and-keyboard layout.

To switch the receiver to direct XInput:

1. Hold all four rear buttons together: **L4, L5, R4, and R5**.
2. While holding them, press **X** once.
3. Release all buttons.
4. Wait for the Windows USB disconnect and reconnect sounds.
5. Restart Halo so it detects the newly enumerated controller.

To return OpenPuck to Steam Controller mode, hold all four rear buttons and press **A**.

### 6. Verify OpenPuck XInput

Press `Win+R`, run `joy.cpl`, and confirm **Controller (Xbox 360 For Windows)** appears. Open its properties and verify that buttons and sticks change the test indicators.

Inside Halo:

- The left stick or A button should navigate menus.
- Prompts should change to Xbox button glyphs.
- The controller must not merely move the mouse cursor or send keyboard keys.

If Halo still sees mouse and keyboard input:

1. Confirm the Xbox controller appears in `joy.cpl`.
2. Quit SISR and VIIPER.
3. Switch OpenPuck to Xbox mode again with all four rear buttons plus X.
4. Completely close and restart Halo.

### 7. Choosing a setup each session

Use the OpenPuck path when the receiver is available:

1. Quit SISR and VIIPER.
2. Connect OpenPuck.
3. Start the controller in its OpenPuck slot with **LB + A + Steam**.
4. Confirm Xbox mode in `joy.cpl`.
5. Start Halo normally from the Xbox app.

Use the software path when OpenPuck is elsewhere:

1. Connect through the official puck, Bluetooth, or USB.
2. Start Steam.
3. Start SISR and VIIPER.
4. Confirm the virtual Xbox controller in `joy.cpl`.
5. Start Halo normally from the Xbox app.

Keeping SISR and VIIPER installed does not make OpenPuck work. The two paths are independent, and either can be used without removing the other.

### 8. Retail Xbox console limitation

OpenPuck's Xbox mode emulates an Xbox 360/XInput USB device for compatible hosts such as Windows. OpenPuck alone does not provide Microsoft Xbox Wireless or the authentication required by a retail Xbox One or Xbox Series console.

A separate adapter chain has now been verified on a retail Xbox Series X. OpenPuck must use its persistent PS3 DualShock 3 personality as the input to a Mayflash Magic-X in blue Xbox mode. OpenPuck's Xbox 360 mode did not work through Magic-X during the same test.

See [Use a Steam Controller on a retail Xbox with OpenPuck and Magic-X](Steam-Controller-on-Retail-Xbox.md) for the tested hardware, configuration, startup order, and troubleshooting steps.

## Official references

- [SISR installation](https://alia5.github.io/SISR/stable/getting-started/installation/)
- [SISR general usage](https://alia5.github.io/SISR/stable/guides/usage/)
- [SISR troubleshooting](https://alia5.github.io/SISR/stable/misc/troubleshooting/)
- [USBip requirement](https://alia5.github.io/SISR/stable/getting-started/usbip/)
- [SISR releases](https://github.com/Alia5/SISR/releases/latest)
- [USBip-win2 releases](https://github.com/vadimgrn/usbip-win2/releases/latest)

- [OpenPuck repository](https://github.com/safijari/openpuck)
- [OpenPuck releases](https://github.com/safijari/openpuck/releases/latest)
- [OpenPuck WebUSB configurator](https://safijari.github.io/openpuck/)
- [Adafruit product 5199](https://www.adafruit.com/product/5199)

The software path was last verified on Windows with SISR 0.6.0 and USBip-win2 0.9.7.8. The hardware path was verified with Adafruit 5199 / Raytac MDBT50Q-RX and OpenPuck 0.9.31. Always use the current stable releases when rebuilding either setup.
