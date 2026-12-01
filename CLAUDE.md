# CLAUDE.md – vietnam-countdown

Kontext für Claude Code. Antworte auf Deutsch (Schweizer Schreibweise, «ss» statt «ß»).

## Worum es geht

Eine Countdown-Website als Adventskalender-Geschenk von Alejandro für seine Freundin **Taty** (Tatyana). Sie zählt bis zu ihrer gemeinsamen Vietnamreise runter, der ersten Asienreise für beide. Türchen 1 war am 1. Dezember 2026 eine Karte mit QR-Code auf diese Seite plus ein kleiner Snack.

- Live: https://gober-x64.github.io/vietnam-countdown/
- Repo: github.com/gober-x64/vietnam-countdown (öffentlich)
- Hosting: GitHub Pages, „Deploy from a branch“, `main` / `(root)`. Jeder Push auf `main` geht live, es gibt keinen Build-Schritt.
- Ursprünglich als Claude-Artifact gebaut: https://claude.ai/artifact/HxpeJeXiSVPLFjaaLQseVh (nicht mehr die Hauptversion)

## Reisedaten (verbindlich für die Seite)

- Abflug: **Sa, 30.01.2027, 21:40 ab Zürich** (Etihad). Im Code `DEP = Date.UTC(2027,0,29,20,40)`, weil Zürich im Winter UTC+1 ist.
- Countdown-Start bzw. Fortschrittsbalken ab: 01.12.2026 00:00 Zürich → `START = Date.UTC(2026,10,30,23,0)`
- Tết (vietnamesisches Neujahr, Jahr der Ziege): 06.02.2027 → `TET = Date.UTC(2027,1,5,17,0)` (Mitternacht Vietnam, UTC+7)
- Rückflug: Thai Airways ab Saigon am 20.02.2027, Ankunft Zürich ca. 21.02.
- Route (Daten ungefähr, auf der Seite mit „ca.“ markiert):
  1. Hà Nội, ca. 31. Jan – 5. Feb (Altstadt, Phở, Eierkaffee)
  2. Ninh Bình als Tagesausflug ab Hanoi (Bootsfahrt Tràng An); ein zweiter Tagesausflug ab Hanoi ist noch offen
  3. Sài Gòn, ca. 5. – 12. Feb (Tết, Geschichte, Củ-Chi-Tunnel)
  4. Phú Quốc, ca. 12. – 20. Feb (ruhige Strände, kleines Airbnb, entspannen)
  5. danach zurück nach Saigon und Heimflug

## Aufbau

```
index.html           Die ganze Seite: HTML, CSS und JS inline, eine Datei
README.md            Repo-Beschreibung
QR_Karte_Taty.png    Druckvorlage für Türchen 1 (2000×2600), QR-Code auf die Live-URL
```

### index.html

- **Hero:** SVG-Szene mit Karstbergen (Ninh Bình), Wasser, Sampan-Boot, schwingenden Tết-Laternen (`<g id="lan">` in `<defs>`, wird mit `<use>` wiederverwendet). Darüber Countdown (Tage/Std/Min/Sek), Abflugzeile und Fortschrittsbalken.
- **Brief:** Postkarte in Schweizerdeutsch mit Briefmarke „VIỆT NAM 2027“, Schrift Caveat. Den Text hat Alejandro selbst geschrieben, also nicht ohne Rückfrage umformulieren. **Der Brief ist verschlüsselt** (Konstante `LETTER` im Script: PBKDF2-SHA256 mit 600000 Runden, AES-GCM-256, Base64 aus Salt 16 + IV 12 + Ciphertext). Der Klartext steht bewusst nirgends im Repo und das Passwort auch nicht. Für Änderungen am Brief Alejandro nach dem Passwort fragen, entschlüsseln, ändern und neu verschlüsseln. Die Seite zeigt bis zur Eingabe eine Karte mit Passwortfeld (nur Ziffern zählen, also `TT.MM.JJJJ`).
- **Route:** Array `stops` im Script, als Ticket-Leiste gerendert (4 Spalten → 2 → 1).
- **Tết-Karte:** rote Karte mit Tagen bis Tết.
- **Vietnamesisch für heute:** Array `P` mit `[vietnamesisch, Aussprache auf Deutsch, Bedeutung]`. Der Index ergibt sich aus der Anzahl Tage seit START modulo der Länge, dazu kommen Vor/Zurück-Buttons.
- Nach dem Abflug wechselt der Titel zu „Wir sind unterwegs nach Vietnam! ✈“ und der Countdown bleibt auf 0.

### Design-System

- Schriften: **Be Vietnam Pro** (400/600/800) und **Caveat** (Brief), beide von Google Fonts
- Farben (CSS-Variablen, mit `light-dark()` für den Dunkelmodus):
  - `--red #d1342a` (Laternen-Rot, Akzent)
  - `--gold #f2b632`
  - `--jade` (Bergfarbe, Überschriften der Stopps)
  - Himmel `--s1/--s2` Korall bis Pfirsich, Berge `--m1..m3`
- Hell/Dunkel: respektiert `prefers-color-scheme` sowie `data-theme="light|dark"` auf `<html>`
- Mobile first: Umbrüche bei 820px und 600px, Buttons mindestens 44px hoch, Animationen aus bei `prefers-reduced-motion`
- Keine externen JS-Libraries, kein Build, kein localStorage nötig

## Konventionen

- Alles bleibt in **einer** `index.html` (CSS und JS inline), solange es keinen guten Grund für mehr gibt.
- Text auf der Seite: Hochdeutsch, nur der Brief ist Schweizerdeutsch. Vietnamesisch immer mit korrekten Diakritika (Hà Nội, Phở, Tết, Phú Quốc).
- Zeiten immer als `Date.UTC(...)` mit Kommentar zur Lokalzeit.
- Vor dem Push lokal prüfen, also `index.html` im Browser öffnen oder einen Playwright-Screenshot bei 390px und 1280px machen. Achte auf Überlappungen und horizontales Scrollen.
- Autor der Commits ist Alejandro (`The Real Gober <118486792+Gober-x64@users.noreply.github.com>`, lokal per `git config user.name/user.email` setzen). Claude steht als `Co-Authored-By` im Trailer.
- **Nie direkt auf `main` mergen oder pushen.** Änderungen auf dem Feature-Branch committen und pushen, Screenshots (390px und 1280px) zeigen und erst nach ausdrücklicher Bestätigung von Alejandro nach `main` mergen und pushen.
- Commits klein und mit deutscher Nachricht. Nach dem Push 1–2 Minuten warten und dann die Live-URL prüfen.

## QR-Karte

`QR_Karte_Taty.png` wurde einmalig ausserhalb des Repos erzeugt (Python `qrcode` mit Fehlerkorrektur H, damit das Herz in der Mitte nicht stört, danach als HTML-Karte gerendert). Die Karte ist schon gedruckt und verschenkt. Die Live-URL darf sich deshalb **nicht ändern**: Repo nicht umbenennen und Pages nicht abschalten.

## Ideen zum Erweitern (noch nicht umgesetzt)

- **24 Türchen:** ein Raster auf der Seite, jedes Türchen erst am jeweiligen Dezembertag öffenbar (Datum clientseitig prüfen), mit kleinen Überraschungen (Foto, Gutschein, Vietnam-Fakt, Rezept).
- Mehr Vietnamesisch-Sätze, damit sich die Liste bis zum Abflug nicht wiederholt (aktuell 24, bis Abflug sind es 61 Tage), eventuell mit Audio.
- Packliste oder „Was wir unbedingt essen wollen“ als Checkliste
- Fotos von euch beiden (als Dateien z. B. in `assets/`, mit relativem Pfad einbinden)
- Wetter-Vorschau für Hanoi, Saigon und Phú Quốc
- Spezielle Ansicht am Abflugtag und während der Reise (Tag X von 22)
