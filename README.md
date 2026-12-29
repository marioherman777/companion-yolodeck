# YoloDeck Plugin for Bitfocus Companion

Use the YoloLiv YoloDeck (USB `5500:1001`, 15 LCD keys) with [Bitfocus Companion](https://github.com/bitfocus/companion).

This is a fork of [companion-surface-mirabox-stream-dock](https://github.com/bitfocus/companion-surface-mirabox-stream-dock) with YoloDeck support added. Unofficial, not affiliated with YoloLiv or Bitfocus. Built together with AI (Anthropic Claude): the idea, the testing on real hardware and the troubleshooting are human, much of the code is AI-written.

## Status

- Tested on Linux (Nobara 44, Companion 5.1.5): key images, orientation, key press and release, page switching
- The final version has had only short testing (several minutes of heavy key tapping), no long-running or live event use
- Windows and macOS: **not tested**

The module only changes what is shown on the keys. It does not flash firmware.

## Known issues

On the tested unit, key changes that happen while images are being sent can get lost, and sometimes the USB input stops working completely (`input irq status -75` in the kernel log) until you unplug the device and plug it in again. The module works around this, which has these effects:

- A pressed key is normally highlighted at once; other key images are updated after you release it (or after holding it for 2 seconds)
- A full page redraw takes about one second
- Now and then a key release is lost: the key stays highlighted and its release actions do not run until you press it again

The workaround reduces the problem but cannot guarantee it never happens. The cause is not confirmed.

## Installation

These steps were tried once on Linux with fresh Companion settings (the udev rule was already in place).

1. Download `companion-yolodeck-v0.1.0.zip` or `companion-yolodeck-v0.1.0.tgz` (same content) from Releases and extract it into an empty folder, for example `~/companion-dev-modules` (you get a `pkg` folder inside it)
2. Linux only: get [60-yolodeck.rules](60-yolodeck.rules) and run `sudo cp 60-yolodeck.rules /etc/udev/rules.d/ && sudo udevadm control --reload-rules && sudo udevadm trigger`, then replug the device
3. In the small Companion **launcher** window (not the web page): cog icon, **Developer** section, turn on **Enable Developer Modules** and set **Developer Modules Path** to that folder. Without this you only get the store version, which does not know the YoloDeck
4. In the Companion setup wizard, or later in the button settings, use a grid of 3 rows and 5 columns. Then, in Companion: Surfaces, add the **Mirabox Stream Dock** integration and set its module version to **Dev**
   If Companion asks to apply USB permissions, you do not need it when the udev rule above is installed
5. Quit OpenDeck or any other program using the YoloDeck

## Build

Needs Node 22.18 or newer (22.x) and Yarn 4. The result is `mirabox-stream-dock-1.3.0.tgz`.

```sh
yarn install
yarn package
```

## Credits and license

Based on the Mirabox Stream Dock surface module by Bitfocus and its contributors. MIT, see [LICENSE](LICENSE). The prebuilt package contains third-party components, see [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES).
