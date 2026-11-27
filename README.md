# ArtChor Langsdorf – Webseite

Schlichte, statische Webseite des ArtChor Langsdorf: **https://kuczera.github.io/artchor/**

## Anleitung: Termine und Plakat ändern

Für alles hier brauchst du nur einen Browser (oder die GitHub-App auf dem Handy)
und ein GitHub-Konto, das für dieses Repo freigeschaltet ist.
Kaputt machen kannst du nichts – jede Änderung lässt sich wieder rückgängig machen.

Nach jeder Änderung dauert es **etwa 2 Minuten**, bis sie auf der Webseite zu sehen ist.

---

### 1. Termine ändern

1. Öffne **https://github.com/kuczera/artchor/blob/main/termine.txt**
2. Klicke rechts oben auf den **Stift** ✏️ („Edit this file“).
3. Ändere, lösche oder ergänze Zeilen. Jede Zeile ist ein Termin:

   ```
   29.11.2026 | 17:00 | Adventskonzert, ev. Kirche Langsdorf | Konzert
   24.12.2026 | 23:00 | Christmette, ev. Kirche Langsdorf
   ```

   - zuerst das **Datum**, dann die **Uhrzeit**, dann **was und wo** – getrennt durch einen senkrechten Strich `|`
     (auf der Tastatur: Mac `Alt` + `7`, Windows `AltGr` + `<`)
   - **`| Konzert`** am Ende nur bei Konzerten – das nächste Konzert erscheint oben neben dem Plakat
   - Die Reihenfolge ist egal, der Wochentag kommt automatisch dazu.
   - Alte Termine musst du nicht löschen: Sie werden grau und verschwinden im neuen Jahr von selbst.

4. Klicke oben rechts auf den grünen Knopf **„Commit changes…“** und im Fenster noch einmal auf **„Commit changes“**.

---

### 2. Neues Plakat hochladen

1. Öffne **https://github.com/kuczera/artchor/tree/main/plakat-hochladen**
2. Klicke rechts oben auf **„Add file“** → **„Upload files“**.
3. Ziehe das Plakat in das Fenster (oder „choose your files“).
   **Der Dateiname ist egal.** Erlaubt sind JPG, PNG, HEIC (iPhone-Foto) und PDF.
4. Klicke unten auf den grünen Knopf **„Commit changes“**.

Das Plakat wird automatisch verkleinert und ersetzt das alte.
Es erscheint neben dem **nächsten Konzert** aus der Terminliste – denk also daran,
das Konzert in `termine.txt` mit `| Konzert` einzutragen.

---

### Typische Abläufe

**Neues Konzert ankündigen:** Termin mit `| Konzert` in `termine.txt` eintragen, dann das Plakat hochladen.

**Termin fällt aus:** Zeile in `termine.txt` löschen oder z. B. „– entfällt –“ dazuschreiben.

---

### Hat es geklappt?

- Webseite nach 2 Minuten neu laden: **https://kuczera.github.io/artchor/**
  (Am Handy evtl. kurz warten – das Plakat kann bis zu einer Stunde im Zwischenspeicher hängen.)
- Im Repo unter dem Reiter **„Actions“**: grüner Haken = veröffentlicht, gelber Punkt = läuft noch,
  rotes X = Problem → bitte beim Webadmin melden.
- Ein Termin fehlt? Meist fehlt ein `|` oder das Datum ist nicht im Format `TT.MM.JJJJ`.

### Etwas rückgängig machen

Datei öffnen → **„History“** (Uhr-Symbol) → die alte Version ansehen und den Inhalt wieder hineinkopieren.
Oder einfach melden – wir bekommen das zurück.

---

## Technisches (für den Webadmin)

### Dateien

| Datei | Inhalt |
|---|---|
| `termine.txt` | Alle Termine – hier werden sie gepflegt |
| `plakat-hochladen/` | Hier neue Plakate hochladen (beliebiger Dateiname, JPG/PNG/HEIC/PDF) |
| `plakat.jpg` | Aktuelles Plakat (wird automatisch erzeugt) |
| `index.html` | Die Seite: Willkommen, Termine, Über uns, Mitsingen, Kontakt |
| `impressum.html` | Impressum & Datenschutz |
| `termine.js` | Liest `termine.txt` ein (muss normalerweise nicht geändert werden) |
| `style.css`, `img/` | Gestaltung und Bilder |
| `.github/` | Automatik: Plakat aufbereiten und Seite veröffentlichen |

### Wie es funktioniert

Bei jeder Änderung auf `main` läuft die Action **„Webseite veröffentlichen“**:

1. Liegt eine Datei in `plakat-hochladen/`, wird daraus `plakat.jpg` (max. 1000 px breit, JPEG) und der Ordner wieder geleert. Eine direkt ersetzte, zu große `plakat.jpg` wird ebenfalls verkleinert. Das Ergebnis wird vom Bot zurück ins Repo committet.
2. Die Seite wird auf GitHub Pages veröffentlicht.

`termine.js` lädt `termine.txt`, sortiert die Termine, graut vergangene aus, blendet Termine aus Vorjahren aus und zeigt das nächste Konzert (Zeile mit `| Konzert`) zusammen mit `plakat.jpg` oben an.

### Einrichtung (einmalig)

- **Settings → Pages → Build and deployment → Source: „GitHub Actions“**
- Helfer hinzufügen: **Settings → Collaborators → Add people** (GitHub-Konto nötig)
- Eigene Domain (z. B. `www.artchor.de`): unter Settings → Pages → Custom domain eintragen und beim Domain-Anbieter einen CNAME-Eintrag `www` → `kuczera.github.io` anlegen.

### Hinweis für lokale Arbeit

Weil die Automatik selbst Commits macht (Plakat) und Helfer im Browser ändern, vor dem Arbeiten immer zuerst `git pull`.
Zum lokalen Ansehen einen kleinen Server starten (wegen `termine.txt` reicht Doppelklick auf `index.html` nicht):

```bash
python3 -m http.server   # dann http://localhost:8000 öffnen
```
