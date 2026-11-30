# Freno

*Freno* means "brake". An Android app that adds a small, deliberate pause before opening TikTok,
Instagram or any other app you pick.

The goal is not "use your phone less". It is to unlearn the habit of expecting a new reward every few
seconds, so a film, a long game or a task stops feeling impossible. When you open a braked app, Freno
shows a short wait first (a random 4 to 13 seconds that never grows), and then lets you in. It never
kills apps and never stops your music.

Interface in Spanish, English, Russian and Chinese.

- Package: `com.adrian.appfreno`
- Android 12 or newer.
- Releases: titles start with `Freno` (see the [main README](../README.md) for Obtainium).

## Permissions

Freno needs a few special permissions, all used only on the device:

- **Accessibility service**: to notice when a braked app comes to the front.
- **Usage access** and **display over other apps**: to show the pause on top of it.
- **Notifications**, **foreground service**, **start at boot** and **ignore battery optimizations**:
  so Android does not stop it in the background.

Nothing is sent anywhere. The app has no internet permission.

## License

Free to install and use. The source code is not public. The open source libraries inside the app
(AndroidX, Jetpack Compose, Kotlin) are under the Apache License 2.0; see `LICENCIAS-TERCEROS.txt`,
attached to every release.
