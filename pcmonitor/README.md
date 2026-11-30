# Monitor PC

A small Windows program that shows your PC's live stats on your phone, over your home Wi-Fi: CPU,
GPU (with temperature and power on AMD), RAM, VRAM, disks and the FPS of the game in front.
It is the PC side of *Central de Operaciones*, but any phone browser can use it.

- Windows 10 or 11, 64-bit.
- Releases: titles start with `Monitor PC`. Each one is a zip, not an APK.

## Use it

1. Download `pcmonitor-X.Y.Z.zip` from the latest `Monitor PC` release and unzip it anywhere.
2. Keep the `presentmon` folder next to `pcmonitor.exe`: it is what measures FPS.
3. Run `pcmonitor.exe`. It has no window and serves a page on port 8787.
4. On your phone, open `http://<your PC's IP>:8787`. Windows may ask to allow it in the firewall.

Only devices on your home network (or on your Tailscale network) can connect. Nothing goes to the
internet. To start it with Windows, put a shortcut to `pcmonitor.exe` in `shell:startup`.

## License

Free to use. The source code is not public. The zip includes
[PresentMon](https://github.com/GameTechDev/PresentMon) by Intel (MIT License, see
`presentmon\LICENSE-PresentMon.txt`) and lists the other open source parts in `LICENCIAS-TERCEROS.txt`.
