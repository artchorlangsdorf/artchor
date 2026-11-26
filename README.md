# ArtChor Langsdorf – Webseite

Schlichte, statische Webseite des ArtChor Langsdorf. Reines HTML/CSS, kein Build-Schritt, keine externen Abhängigkeiten, keine Cookies.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Die komplette Seite: Willkommen, Termine, Über uns, Mitsingen, Kontakt |
| `impressum.html` | Impressum & Datenschutz |
| `style.css` | Gestaltung |
| `img/` | Bilder (Logo, Chorfoto, Chorleiter, aktuelles Plakat) |

## Pflege

**Termine** – in `index.html` die Liste `<ul class="dates">` bearbeiten. Jede Zeile hat ein `data-date="JJJJ-MM-TT"`; vergangene Termine werden automatisch ausgegraut.

```html
<li data-date="2027-05-29"><time>Sa. 29.05.</time><span class="t">19:00</span><span>Frühjahrskonzert, ev. Kirche Langsdorf</span></li>
```

**Nächstes Konzert / Plakat** – neues Plakat als `img/plakat.jpg` hochladen (am besten ca. 900 px breit) und im Block `<div class="next">` Titel, Datum und Text anpassen.

Kleine Änderungen lassen sich direkt auf github.com erledigen: Datei öffnen → Stift-Symbol → bearbeiten → „Commit changes“. Die Seite ist nach ca. 1 Minute aktualisiert.

## Veröffentlichung (GitHub Pages)

Settings → Pages → Source: „Deploy from a branch“, Branch `main`, Ordner `/ (root)`.

Eigene Domain (z. B. `www.artchor.de`): unter Settings → Pages → Custom domain eintragen und beim Domain-Anbieter einen CNAME-Eintrag `www` → `kuczera.github.io` anlegen.
