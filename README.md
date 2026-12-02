# Quiz-Soundboard

Aktuelle Entwicklungsversion: **1.0.1**.

Android Quiz-Soundboard mit Bluetooth-Audioausgabe.

A minimal Android soundboard with two configurable MP3 buttons, Bluetooth audio routing and volume controls.

## Funktionen

- Richtig, Falsch und STOP
- Eigene MP3-Dateien importieren
- Bluetooth-Verbindungsprüfung
- Hauptlautstärke und optional individuelle Lautstärkeregler
- Optionaler Nicht-stören-Modus
- Dauerhafte Einstellungen und Beenden mit Bestätigung

## Installation und Build

Android Studio, SDK 35, JDK 17, Android Gradle Plugin 8.7.3 und Gradle 8.9. Projektordner öffnen und Gradle synchronisieren. Falls kein Wrapper vorhanden ist, Gradle 8.9 lokal konfigurieren oder `gradle wrapper --gradle-version 8.9` ausführen.

Über Build > Generate App Bundles or APKs > Generate APKs die APK erstellen. Ausgabe: `app/build/outputs/apk/debug/app-debug.apk`.

Android 9 oder neuer. Bluetooth-Lautsprecher koppeln und beide MP3-Dateien über die Einstellungen importieren. Keine MP3-Dateien enthalten.

## Hinweise

Bluetooth-Routing ist eine Android-Präferenz und keine garantierte exklusive Ausgabe. Bei Verbindungsabbruch kann kurzzeitig Ton über den Handylautsprecher gelangen. Nicht stören wird bei regulärem Beenden wiederhergestellt, nicht garantiert bei erzwungenem Prozessabbruch. Medienwiedergabe muss erlaubt bleiben. MAIN steuert die Android-Medienlautstärke. Individuelle Regler und Nicht stören sind standardmäßig deaktiviert.

Build und Gerätetest der aktuellen Projektversion stehen noch aus.

## Credits und KI-Nutzung

Design und Entwicklung: JN-Kreativ.

Die App wurde nach Vorgaben von JN-Kreativ mit Unterstützung von ChatGPT (OpenAI) entwickelt. KI wurde zur Erstellung des Quellcodes und des App-Icons eingesetzt.

## Lizenz

[MIT-Lizenz](LICENSE) · Copyright (c) 2026 JN-Kreativ.
