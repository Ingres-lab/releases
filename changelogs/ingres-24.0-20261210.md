# Neo OS 0.5 Beta: Linux 6.12, POCO F4 GT / Redmi K50 Gaming (`ingres`)

> **Pre-release, new kernel generation.** Back up your data before flashing. This build moves from Linux 6.6 to **Linux 6.12**; report anything that worked on 0.4 and broke here.

LineageOS 24.0 (Android 17) · Linux 6.12.81 GKI (android16-6.12) · Security patch 2026-10-01

## Highlights
- **Linux 6.12 kernel.** A new port on the android16-6.12 Android common kernel, with the full ingres vendor driver stack (display, GPU, camera, video, audio, charging, fingerprint, touch).
- **KernelSU-Next built in** (v3.4.2).
- **ntsync from Linux 6.17** for Wine/Proton games, with the sync-wake hint.
- **Full Linux container support** in the kernel.

## Neo Parts
- **New Launcher page:** turn the recents "Clear all" button on or off, and choose the gesture pill style: default, wallpaper accent colour, or hidden.
- **New CPU hotplug page (Tools):** take CPUs 1–7 offline or bring them back, for testing and battery experiments. Changes last until reboot.

## Performance
- The kernel uses Google's AutoFDO profile merged with one recorded on this phone.
- Remaining runtime-cost hardening is off (stack protector, FORTIFY_SOURCE, KFENCE), as in 0.4.
- WALT now wakes threads that ping-pong with each other on the waking CPU, which cuts cross-core hand-offs in games.

## Fixes and bring-up on 6.12
- Display: pixel clock fractions for the DSC panel, IOMMU address window and GPU init as on 6.6.
- Storage encryption: the hardware key manager (HWKM) works, and its modules are in the boot ramdisk.
- PMIC/SPMI bus mapping, ADSP SLIMbus start-up, fingerprint (FPC1540, Goodix) and touch load correctly.
- Charger: no wireless-charging queries on a phone without a coil, and fewer false errors in the log.
- Legacy rmnet control API kept, so mobile data's vendor services work unchanged.
- **Wi-Fi calling:** a small service keeps the route that carries the modem's Wi-Fi calling traffic out over Wi-Fi, and restores it if Android's network service restarts.

## Known issues
- This is the first public 6.12 build: expect rough edges. If something breaks, send a log from Neo Parts.
- Some users report smoother-looking FPS numbers but less even frame pacing in games compared with stock LineageOS; this is being investigated.
- Ultrasound proximity and Now Playing: same as 0.4.

## Install
- **From 0.4:** Updater → check for updates, or Updater → ⋮ → Local update with the downloaded zip.
- **Fresh install:** flash from recovery, as with earlier releases.
