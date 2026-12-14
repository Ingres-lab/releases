# Neo OS 0.6.0 Beta: Linux 6.12, POCO F4 GT / Redmi K50 Gaming (`ingres`)

LineageOS 24.0 (Android 17) · Linux 6.12.81 GKI (android16-6.12) · Security patch 2026-10-01

## Highlights
- **GPU overclock (Neo Parts → Gaming → Overclock):** 830 MHz instead of 818 MHz, at a higher voltage. It applies right away and stays on after a reboot. That is about 1.5% more GPU speed, with more heat. 830 MHz is the highest clock this chip allows: its hardware frequency limiter stalls the GPU at 833 MHz and above.
- **Bluetooth LE Audio:** LC3 unicast, Auracast broadcast and broadcast assistant, coordinated sets (earbud pairs), hearing aids, plus volume, media and call control. Audio goes through the software data path. If it causes trouble, turn it off with Developer options → "Disable Bluetooth LE audio".
- **Adaptive white balance (Neo Parts → Display):** the front colour sensor sets the screen's white point to match the light around you. It is off by default.

## Gaming
- Game performance mode was retuned. The default floor is now **35%** (Balanced): in testing, 35% missed about as few frames as 50%. While a game is in front, the big and prime cores also skip their deepest sleep state (2.15 ms exit) and Wine/Proton threads count as boosted. In testing this took missed frames close to 0%.
- Games are no longer capped at 60 Hz by default. Android capped every detected game at 60 Hz, including Winlator and emulators from the Neo Parts game list; now the refresh rate follows the content.

## Gestures and sensors (Neo Parts → Gestures)
- **Face down:** silence incoming calls, or silence them and turn on Do Not Disturb.
- **Pocket protection:** the screen does not wake while the proximity sensor is covered.
- **Lift to check phone.**

## Other changes
- Google Photos uses the Pixel profile by default and keeps its 2016 Pixel preload features.
- Android System Intelligence now handles smart replies and actions in notifications and smart text selection, as on Pixels.
- The VoLTE / VoWiFi status bar icon also appears when the IMS service starts after SystemUI.
- Wi-Fi calling route: the rule is now restored right away after netd flushes it.
- Build fix: the device-tree overlay always comes from the 6.12 kernel build, so the 0.5 fastboot problem cannot happen again.

## Known issues
- Bluetooth can stop working after suspend on 6.12 (controller hardware error). Turning Bluetooth off and on, or rebooting, brings it back. This is being investigated.
- Some users report less even frame pacing in games than on stock LineageOS; the game mode changes above target this. Please report your results.
- Ultrasound proximity and Now Playing: same as 0.4.

## Install
- **From 0.4 / 0.5.1:** Updater → check for updates, or Updater → ⋮ → Local update with the downloaded zip.
- **Fresh install:** flash from recovery, as with earlier releases.
