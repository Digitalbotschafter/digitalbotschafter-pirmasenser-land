# datastore.js

## Datei

```text
assets/js/datastore.js
```

---

# Zweck

DataStore ist die zentrale Datenzugriffsschicht der Plattform.

Alle Module greifen ausschließlich über den DataStore auf Daten zu.

Direkte Zugriffe auf JSON-Dateien außerhalb des DataStore sind nicht erlaubt.

---

# Architekturprinzip

Gemäß ADR-010:

> Alle Datenzugriffe werden zentralisiert.

Gemäß ADR-008:

> Datenmodell vor Oberfläche.

Gemäß Coding Guidelines:

> Direkte Dateizugriffe außerhalb des DataStore sind verboten.

---

# Verantwortlichkeiten

Der DataStore übernimmt:

- Laden von JSON-Dateien
- Validierung von Daten
- Import von Daten
- Export von Daten
- Backup-Erstellung
- Fehlerbehandlung

---

# Nicht-Verantwortlichkeiten

Der DataStore übernimmt nicht:

- HTML-Manipulation
- Benutzeroberflächen
- Navigation
- Dialoge
- Formulare

---

# Unterstützte Datenquellen

## Planung

```text
data/planning/planning.json
```

---

## Artikel

```text
data/articles/articles.json
```

---

## Kategorien

```text
data/categories/categories.json
```

---

## Veranstaltungen

```text
data/events/events.json
```

---

## FAQ

```text
data/faq/faq.json
```

---

## Einstellungen

```text
data/settings/settings.json
```

---

# Öffentliche API

## loadJson(path)

Lädt eine beliebige JSON-Datei.

### Parameter

| Name | Typ | Beschreibung |
|--------|--------|--------|
| path | String | Dateipfad |

### Rückgabe

```javascript
Object
```

---

## validateJson(data)

Prüft die Datenstruktur.

### Rückgabe

```javascript
Boolean
```

---

## exportJson(filename, data)

Exportiert Daten als JSON-Datei.

### Parameter

| Name | Typ |
|--------|--------|
| filename | String |
| data | Object |

---

## importJson(file)

Importiert eine JSON-Datei.

### Rückgabe

```javascript
Object
```

---

# Modulfunktionen

## Planung

```javascript
loadPlanning()
```

```javascript
savePlanning()
```

---

## Artikel

```javascript
loadArticles()
```

```javascript
saveArticles()
```

---

## Kategorien

```javascript
loadCategories()
```

```javascript
saveCategories()
```

---

## Veranstaltungen

```javascript
loadEvents()
```

```javascript
saveEvents()
```

---

## FAQ

```javascript
loadFaq()
```

```javascript
saveFaq()
```

---

## Einstellungen

```javascript
loadSettings()
```

```javascript
saveSettings()
```

---

# Datenpfade

```javascript
DataStore.PATHS
```

Struktur:

```javascript
{
    planning: "../data/planning/planning.json",

    articles: "../data/articles/articles.json",

    categories: "../data/categories/categories.json",

    events: "../data/events/events.json",

    faq: "../data/faq/faq.json",

    settings: "../data/settings/settings.json"
}
```

---

# Fehlerbehandlung

Jeder Datenzugriff erfolgt in einem:

```javascript
try
{
}
catch(error)
{
}
```

Block.

---

# Validierungsregeln

## JSON muss gültig sein

Prüfung:

```text
null
undefined
Syntaxfehler
```

---

## Pflichtstrukturen prüfen

Beispiel:

```json
project
roadmap
sprints
decisions
rules
```

für planning.json.

---

# Importstrategie

## Ablauf

```text
Datei auswählen

↓

Einlesen

↓

JSON validieren

↓

Objekt zurückgeben
```

---

# Exportstrategie

## Ablauf

```text
Datenobjekt

↓

JSON erzeugen

↓

Download starten

↓

Datei speichern
```

---

# Backup-Konzept

## Ziel

Schnelle Wiederherstellung von Projektdaten.

---

## Dateiname

```text
backup-YYYY-MM-DD-HHMMSS.json
```

Beispiel:

```text
backup-2026-12-09-174500.json
```

---

# Speicherung

Für Phase 1 gilt:

## Unterstützt

✅ JSON lesen

✅ JSON importieren

✅ JSON exportieren

✅ Backup erstellen

---

## Nicht unterstützt

❌ Direktes Überschreiben lokaler Dateien

❌ Direkte Dateiänderungen auf GitHub

❌ Datenbankzugriffe

---

# Zukunftsausbau

Geplante Erweiterungen:

## Phase 2

```text
Versionsverwaltung
Automatische Backups
```

---

## Phase 3

```text
GitHub Integration
```

---

## Phase 4

```text
Cloud-Datenspeicherung
```

---

# Architekturregel

Alle Module verwenden ausschließlich:

```javascript
DataStore
```

Direkte Zugriffe auf:

```text
data/*.json
```

sind außerhalb des Data*tore nicht zulässig.

---

# Abhän*igkeiten

Aktuell:

```text
Keine
*``

---

* Verwendet von

```text
planning.j*
dashboard.js
articles.js
categori*s.js
*vents.js
faq.js
settings.js
```

-*-

# Änder*ngsverlauf

## Version 1.0

Erstfa*sung des Data*tore-Konzepts.
