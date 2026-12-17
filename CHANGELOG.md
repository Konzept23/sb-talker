# Changelog – SB-Talker (HPG-Dokumentation)

Alle wesentlichen Änderungen am **SB-Talker** werden in dieser Datei dokumentiert.

---

## [1.8.0 Beta] – 2026-12

### Hinzugefügt & Aktualisiert
* **Benutzerhandbuch aktualisiert:** Neues PDF-Benutzerhandbuch für Version **1.8.0 Beta** (ersetzt die bisherige v1.6.0-Ausgabe).
* **Freiwillige Unterstützung:** Aktiver Ko-fi-Unterstützungs-Link (`heikolimbeck`) in `index.html`, `README.md` und GitHub-Sponsor-Konfiguration eingebunden.

### Behoben
* **GitHub-Sponsoring:** Konfigurationsdatei korrekt nach `.github/FUNDING.yml` verschoben, damit der Sponsor-Button direkt im Repository angezeigt wird.

---

## [1.7.x Beta – PWA- & Praxis-Update] – 2026-11

### Hinzugefügt & Verbessert
* **Progressive Web App (PWA):** Web-App-Manifest (`manifest.json`) und Service Worker (`sw.js`) für echte Offline-Installation und Startbildschirm-Nutzung ergänzt.
* **Unterschriften-Erinnerung:** Hinweis-/Erinnerungsfunktion für Unterschriften ergänzt und Service-Worker-Cache entsprechend aktualisiert.

---

## [1.6.0 Beta] – 2026-11

### Hinzugefügt
* **Bearbeitungsumfang / Pensum in Sollzeit:** Optionale 5-Chip-Leiste (`0 %`, `¼`, `½`, `¾`, `✓ 100 %`) in Schritt 5, automatischer **Nachteilsausgleichs-Hinweis** im HPG-Bericht (Karte 3b & Abschnitt 3d), neue CSV-Spalte `Aufgabenpensum_Sollzeit` sowie Ein-/Ausschalter im Baukasten.
* **Neuer Baustein „Sport & Schwimmen“:** Eigener pädagogischer Baustein sowie zwei neue Praxis-Unterrichtsphasen (*Praxis / Spiel / Bewegung* und *Umkleide / Aufbau / Wechsel*).
* **Anonymer Baukasten-Export:** 1-Klick-Export eigener Bausteine, Fächer und Phasen garantiert ohne Personendaten und ohne Medikamentenliste (inkl. automatischer Safe-Join-Erkennung beim Import).
* **Open-Source- & Rechtliches-Paket:** Entwickler-Impressum (§ 5 DDG, Heiko Limbeck / Konzept23), erweiterte DSGVO-Hinweise (inkl. GitHub Pages & externe Links), vollständiger MIT-Lizenztext in der App sowie `LICENSE`-Datei im Repository.
* **Erstveröffentlichung auf GitHub Pages:** Live-Bereitstellung inkl. App-Icon (`icon-192.png`) und überarbeitetem Benutzerhandbuch (v1.6.0 Beta).

### Verbessert
* **Startansicht / Ersteinrichtung:** Aufgeräumter Kopfbereich ohne leere Reiter, neue 6. Vorlagen-Kachel **„Alle Bausteine“** im 2×3-Raster und geschütztes Namensfeld mit Eingabehinweis.

---

## [1.5.0] – 2026-10

### Hinzugefügt
* **Tägliche Medikation:** Einzeiliger Status-Button (`⚠ Medi`, `✓ Medi`, `⊘ Medi`) mit 3-stufiger Ampel-Optik, automatischem Tages-Reset, Pop-up-Workflow, 3-Stufen-Pool im Baukasten und eigenständigem HPG-Berichtsabschnitt 8.
* **CSV-Export für Hausaufgaben-Puffer-Planer:** Neuer Export-Button (`Datum;Fach;Aufgabe;Notiz`) zur direkten Übernahme der erfassten Hausaufgaben.

### Verbessert
* **Räumliche Trennung im Baukasten:** Optische Gliederung in drei getrennte Bereiche (*Talker-Kacheln*, *Systemischer Tages-Check-in*, *Tägliche Medikation*) inklusive erweitertem Safe-Join.
* **Hausaufgaben-Schnellzugriff:** Farblich (türkis) hervorgehoben und auf Position 1 der HPG-Auswertung verschoben.

---

## [1.4.4] – 2026-10

### Geändert
* **5-Schritte-Talker-Oberfläche:** Erweiterung auf 5 Schritte – Schritt 1 zeigt die Unterrichtsphasen als große, direkt antipppbare Kacheln im einheitlichen Design der Folgeschritte.
* **Unterrichtsphasen-Baukasten:** Einzelne Unterrichtsphasen je Klient ein-/ausschaltbar sowie Anlage eigener Phasen (Hauptsatz + Bemerkung) ergänzt.

---

## [1.4.3] – 2026-10

### Hinzugefügt (Basis-Release)
* **4-Schritte-Talker:** Kachelbasierte Dokumentation mit Maßnahmen-Mehrfachauswahl und 3×3-Ampel-Wirkungsmatrix (`0 %` bis `100 %`).
* **Direkt-Memos & Systemischer Tages-Check-in:** Freitext-/Spracheingabe für Vorfälle, Hausaufgaben und allgemeine Infos sowie Umfeld-Bewertung.
* **HPG-Auswertung & Archiv:** Fach- und Vertretungsvergleich, Kausal-Verlaufsbericht, Tages-/Monatsfilter, CSV-Export sowie *Alle auf / Alle zu*-Umschalter.
* **Sicherheit & Datenaustausch:** Optionaler PIN-Tresor (PBKDF2 / AES-256-GCM), verschlüsseltes JSON-Backup, Safe-Join-Import sowie erstes illustriertes DIN-A4-PDF-Benutzerhandbuch.
