# Lopx1 apps

Android apps I make for myself and my family. This repository only holds the signed APKs (in
[Releases](https://github.com/Lopx1/lopx1-apps/releases)) and a README for each app. The source code
is not public.

| App | What it does | Releases named |
|---|---|---|
| [Central de Operaciones](central/README.md) | Personal control center: expenses, my PC, home assistant | `Central de Operaciones X.Y.Z` |
| [Freno](freno/README.md) | Adds a short pause before opening distracting apps | `Freno N` |
| [Monitor PC](pcmonitor/README.md) (Windows) | Shows the PC's CPU, GPU, RAM and FPS on the phone | `Monitor PC X.Y.Z` |

The apps are in Spanish. Monitor PC is a Windows program (a zip, not for Obtainium).

## Install and keep them updated (Obtainium)

[Obtainium](https://github.com/ImranR98/Obtainium) installs apps from GitHub releases and updates them
by itself. Since all the apps live in this one repository, each one needs a filter:

1. In Obtainium, tap **Add App** and paste `https://github.com/Lopx1/lopx1-apps`.
2. Under the GitHub options, set **Filter release titles by regular expression** to the app name:
   - Central de Operaciones: `^Central de Operaciones `
   - Freno: `^Freno `
3. Turn on **Fallback to older releases**, so it finds the app's latest release even when the newest
   one in the repository belongs to another app.
4. Leave **Verify latest tag** off.
5. Tap **Add**, then **Install**.

Every release also includes `LICENCIAS-TERCEROS.txt`, the licenses of the open source libraries inside
the APK.

## Signing

Each app is always signed with the same key, so updates install over the previous version and keep
your data.
