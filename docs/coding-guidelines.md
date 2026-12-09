# Coding Guidelines

## Projekt

Digitalbotschafter Pirmasenser Land 2.0

Version: 1.0

Status: Verbindlich

---

# Zweck

Dieses Dokument definiert die verbindlichen Entwicklungsstandards für das Projekt.

Ziele:

- Einheitlicher Quellcode
- Hohe Wartbarkeit
- Klare Lesbarkeit
- Wiederverwendbare Komponenten
- Langfristige Erweiterbarkeit

---

# Grundprinzipien

## CG-001 Documentation First

Vor der Entwicklung werden dokumentiert:

- Zweck
- Anforderungen
- Datenmodell
- Schnittstellen

---

## CG-002 Data First

Zuerst:

- JSON-Struktur
- Datenmodell
- Dokumentation

Danach:

- HTML
- CSS
- JavaScript

---

## CG-003 Reuse First

Vor jeder neuen Funktion prüfen:

"Existiert bereits eine ähnliche Lösung?"

Wenn ja:

"Erweitern statt neu entwickeln"

---

# Ordnerstandards

## HTML

- /
- admin/
- pages/

## CSS

- assets/css/

## JavaScript

- assets/js/

## Daten

- data/

## Dokumentation

- docs/

---

# Namenskonventionen

## Dateien

Verwendung:

kebab-case

Beispiele:

- project-charter.md
- project-structure.md
- coding-guidelines.md

---

## JavaScript-Dateien

Beispiele:

- datastore.js
- planning.js
- dashboard.js
- categories.js

---

## Funktionen

Verwendung:

camelCase

Beispiele:

- loadPlanningData()
- saveArticle()
- renderDashboard()
- createNavigation()

---

## Klassen

Verwendung:

PascalCase

Beispiele:

- DataStore
- ArticleManager
- PlanningRepository

---

## Konstanten

Verwendung:

UPPER_CASE

Beispiele:

- APP_VERSION
- MAX_RECENT_ARTICLES
- PROJECT_NAME

---

# Kommentare

## Pflicht

- Alle öffentlichen Funktionen
- Alle Klassen
- Alle Module

---

# Dateikopf JavaScript

```javascript
/******************************************************************************
 * Typ    : Modul
 * Name   : datastore.js
 * Zweck  : Zentraler Datenzugriff für JSON-Dateien
 * Autor  : Jürgen Schneidmann
 * Datum  : TT.MM.JJJJ
 *****************************************************************************/
```

---

# Klassenkopf

```javascript
/******************************************************************************
 * Typ    : Klasse
 * Name   : DataStore
 * Zweck  : Verwaltung aller Datenzugriffe
 * Autor  : Jürgen Schneidmann
 * Datum  : TT.MM.JJJJ
 *****************************************************************************/
```

---

# Funktionskopf

```javascript
/******************************************************************************
 * Typ    : Funktion
 * Name   : loadPlanningData
 * Zweck  : Lädt die Projektplanung
 * Autor  : Jürgen Schneidmann
 * Datum  : TT.MM.JJJJ
 *****************************************************************************/
```

---

# HTML-Standards

## Struktur

Reihenfolge:

```html
<header>
<nav>
<main>
<section>
<footer>
```

---

## IDs

Verwendung:

camelCase

Beispiele:

```text
roadmapContainer
projectStatus
activeSprint
```

---

## CSS-Klassen

Verwendung:

kebab-case

Beispiele:

```text
project-card
status-badge
sprint-container
```

---

# CSS-Standards

## Variablen

Farben niemals direkt verwenden.

Immer:

```css
:root {
  --color-primary: #1f5f9f;
  --color-accent: #e4b321;
  --color-background: #f4f4f4;
  --color-card: #ffffff;
}
```

---

## Abstände

Einheitliches System:

```text
--spacing-xs
--spacing-sm
--spacing-md
--spacing-lg
--spacing-xl
```

---

## Schriften

- Zentrale Definition
- Keine direkten Angaben in Komponenten

---

# JavaScript-Standards

## Strikte Gleichheit

Immer:

```javascript
===
```

Nie:

```javascript
==
```

---

## Konstanten bevorzugen

Immer:

```javascript
const
```

wenn möglich.

---

## Keine Magic Numbers

Nicht:

```javascript
if (count > 5)
```

Sondern:

```javascript
const MAX_VISIBLE_ITEMS = 5;

if (count > MAX_VISIBLE_ITEMS)
```

---

## Fehlerbehandlung

Pflicht bei kritischen Funktionen.

```javascript
try {
  // Verarbeitung
}
catch (error) {
  console.error(error);
}
```

---

# Datenstandards

## Primäre Datenquelle

JSON-Dateien.

---

## Verboten

Dauerhafte Datenhaltung ausschließlich in:

- LocalStorage
- SessionStorage
- Cookies

---

## Erlaubt

Temporäre Zwischenspeicherung über LocalStorage, wenn die Originaldaten weiterhin als Datei existieren.

---

# Dokumentationspflicht

## Neue Datei

Bei jeder neuen Datei:

1. Datei erstellen
2. Dokumentation ergänzen

---

## Neue JSON-Datei

Zusätzlich Dokumentation unter:

```text
docs/data/
```

aktualisieren.

---

# Architekturregeln

## Modultrennung

Jede Datei besitzt genau eine Hauptverantwortung.

---

## Gemeinsame Funktionen

Werden in:

```text
common.js
```

abgelegt.

---

## Datenzugriffe

Werden ausschließlich über:

```text
datastore.js
```

durchgeführt.

Direkte Dateizugriffe in anderen Modulen sind nicht erlaubt.

---

# Qualitätscheck vor Freigabe

Vor Commit nach GitHub prüfen:

- Funktioniert lokal?
- Dokumentation aktualisiert?
- JSON validiert?
- Kommentare vorhanden?
- Keine Magic Numbers?
- Saubere Namensgebung?
- Console-Fehler beseitigt?

---

# Änderungsverlauf

## Version 1.0

Erstfassung der Coding Guidelines.
