# Central de Operaciones

A small personal "control center" for Android, written in Rust with [Slint](https://slint.dev).
One app for the things I check every day from my phone:

- **Expenses** (*Gastos*): quick entry, monthly summary, pesos and dollars. Stored on the phone and
  synced to my own Supabase project.
- **PC**: live CPU/GPU/disk of my computer, wake it up (Wake-on-LAN, also from outside home) and shut
  it down. It talks to a companion program running on the computer, at home or through Tailscale.
- **Che Pibe**: chat with my home assistant bot, which runs on an Android phone (Termux).
- Shortcuts to my Chess/Sudoku app, ADB-over-Wi-Fi toggle and sync status.

The interface is in Spanish (Río de la Plata), made for small screens and touch. It is built for my own
setup: without my PC, server and account most screens will stay empty.

- Package: `uy.adrian.central`
- Android 8.0 or newer, 64-bit ARM.
- Releases: titles start with `Central de Operaciones` (see the [main README](../README.md) for
  Obtainium).

## License

Free to install and use. The source code is not public.

Made with [Slint](https://slint.dev), used under the Slint Royalty-free License 2.0. The licenses of the
other open source libraries inside the app are in `LICENCIAS-TERCEROS.txt`, attached to every release.

<a href="https://slint.dev"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-whitebg.png" alt="Made with Slint" height="60"></a>
