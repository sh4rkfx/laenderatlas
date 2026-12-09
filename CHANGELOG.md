# Changelog

Alle Änderungen an der App Länderatlas. Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionen nach [Semantic Versioning](https://semver.org/lang/de/). Gespeicherte Länder (`data/*.json`) sind Inhalte, keine neuen Versionen.

Neue Version: einen Abschnitt `## [x.y.z] – JJJJ-MM-TT` oben einfügen und die Versionsnummer an drei Stellen nachziehen: Überschrift im README, Kennzeichen in `index.html` (`<span class="tag">`), Kopfkommentar in `app.js`. Nach dem Merge auf `main` erzeugt `.github/workflows/release.yml` den Tag `vx.y.z` und ein GitHub-Release mit diesem Abschnitt.

## [0.2.0] – 2026-10-27

Erste Version in diesem Repository; Prototyp 0.1 lief außerhalb davon.

### Hinzugefügt
- Eigene Karte für Johannes und für Elisabeth, dazu eine Vergleichsansicht (`#johannes`, `#elisabeth`, `#vergleich`).
- Länder als bereist oder geplant markieren: über die Liste, die Suche (Name oder ISO-Code) oder einen Klick auf die Karte.
- Statistik nach UN-M49: 197 Länder, 5 Kontinente, 22 Regionen; 53 abhängige oder umstrittene Gebiete mit eigener Zählung.
- Speichern direkt aus der App als Commit in `data/<profil>.json`, mit einem Token pro Person; nicht gespeicherte Änderungen bleiben als Entwurf im Browser.
- Übernahme von Sicherungen aus Prototyp 0.1.
- Rein statisch auf GitHub Pages, mit `noindex`.
