# Organizer – Projektstand

Persönlicher Planer als installierbare Web-App (PWA) für ein Android-Handy (Pixel).
Aufgaben und Ideen schnell erfassen und priorisieren, wiederkehrende Erinnerungen, Geburtstage.
Daten liegen nur lokal auf dem Handy; Sicherung per Button.

- **Live:** https://phrck2-cmd.github.io/organizer/ (GitHub Pages, Branch `main`, Ordner `/`)
- **Repo:** phrck2-cmd/organizer

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Komplette App (HTML, CSS, JS in einer Datei, kein Framework) |
| `sw.js` | Service Worker: Offline-Cache, Stale-while-revalidate, nur gleiche Origin. Bei Änderungen `CACHE`-Version erhöhen |
| `manifest.json` | PWA-Manifest (Name, Farben, Icons) |
| `icon-192.png`, `icon-512.png` | App-Icons |

## Funktionen

- Schnelleingabe mit Typ (Aufgabe / Idee / Geburtstag) und Priorität (Hoch/Mittel/Niedrig)
  - `!` am Ende = hohe Priorität, `heute` / `morgen` / `übermorgen` am Ende = Datum
- Ansichten: Heute (Überfällig, Heute, Geburtstage 14 Tage, nächste 7 Tage, Wichtig ohne Datum), Aufgaben, Ideen, Termine (nach Monat), Mehr
- Wiederholung täglich/wöchentlich/monatlich/jährlich; Abhaken springt zum nächsten Termin (Berechnung ab `anchor`, kein Monatsende-Drift)
- Geburtstage mit Alter, Geburtsjahr optional (dann intern Jahr 2000)
- Rückgängig bei Abhaken/Löschen
- Backup als JSON über Teilen-Menü (Fallback Download), Import führt nach ID zusammen; Erinnerung nach 30 Tagen ohne Backup
- Kalenderdatei (.ics) zum einmaligen Import, mit Erinnerungen
- Hinweis-Benachrichtigung beim ersten Öffnen am Tag (keine echten Push-Erinnerungen bei geschlossener App)
- **Google-Kalender-Abgleich** (Button unter „Mehr“):
  - Google Identity Services Token-Client, Scope `calendar.app.created` → Zugriff nur auf den selbst angelegten Kalender „Organizer“
  - Client-ID wird in der App eingegeben und lokal gespeichert (auch im Backup)
  - Einweg App → Google; Termin-ID = `org` + Hex der Eintrags-ID; PUT, bei 404 POST; Termine ohne Gegenstück werden gelöscht
  - Geburtstage ganztägig, jährlich, Erinnerung Vortag 9:00; Aufgaben 9:00–9:15 mit Erinnerung 9:00
  - Token läuft nach ca. 1 h ab → erneute Anmeldung beim Abgleich

## Datenmodell (localStorage `organizer.v1`)

```js
{ version:1, items:[...], lastBackup, lastNotified, gClientId, gCalendarId, gLastSync }
// item:
{ id, type:"task"|"idea"|"birthday", title, note, prio:1|2|3,
  due:"YYYY-MM-DD"|null, anchor, repeat:"none"|"daily"|"weekly"|"monthly"|"yearly",
  done, doneAt, noYear, created }
```

## Offene Punkte

- [ ] Google Cloud einrichten: Projekt „Organizer“, Calendar API aktivieren, Google Auth Platform (Extern, eigener Testnutzer), OAuth-Client „Webanwendung“ mit JS-Quelle `https://phrck2-cmd.github.io` → Client-ID in der App eintragen, ersten Abgleich testen
- [ ] Teilen-Menü beim Backup auf dem echten Handy prüfen
- [ ] Optional: Einstellung für Schriftgröße (normal / groß / sehr groß)
- Bekannt: Ist in Chrome „Desktopversion“ aktiv, wird die App winzig dargestellt → ausschalten

## Später: Verbindung zum Familienplaner

- Familienplaner = PWA + Flask-Backend für mehrere Handys (Kalender, Geburtstage, Kita-Schließtage, Vorsorge, Essensplan)
- Plan: Organizer bleibt offline-first; Einträge bekommen Schalter „privat“ / „Familie“, nur Familie wird mit dem Server abgeglichen
- Server liefert zusätzlich ein Kalender-Abo (.ics-URL mit geheimem Token) für Google Kalender → automatische Aktualisierung
- Server zu Hause: Raspberry Pi 5 oder gebrauchter Mini-PC mit SSD; Zugriff über Tailscale (keine offenen Ports, HTTPS über Tailscale), Kalender-Abo öffentlich nur per Tailscale Funnel; SSH nur mit Schlüssel, automatische Updates, nächtliches Datenbank-Backup
- Entscheidung Hardware noch offen
