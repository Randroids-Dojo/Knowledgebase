# Use a Steam Controller on a Retail Xbox with OpenPuck and Magic-X

This guide documents a verified wireless Steam Controller setup for a retail Xbox Series X. It uses OpenPuck for the controller's low-latency radio link and a Mayflash Magic-X for Xbox-compatible translation and authentication.

The working chain is:

`Steam Controller -> OpenPuck in persistent PS3 mode -> Magic-X in blue Xbox mode -> retail Xbox`

OpenPuck alone does not work as a controller on a retail Xbox. OpenPuck's Xbox 360 mode also did not work when connected through Magic-X. The successful path uses OpenPuck's PS3 DualShock 3 personality because Magic-X accepts wired DualShock 3 controllers and converts their input for Xbox.

## Tested hardware and firmware

This setup was verified on July 29, 2026 with:

- 2026 Steam Controller.
- Adafruit product 5199 / Raytac MDBT50Q-RX USB-A receiver.
- OpenPuck 0.9.31 standard firmware.
- Mayflash Magic-X with firmware `M:V1.12 / S:V1.39`.
- Retail Xbox Series X.
- Steam Controller receiver slot 1 paired with OpenPuck.

Basic controller operation was confirmed on the Xbox. Headset support, controller wake, multiplayer, gyro, trackpad mouse behavior, and every haptic or remapping feature were not part of this verification.

## Why both adapters are required

OpenPuck handles the Steam Controller side:

- Maintains the wireless radio link to the Steam Controller.
- Translates controller reports into an emulated USB controller personality.

Magic-X handles the Xbox side:

- Accepts a supported wired controller through its USB-A female port.
- Converts that controller's reports for Xbox.
- Supplies the Xbox-compatible protocol and authentication that OpenPuck does not implement.

The working arrangement is wireless between the Steam Controller and OpenPuck, then wired from OpenPuck through Magic-X to the console. It is not native Microsoft Xbox Wireless.

## 1. Update Magic-X

Update Magic-X before configuring the final chain. The tested firmware was `M:V1.12 / S:V1.39`.

1. Download the current updater from Mayflash:
   - [Magic Adapter Series 2 updater for macOS](https://www.mayflash.com/Update/showdownload.php?lang=en&id=280)
   - [Magic-X firmware for Windows](https://www.mayflash.com/Support/showdownload.php?lang=en&id=276)
2. Open the updater before connecting Magic-X.
3. Hold the button on the side of Magic-X while plugging it into the computer.
4. Release the button after the updater recognizes the adapter.
5. Select **Update**.
6. Do not disconnect Magic-X until the updater reports success.

## 2. Pair the Steam Controller with OpenPuck

Pair OpenPuck on a computer through Steam before attempting the Xbox setup. The controller can retain two receiver slots.

- Start receiver slot 1 with **RB + A + Steam**.
- Start receiver slot 2 with **LB + A + Steam**.

The verified Xbox test used slot 1. A slot that has not been paired with OpenPuck will search indefinitely and will not connect merely because another slot is paired.

For complete pairing and firmware installation steps, see [Use a Steam Controller as an Xbox/XInput controller on Windows](Steam-Controller-XInput-on-Windows.md#alternative-2-openpuck-hardware-xinput).

## 3. Configure persistent PS3 mode

The persistence setting is essential. Without it, OpenPuck returns to Steam puck mode after losing power, so Magic-X receives the wrong USB personality.

1. Connect OpenPuck to a computer.
2. Open the [OpenPuck WebUSB configurator](https://safijari.github.io/openpuck/) in Chrome or Edge.
3. Select the OpenPuck device and confirm the panel reports **connected**.
4. Turn **Persist last mode** on.
5. Select **PS3 (DualShock 3)** under **USB Mode**.
6. Confirm the mode change.
7. Wait for OpenPuck to reboot.

The configurator will remain on **reconnecting** after the switch. This is expected because the clean PS3 mode disables WebUSB. Do not factory erase the receiver or interpret the disconnected panel as a failed switch.

To return to Steam puck mode later, turn on the paired controller, hold all four rear paddles, and press **A**. OpenPuck will reboot into Steam mode and expose WebUSB again.

## 4. Assemble and connect the working chain

Magic-X identifies its wired input when the adapter starts. Assemble the complete stack before inserting it into the console.

1. Remove Magic-X from the Xbox.
2. Insert OpenPuck into the USB-A female port on Magic-X.
3. Turn on the Steam Controller in the slot paired with OpenPuck. For the tested slot 1 setup, hold **RB + A + Steam**.
4. Let the controller search for OpenPuck.
5. Insert the complete Magic-X and OpenPuck stack into the Xbox.
6. Set Magic-X to blue Xbox mode if it is not already blue.
7. Wait for the Steam Controller to connect.
8. Open **Xbox Accessories**, select the additional controller, and use its input test to verify buttons, sticks, D-pad, and triggers.

If Magic-X was already connected when OpenPuck was inserted, remove and reinsert the complete stack with OpenPuck still attached. The verified setup did not begin working until Magic-X restarted and enumerated the already-inserted OpenPuck.

## 5. Understand the Magic-X LED

Magic-X continued flashing blue during the successful wired OpenPuck test. A genuine Xbox controller connected by cable through the same flashing-blue Magic-X also worked.

Do not use a solid blue LED as the success criterion for this wired setup. Verify actual controller input in Xbox Accessories or a game.

## Troubleshooting

### Magic-X appears in Xbox Accessories, but Steam Controller input does nothing

The Xbox Accessories entry proves that Xbox recognizes Magic-X. It does not prove that Magic-X recognizes OpenPuck as its input controller.

1. Confirm OpenPuck was explicitly switched to **PS3 (DualShock 3)**.
2. Confirm **Persist last mode** was on before switching.
3. Keep OpenPuck inserted in Magic-X.
4. Turn on the Steam Controller in the paired receiver slot.
5. Unplug and reinsert the complete Magic-X and OpenPuck stack.
6. Test actual input and ignore the flashing blue LED.

### OpenPuck produces keyboard or mouse input

OpenPuck probably rebooted into Steam puck or Lizard mode instead of persistent PS3 mode. Reconnect it to the configurator, enable **Persist last mode**, select **PS3 (DualShock 3)** again, and reconnect the complete stack.

### OpenPuck works on a PC as an Xbox 360 controller but not on the Xbox

This is expected for OpenPuck alone. Generic Xbox 360/XInput output is not the same as the authenticated protocol required by a retail Xbox One or Xbox Series console.

The following paths were tested:

- `OpenPuck Xbox 360 mode -> Windows PC`: works.
- `OpenPuck alone -> retail Xbox Series X`: does not work as a controller.
- `OpenPuck Xbox 360 mode -> Magic-X -> retail Xbox Series X`: did not work.
- `OpenPuck persistent PS3 mode -> Magic-X blue mode -> retail Xbox Series X`: works.

### Confirm that the Magic-X wired input works

Connect a genuine supported controller to the Magic-X with a USB data cable. In the verified test, a real Xbox controller worked through the same flashing-blue Magic-X. If a genuine supported controller also fails, troubleshoot Magic-X, its firmware, its USB connection, or the cable before changing OpenPuck.

## References

- [OpenPuck repository](https://github.com/safijari/openpuck)
- [OpenPuck WebUSB configurator](https://safijari.github.io/openpuck/)
- [Mayflash Magic-X product and controller compatibility](https://www.mayflash.com/product/showproduct.php?id=51)
- [Mayflash Magic-X firmware](https://www.mayflash.com/Support/showdownload.php?lang=en&id=276)
