# Pixel Beam Studio — Automatic EXE & APK Builder

Is repository ko GitHub par upload karte hi **GitHub Actions** automatically dono apps build kar dega:
- **Windows EXE:** `PixelBeamStudio-Portable.exe` (seedha chalayein) aur `PixelBeamStudio-Setup.exe` (installer)
- **Android APK:** `PixelBeamStudio-Android.apk` (Android phone par install karein)

## Kaise Use Karein (3 Asaan Steps)
1. GitHub par ek nayi repository banayein (e.g. `pixel-beam-studio`).
2. Is ZIP ko extract kar ke **saari files aur `.github` folder** apni repository ki `main` branch mein upload/push kar dein.
3. GitHub par **Actions** tab kholein → **Build Pixel Beam Studio (EXE & APK)** run complete hone ka wait karein (~3–5 minutes) → neeche **Artifacts** section se apni `.exe` aur `.apk` files download kar lein!
