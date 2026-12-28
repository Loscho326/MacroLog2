# MacroLog als iOS-App bauen (ohne Mac)

Da Xcode und der iOS-Compiler nur auf macOS laufen, erzeugt ein **GitHub-Actions-Workflow** in der Cloud automatisch sowohl das fertige **Xcode-Projekt** als auch eine installierbare (unsignierte) **`.ipa`-Datei**.

## Was bereits vorbereitet wurde
- [package.json](package.json) & [capacitor.config.json](capacitor.config.json) – Capacitor-7-Konfiguration (`com.macrolog.app`, Dark Background `#0b0b0c`, Safe Areas, `capacitor://localhost` für Kamera/`getUserMedia`)
- [icon-1024.png](icon-1024.png) – 1024×1024-PNG ohne Transparenz (Pflicht für iOS App Icons)
- [index.html](index.html) – Service Worker wird nur noch auf `http:`/`https:` registriert, nicht in der nativen App
- [.github/workflows/ios-build.yml](.github/workflows/ios-build.yml) – Baut auf `macos-latest` das Xcode-Projekt (mit Kamera-/Foto-Berechtigungen in `Info.plist`) und die unsignierte `.ipa`

---

## Schritt 1: Auf GitHub hochladen (geht auch ohne `git` im Browser)
1. Lege auf [github.com](https://github.com) ein neues Repository an (z. B. `MacroLog-iOS`, **Public** für unbegrenzte kostenlose Actions-Minuten – oder **Private**, dort gibt es 2.000 Freiminuten/Monat; macOS-Minuten zählen 10×, also ~200 Build-Minuten/Monat frei).
2. Klicke auf **uploading an existing file** und lade **alle Dateien aus diesem Ordner** hoch (`index.html`, `zxing.min.js`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-1024.png`, `apple-touch-icon.png`, `package.json`, `capacitor.config.json`, `.gitignore`).
3. **Wichtig:** Der Browser-Upload überspringt oft versteckte Ordner wie `.github`. Lege die Workflow-Datei deshalb direkt auf GitHub an:
   - **Add file → Create new file**
   - Dateiname: `.github/workflows/ios-build.yml`
   - Inhalt aus der lokalen Datei `.github/workflows/ios-build.yml` einfügen und **Commit changes** klicken.

*(Falls du die Bundle-ID später ändern willst, passe `appId` in `capacitor.config.json` an.)*

---

## Schritt 2: Build starten & Dateien herunterladen
1. Öffne im GitHub-Repository den Tab **Actions**.
2. Der Build startet beim Commit automatisch – oder klicke links auf **Build iOS App (MacroLog)** → **Run workflow**.
3. Nach ~2–4 Minuten erscheinen unten unter **Artifacts** zwei Downloads:
   - **`MacroLog-unsigned-ipa`** → Die fertige `.ipa`-Datei für dein iPhone.
   - **`MacroLog-Xcode-Project`** → Das komplette generierte Xcode-Projekt (`ios/App/App.xcodeproj`), falls du es später auf einem Mac öffnen oder im App Store veröffentlichen willst.

---

## Schritt 3: `.ipa` auf dein iPhone installieren (Windows, kostenlos)
1. Installiere **Sideloadly** (Windows) oder nutze **AltStore / SideStore**.
2. Entpacke die heruntergeladene `MacroLog-unsigned-ipa.zip`, ziehe `MacroLog-unsigned.ipa` in Sideloadly.
3. Verbinde dein iPhone per USB-Kabel, melde dich mit deiner normalen **Apple-ID** an und klicke auf **Start** – Sideloadly signiert und installiert die App automatisch.
4. Auf dem iPhone einmalig unter **Einstellungen → Allgemein → VPN & Geräteverwaltung** deiner Apple-ID vertrauen.

> **Hinweis:** Mit einer kostenlosen Apple-ID muss die Signierung alle **7 Tage** erneuert werden (Sideloadly/AltStore/SideStore können das automatisch im WLAN). Für unbegrenzte Signierung / TestFlight / App Store wird ein **Apple Developer Account (99 USD/Jahr)** benötigt.

---

## Bekannte Hinweise für die erste Version
- **Barcode-Scanner & Fotos:** Die Berechtigungen (`NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription`) werden automatisch gesetzt. Bitte direkt auf einem echten iPhone testen (Kamera + Open Food Facts API).
- **Speicher:** Die App nutzt weiterhin `localStorage` inkl. base64-Fotos. Bei vielen Fotos lohnt sich später der Umstieg auf `@capacitor/filesystem` + `@capacitor/preferences`.
- **Haptik / Teilen:** Funktionieren aktuell über deine bestehenden Web-Fallbacks. Bei Bedarf lassen sich `@capacitor/haptics` und `@capacitor/share` einfach ergänzen.
