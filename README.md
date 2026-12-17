# SB-Talker (Schulbegleitung Dokumentation / HPG)

Eine **100 % lokale Offline-Web-App (PWA)** zur strukturierten Verlaufsdokumentation im Schulalltag und für Hilfeplangespräche (HPG) – ohne Server-Übertragung, werbefrei und mit optionaler **AES-256-GCM-PIN-Verschlüsselung**.

👉 **[Hier klicken, um den SB-Talker direkt als Web-App zu öffnen](https://konzept23.github.io/sb-talker/)**

---

## Auf dem Smartphone oder PC als App installieren (PWA)

Dank integriertem Web-Manifest (`manifest.json`) und Service Worker (`sw.js`) lässt sich der SB-Talker wie eine eigenständige App installieren und dauerhaft offline nutzen:

1. Den Link oben im Browser öffnen (**Chrome** auf Android/Desktop oder **Safari** auf iOS/iPadOS).
2. Im Browser-Menü **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“** (iPhone/iPad: Teilen-Symbol → **„Zum Home-Bildschirm“**) wählen.
3. Der SB-Talker startet danach mit eigenem Logo im Vollbildmodus und speichert alle Daten ausschließlich lokal auf dem Endgerät (`localStorage`).

---

## Funktionsumfang im Überblick

* **5-Schritte-Talker:** Schnelle Erfassung von Unterrichtsphase, Baustein, Beobachtung, Maßnahmen (inkl. Mehrfachauswahl) und 3×3-Ampel-Wirkungsmatrix.
* **Tägliche Medikation & Systemischer Tages-Check-in:** Einzeiliger Medikations-Status mit Tages-Reset sowie Umfeldbewertung (Klassendynamik, Lehrkraft, Elternarbeit, Träger).
* **Pensum & Nachteilsausgleich:** Optionale Erfassung des Bearbeitungsumfangs in Sollzeit (`0 %` bis `100 %`) inklusive automatischem Nachteilsausgleichs-Hinweis im Bericht.
* **Hausaufgaben & Planer-Schnittstelle:** Direkt-Memos per Tastatur oder Spracheingabe sowie CSV-Export für den Hausaufgaben-Puffer-Planer.
* **HPG-Auswertung & Archiv:** Automatischer Kausal-Verlaufsbericht, Fach-/Vertretungsvergleich, Tages-/Monatsarchiv und CSV-Export.
* **Datenschutz & Sicherheit:** 100 % Offline-Datenhaltung, optionaler PIN-Tresor (PBKDF2 / AES-256-GCM), verschlüsselte Backups, Safe-Join-Import und anonymer Baukasten-Export (0 % Personendaten).

---

## Dokumentation, Änderungen & Lizenz

* 📖 **Benutzerhandbuch (PDF):** Aktuelle Anleitung (Version 1.8.0 Beta) direkt oben in der Dateiliste dieses Repositories.
* 📝 **Änderungsprotokoll:** Alle Versionen und Neuerungen findest du im [CHANGELOG.md](CHANGELOG.md).
* 📜 **Lizenz:** Open Source unter der [MIT-Lizenz](LICENSE) – frei nutzbar, kopierbar und anpassbar bei Beibehaltung des Copyright-Hinweises.
* 💻 **Entwicklung:** Heiko Limbeck / Konzept23 ([www.konzept23.de](https://www.konzept23.de))

---

## ☕ Projekt freiwillig unterstützen

Der SB-Talker ist und bleibt dauerhaft kostenlos, werbefrei und Open Source. Wenn dir die App im Schulalltag Zeit spart und du die Weiterentwicklung unterstützen möchtest, freue ich mich über einen virtuellen Kaffee:

👉 **[Über Ko-fi unterstützen](https://ko-fi.com/heikolimbeck)** *(freiwillige Unterstützung, keine Spende im steuerlichen Sinne)*
