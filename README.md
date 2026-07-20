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

## Veröffentlichen mit GitHub Pages

1. Dieses Repo auf GitHub pushen
2. Auf GitHub: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / root**
3. Nach ca. 1 Minute ist die App unter `https://<benutzername>.github.io/<repo-name>/` erreichbar

```bash
git remote add origin https://github.com/<benutzername>/<repo-name>.git
git push -u origin main
```

## Daten & Synchronisierung

Alle Daten werden **lokal im Browser** gespeichert (localStorage) – es verlässt nichts das Gerät.
Für den Wechsel zwischen Handy und Computer: **Einstellungen → Daten exportieren (JSON)** und auf dem anderen Gerät importieren.

> Hinweis: Da die Speicherung pro Browser/Gerät erfolgt, gibt es keine automatische Live-Synchronisierung. Die App kann später auf ein Backend (z. B. Firebase/Supabase) umgestellt werden, ohne die Oberfläche zu ändern.

## Technik

- Eine einzige `index.html` – Vanilla JS, kein Framework, kein Build-Schritt
- `vendor/` enthält [pdf.js](https://mozilla.github.io/pdf.js/) für den Angebots-Import (lokal gebundelt, kein CDN nötig)
- Farbschema: `#E95325` · `#1D1D1B` · `#878787` · `#BBBFBF` · `#FFFFFF`

## Lokal nutzen

Am einfachsten über einen kleinen Webserver starten (nötig für den PDF-Import):

```bash
python3 -m http.server 8080
# dann http://localhost:8080 öffnen
```
