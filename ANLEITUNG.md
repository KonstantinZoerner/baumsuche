# 🎄 Weihnachtsbaum-Suche – Einrichtung

## 0. Lokal ausprobieren (optional)
`index.html` per Doppelklick im Browser öffnen. Ohne Firebase läuft die Seite im
**Testmodus** (speichert nur auf diesem Gerät).

## 1. Firebase einrichten (~5 Min.)
1. https://console.firebase.google.com → **Projekt hinzufügen** → Name z. B. `baumsuche`
   (Google Analytics kann aus).
2. Links **Build → Realtime Database → Datenbank erstellen**
   → Standort **europe-west1 (Belgien)** → **Im gesperrten Modus starten**.
3. Tab **Regeln**: Inhalt von `database.rules.json` hineinkopieren → **Veröffentlichen**.
4. Zahnrad ⚙️ → **Projekteinstellungen** → unten **Web-App hinzufügen** (Symbol `</>`)
   → Name egal, Hosting **nicht** anhaken → **App registrieren**.
5. Es erscheint ein `firebaseConfig = { … }`-Block. Die Werte `apiKey`, `authDomain`,
   `databaseURL`, `projectId`, `appId` in `index.html` oben im Script eintragen.
   (Fehlt `databaseURL`, steht sie oben auf der Realtime-Database-Seite,
   z. B. `https://baumsuche-default-rtdb.europe-west1.firebasedatabase.app`.)

> Der apiKey ist kein Geheimnis – er darf öffentlich auf GitHub stehen.
> Geschützt wird die Datenbank durch die Regeln: Man kann nur die Bäume 1–100 an-/abhaken, sonst nichts.

## 2. GitHub Pages (~3 Min.)
1. Auf https://github.com ein neues **öffentliches** Repository anlegen, z. B. `baumsuche`.
2. **Add file → Upload files** → `index.html` hochladen → **Commit**.
3. **Settings → Pages** → Source: *Deploy from a branch*, Branch `main`, Ordner `/ (root)` → **Save**.
4. Nach ~1 Minute ist die Seite erreichbar unter
   `https://<dein-github-name>.github.io/baumsuche/`

## 3. Mit der Familie teilen
- Link in die Familiengruppe schicken oder als QR-Code ausdrucken.
- iPhone: Link in Safari öffnen → Teilen → **Zum Home-Bildschirm** → wirkt wie eine App.

## Nächstes Jahr neu starten
Firebase-Konsole → Realtime Database → Daten → beim Eintrag `trees` auf 🗑️ klicken.
