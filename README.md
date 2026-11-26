# Finsternis-Simulator

Interaktive Web-App zur Entstehung von Sonnen- und Mondfinsternissen: Raumansicht von Erde, Mond und Sonne, umschaltbare Mondbahn (0° / 5,1°) und der Blick von der Erde zur Sonne und zum Mond.

Die App läuft komplett im Browser, braucht keinen Server und funktioniert nach dem ersten Öffnen auch offline.

## Inhalt

| Datei | Zweck |
|---|---|
| `index.html` | die App |
| `manifest.webmanifest` | Name, Farben und Symbole für die Installation |
| `sw.js` | Offline-Speicher (Service Worker) |
| `icons/` | App-Symbole |

## Auf GitHub Pages veröffentlichen

1. Auf GitHub ein neues Repository anlegen, z. B. `finsternis`.
2. Alle Dateien aus diesem Ordner hochladen (*Add file → Upload files*). Den Ordner `icons` mit hochladen, die Struktur muss erhalten bleiben.
3. *Settings → Pages*: unter *Branch* `main` und `/ (root)` wählen, speichern.
4. Nach ein bis zwei Minuten ist die App erreichbar unter
   `https://<dein-benutzername>.github.io/finsternis/`

## Auf dem iPad installieren

1. Die Adresse in **Safari** öffnen.
2. *Teilen* → **Zum Home-Bildschirm**.
3. Die App startet danach im Vollbild wie eine normale App und läuft auch ohne Internet.

Für verwaltete Schul-iPads kann die IT die Adresse als Web-App bzw. Web-Clip über die Geräteverwaltung (MDM) auf alle Geräte verteilen.

## Änderungen veröffentlichen

Nach einer Änderung an `index.html` in `sw.js` die Versionsnummer erhöhen (`finsternis-v1` → `finsternis-v2`). Sonst zeigen bereits installierte Geräte weiter die alte Fassung. Die neue Fassung erscheint beim übernächsten Öffnen der App.

## Hinweise

- Ob eine Finsternis stattfindet, wird mit echten Bahndaten berechnet. Die Zeiten stimmen auf wenige Minuten.
- Größen und Abstände sind nicht maßstabsgetreu, die Bahnneigung wird im Raumbild 6-fach überhöht (abschaltbar).
- Die Fenster „Blick von …“ zeigen den Himmel von einem wählbaren Ort aus (Standard: Backnang), mit Tag, Nacht und Horizont.
- Die Schrift „Lexend“ kommt von Google Fonts. Ohne Internet beim allerersten Start nutzt die App die Systemschrift.
