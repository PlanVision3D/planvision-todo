# Firebase einrichten & veröffentlichen – Schritt für Schritt

Die App ist bereits fertig mit deinem Firebase-Projekt **planvision-todo** verbunden.
Du musst nur noch drei Dinge in der Firebase Console aktivieren und einmal deployen.

---

## Schritt 1: Anmeldung (Authentication) aktivieren

1. Öffne die [Firebase Console](https://console.firebase.google.com/) → Projekt **planvision-todo**
2. Links im Menü: **Authentication** → **Jetzt starten**
3. Reiter **Sign-in method** → **E-Mail/Passwort** → aktivieren → Speichern
4. Reiter **Users** → **Nutzer hinzufügen** → deine E-Mail + ein Passwort eingeben
   (das ist dein Login für die App – lege hier auch Konten für Mitarbeiter an)

## Schritt 2: Firestore-Datenbank anlegen

1. Links im Menü: **Firestore Database** → **Datenbank erstellen**
2. Standort: **europe-west3 (Frankfurt)** empfohlen
3. **Produktionsmodus** wählen (die Sicherheitsregeln werden gleich automatisch mit deployt)

## Schritt 3: Storage aktivieren (für Datei-Anhänge)

1. Links im Menü: **Storage** → **Jetzt starten**
2. Hinweis: Für Storage verlangt Firebase bei neuen Projekten den **Blaze-Tarif** (Pay-as-you-go).
   Der enthält ein kostenloses Kontingent – bei eurer Nutzung fallen realistisch 0 € an,
   du musst nur eine Zahlungsmethode hinterlegen.
3. **Ohne Storage funktioniert die App trotzdem komplett** – nur Datei-Uploads in Aufgaben
   gehen dann nicht (nutze stattdessen Google-Drive-Links). Du kannst das jederzeit nachholen.

## Schritt 4: Deployen (auf deinem Computer)

Voraussetzung: [Node.js](https://nodejs.org) ist installiert.

```bash
# 1. Firebase CLI installieren (einmalig)
npm install -g firebase-tools

# 2. In den entpackten Projektordner wechseln
cd planvision-todo

# 3. Mit deinem Google-Konto anmelden
firebase login

# 4. Alles veröffentlichen (App + Sicherheitsregeln)
firebase deploy
```

Falls du **Storage noch nicht aktiviert** hast, nimm stattdessen:

```bash
firebase deploy --only hosting,firestore
```

Danach läuft die App unter: **https://planvision-todo.web.app** 🎉

`firebase init` brauchst du **nicht** – `firebase.json`, `.firebaserc` und alle Regeln liegen schon im Ordner.

## Schritt 5: Anmelden & loslegen

- Öffne https://planvision-todo.web.app und melde dich mit dem Konto aus Schritt 1 an
- Waren auf dem Gerät schon lokale Daten aus der bisherigen Version vorhanden,
  werden sie beim ersten Login **automatisch in die Cloud übertragen**
- Ab jetzt synchronisieren sich alle Geräte (Handy, Computer, Mitarbeiter) **live**

---

## Gut zu wissen

**Sicherheit:** Nur in Firebase angelegte Konten können Daten lesen/schreiben
(`firestore.rules` / `storage.rules`). Der API-Key in der App ist öffentlich und
unbedenklich – die Zugriffskontrolle passiert über die Regeln.

**Mitarbeiter:** Firebase-Konto unter Authentication → Users anlegen (fürs Einloggen)
und den Namen in der App unter Einstellungen → Mitarbeiter hinzufügen (für Zuweisung & Verlauf).

**Offline:** Die App hat einen Offline-Cache – ohne Internet kannst du weiterarbeiten,
synchronisiert wird automatisch, sobald wieder Verbindung besteht.

**Neue Version deployen:** Einfach die geänderten Dateien in den Ordner legen und
erneut `firebase deploy` ausführen.

**GitHub Pages parallel nutzen?** Möglich – dann in der Firebase Console unter
Authentication → Settings → **Authorized domains** deine `…github.io`-Domain hinzufügen.
