# Projektstruktur

## Projekt

Digitalbotschafter Pirmasenser Land 2.0

Version: 0.1.0

Status: Planung

---

# Zweck dieses Dokuments

Dieses Dokument beschreibt die vollständige Ordner- und Dateistruktur des Projekts.

Ziele:

- Einheitliche Projektorganisation
- Klare Verantwortlichkeiten
- Einfache Wartung
- Schnelle Einarbeitung
- Unterstützung der Dokumentationspflicht (ADR-006)

---

# Projektverzeichnis

```text
C:\Users\jschn\Documents\Schneidmann Jürgen\Projekte\DigiBo\Projekt 27
```

---

# Gesamtstruktur

```text
Projekt 27
│
├── planning.html
├── dashboard.html
├── index.html
│
├── admin
├── assets
├── data
├── docs
├── backups
├── export
└── GitHub
```

---

# Wurzelebene

## planning.html

### Zweck

Projektplanung und Projektsteuerung.

### Verantwortlichkeiten

- Roadmap
- Sprintplanung
- ADRs
- Projektregeln
- Ideen
- Wünsche
- Offene Fragen

### Datenquelle

```text
data/planning/planning.json
```

---

## dashboard.html

### Zweck

Verwaltungsstartseite.

### Verantwortlichkeiten

- Statusanzeigen
- Kennzahlen
- Schnellzugriffe
- Projektübersicht

### Datenquellen

```text
data/*
```

---

## index.html

### Zweck

Öffentliche Startseite der Plattform.

### Zielgruppe

- Besucher
- Bürger
- Community-Mitglieder

---

# admin

```text
admin/
```

### Zweck

Verwaltungsbereich der Plattform.

---

## Geplante Dateien

```text
admin/
│
├── articles.html
├── categories.html
├── events.html
├── faq.html
├── media.html
└── settings.html
```

---

## articles.html

Verwaltung von Fachbeiträgen.

---

## categories.html

Verwaltung der Wissensbereiche.

---

## events.html

Verwaltung von Veranstaltungen.

---

## faq.html

Verwaltung von Fragen und Antworten.

---

## media.html

Verwaltung von Medien und Downloads.

---

## settings.html

Projekteinstellungen.

---

# assets

```text
assets/
```

### Zweck

Gemeinsame technische Ressourcen.

---

## Struktur

```text
assets/
│
├── css
├── js
├── icons
└── images
```

---

# assets/css

### Enthält

```text
style.css
admin.css
planning.css
dashboard.css
```

---

# assets/js

### Enthält

```text
datastore.js
planning.js
dashboard.js
articles.js
categories.js
events.js
faq.js
common.js
```

---

## datastore.js

### Zweck

Zentrale Datenzugriffe.

### Verantwortlichkeiten

- Laden
- Speichern
- Export
- Import

---

## common.js

### Zweck

Gemeinsame Funktionen.

### Beispiele

```text
Dialoge
Helper
Formatierungen
Navigation
```

---

# assets/icons

### Zweck

Icons und SVG-Dateien.

---

# assets/images

### Zweck

Projektbilder und Grafiken.

---

# data

```text
data/
```

### Zweck

Zentrale Datenhaltung.

---

## Struktur

```text
data/
│
├── planning
├── articles
├── categories
├── events
├── faq
└── settings
```

---

# data/planning

```text
data/planning/
```

### Zweck

Projektplanung.

### Dateien

```text
planning.json
```

### Dokumentation

```text
docs/data/planning.md
```

---

# data/articles

### Zweck

Artikelverwaltung.

### Geplante Datei

```text
articles.json
```

---

# data/categories

### Zweck

Verwaltung der Wissensbereiche.

### Geplante Datei

```text
categories.json
```

---

# data/events

### Zweck

Veranstaltungen.

### Geplante Datei

```text
events.json
```

---

# data/faq

### Zweck

Fragen und Antworten.

### Geplante Datei

```text
faq.json
```

---

# data/settings

### Zweck

Plattformkonfiguration.

### Geplante Datei

```text
settings.json
```

---

# docs

```text
docs/
```

### Zweck

Projektdokumentation.

---

## Struktur

```text
docs/
│
├── project-charter.md
├── project-structure.md
├── coding-guidelines.md
│
├── adr
│
└── data
```

---

## project-charter.md

Zentrales Projektdokument.

Enthält:

- Vision
- Ziele
- Regeln
- Architekturprinzipien

---

## project-structure.md

Beschreibung der Projektstruktur.

---

## coding-guidelines.md

Programmierstandards.

---

# docs/adr

```text
docs/adr/
```

### Zweck

Ablage aller Architecture Decision Records.

---

## Beispiele

```text
ADR-001-entwicklungsmodell.md
ADR-002-design.md
ADR-003-plattformziel.md
ADR-004-projektablage.md
ADR-005-zielarchitektur.md
ADR-006-dokumentation.md
```

---

# docs/data

```text
docs/data/
```

### Zweck

Dokumentation aller JSON-Strukturen.

---

## Geplante Dateien

```text
planning.md
articles.md
categories.md
events.md
faq.md
settings.md
```

---

# backups

```text
backups/
```

### Zweck

Manuelle Projektsicherungen.

---

## Benennung

```text
backup-YYYY-MM-DD
```

Beispiel:

```text
backup-2026-12-09
```

---

# export

```text
export/
```

### Zweck

Exportierte Inhalte.

---

## Struktur

```text
export/
│
├── facebook
├── whatsapp
└── pdf
```

---

# GitHub

```text
GitHub/
```

### Zweck

Freigegebene Projektstände.

Nur getestete Versionen werden hier abgelegt.

---

# Architekturregeln

## AR-001

Keine Datei ohne Dokumentation.

---

## AR-002

Keine JSON-Datei ohne Schema-Dokumentation.

---

## AR-003

Keine produktiven Daten ausschließlich im Browser.

---

## AR-004

Entwicklung immer lokal.

---

## AR-005

GitHub erhält nur freigegebene Versionen.

---

# Änderungsverlauf

## Version 0.1.0

Erstfassung der Projektstruktur.
