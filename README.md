# PlanVision3D · Aufgabenzentrale

Ein Kanban-basiertes Todo-System für Kundenaufträge von **PlanVision3D** – komplett ohne Server, läuft direkt im Browser.

![Design](https://img.shields.io/badge/Design-%23E95325-E95325) ![Statisch](https://img.shields.io/badge/Hosting-GitHub%20Pages-1D1D1B)

## Funktionen

- **Dashboard** mit allen aktuellen Kunden, offenen Aufgaben, Überfällig-Zähler und nächsten Fristen
- **Kunden** anlegen, bearbeiten, archivieren, löschen – mit Farbe, Kontaktdaten und Projekten
- **Aufgaben** mit Titel, Beschreibung, Priorität (niedrig/mittel/hoch), Status (offen/in Bearbeitung/erledigt), Aufgabentyp (Website, Visualisierung, Rechnung, Werbeanzeige, …), verantwortlichem Mitarbeiter, interner + Kunden-Deadline, Arbeitsaufwand, Labels, farbiger Markierung, Freigabestatus, Wiedervorlage und wiederkehrenden Aufgaben (Hosting, Rechnungen, Kampagnenkontrolle)
- **Kanban-Board** mit Drag & Drop sowie **Listenansicht**, Suche und Filter
- **Checklisten / Unteraufgaben**, **Kommentare** und **Verlauf** (wer hat wann was geändert)
- **Anhänge & Bilder** (werden automatisch verkleinert) sowie **Google-Drive-Links**
- **Kalender**: Monatsansicht mit markierten internen Deadlines, Kunden-Deadlines und Wiedervorlagen
- **Benachrichtigungen** für fällige, überfällige und wiedervorgelegte Aufgaben (Glocke oben rechts)
- **Bausteine**: alle Leistungen aus dem Angebots-Konfigurator (planvision3d.de/angebot) als fertige Aufgaben-Vorlagen inkl. Checklisten
- **PDF-Import**: Angebots-PDF hochladen → Leistungsübersicht wird automatisch erkannt und als Aufgaben (mit Preisen, Angebotsnummer und passenden Checklisten) angelegt
- Aufgaben **abhaken, duplizieren, archivieren, löschen, bearbeiten**

## Firebase (Cloud-Sync, Login, Anhänge, Hosting)

Die App ist mit dem Firebase-Projekt **planvision-todo** verbunden:

- **Authentication** (E-Mail/Passwort): Team-Login, nur angemeldete Nutzer haben Zugriff
- **Firestore**: Echtzeit-Synchronisierung aller Kunden, Projekte und Aufgaben zwischen allen Geräten (inkl. Offline-Cache)
- **Storage**: Datei- und Bild-Anhänge (Bilder werden vor dem Upload komprimiert, max. 20 MB)
- **Hosting**: Deployment auf https://planvision-todo.web.app

👉 **Einrichtung & Deployment: siehe [ANLEITUNG.md](ANLEITUNG.md)** (Kurzfassung: Authentication + Firestore + Storage in der Console aktivieren, dann `firebase deploy`).

Ist Firebase nicht erreichbar, läuft die App automatisch im **Offline-Modus** mit lokaler Speicherung; beim ersten Login werden vorhandene lokale Daten automatisch in die Cloud übernommen. Export/Import als JSON (Einstellungen) bleibt als Backup erhalten.

## Technik

- Eine einzige `index.html` – Vanilla JS, kein Framework, kein Build-Schritt
- Firebase JS SDK v12 als ES-Module vom offiziellen Google-CDN
- `vendor/` enthält [pdf.js](https://mozilla.github.io/pdf.js/) für den Angebots-Import (lokal gebundelt)
- Sicherheitsregeln: `firestore.rules`, `storage.rules` (Zugriff nur mit Login)
- Farbschema: `#E95325` · `#1D1D1B` · `#878787` · `#BBBFBF` · `#FFFFFF`

## Lokal nutzen

Am einfachsten über einen kleinen Webserver starten (nötig für PDF-Import und Firebase):

```bash
python3 -m http.server 8080
# dann http://localhost:8080 öffnen
```
