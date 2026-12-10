# Modulbeschreibung - Planning

## Modul

```text
planning
```

---

# Dateiübersicht

```text
planning.html
assets/js/planning.js
data/planning/planning.json
```

---

# Zweck

Das Planning-Modul ist die zentrale Projektsteuerung der Plattform.

Es dient zur Verwaltung von:

- Roadmap
- Meilensteinen
- Sprints
- Architekturentscheidungen (ADR)
- Projektregeln
- Ideen
- Wünschen
- Offenen Fragen
- Projektnotizen

---

# Zielgruppe

## Primär

- Jürgen Schneidmann

---

## Sekundär

- Projektbeteiligte
- zukünftige Mitentwickler

---

# Datenquelle

```text
data/planning/planning.json
```

---

# Abhängigkeiten

## Pflicht

```text
assets/js/datastore.js
```

---

# Verantwortlichkeiten

## Anzeigen

- Projektstatus
- Projektinformationen
- Roadmap
- Meilensteine
- Sprints
- ADRs
- Regeln

---

## Bearbeiten

- Ideen
- Wünsche
- Fragen
- Notizen

---

## Export

JSON Export

---

## Import

JSON Import

---

# Nicht-Verantwortlichkeiten

Dieses Modul verwaltet nicht:

- Artikel
- Kategorien
- Veranstaltungen
- FAQ
- Downloads

---

# Seitenaufbau

## Bereich 1

Projektkopf

### Anzeigen

```text
Projektname
Version
Schema-Version
Projektstatus
```

---

## Bereich 2

Kennzahlen

### Anzeigen

```text
Artikel
Kategorien
Veranstaltungen
FAQ
Downloads
```

Quelle:

```text
metrics
```

---

## Bereich 3

Roadmap

### Anzeigen

```text
Phase
Status
Ziel
Erfolgskriterien
```

Quelle:

```text
roadmap[]
```

---

## Bereich 4

Meilensteine

### Anzeigen

```text
Titel
Status
```

Quelle:

```text
milestones[]
```

---

## Bereich 5

Sprintplanung

### Anzeigen

```text
Sprint
Status
Priorität
Aufgaben
Fortschritt
```

Quelle:

```text
sprints[]
```

---

## Bereich 6

Architekturentscheidungen

### Anzeigen

```text
ADR Nummer
Titel
Status
Beschreibung
```

Quelle:

```text
decisions[]
```

---

## Bereich 7

Projektregeln

### Anzeigen

```text
Regelnummer
Titel
Verpflichtend
```

Quelle:

```text
rules[]
```

---

## Bereich 8

Ideen

### Funktionen

```text
Anlegen
Bearbeiten
Löschen
```

Quelle:

```text
ideas[]
```

---

## Bereich 9

Wünsche

### Funktionen

```text
Anlegen
Bearbeiten
Löschen
```

Quelle:

```text
wishes[]
```

---

## Bereich 10

Offene Fragen

### Funktionen

```text
Anlegen
Bearbeiten
Status ändern
```

Quelle:

```text
questions[]
```

---

## Bereich 11

Projektjournal

### Funktionen

```text
Notizen anlegen
Notizen anzeigen
```

Quelle:

```text
notes[]
```

---

## Bereich 12

Import / Export

### Funktionen

```text
JSON exportieren
JSON importieren
Backup erzeugen
```

---

# Öffentliche Methoden

## Initialisierung

```javascript
Planning.init()
```

---

## Laden

```javascript
Planning.loadProject()
```

---

## Darstellung

```javascript
Planning.renderHeader()
Planning.renderMetrics()
Planning.renderRoadmap()
Planning.renderMilestones()
Planning.renderSprints()
Planning.renderDecisions()
Planning.renderRules()
Planning.renderIdeas()
Planning.renderWishes()
Planning.renderQuestions()
Planning.renderNotes()
```

---

## Export

```javascript
Planning.exportData()
```

---

## Import

```javascript
Planning.importData()
```

---

# Fehlerbehandlung

Alle Datenzugriffe erfolgen ausschließlich über:

```javascript
DataStore
```

---

# Berechnungen

## Sprint-Fortschritt

Formel:

```text
Erledigte Aufgaben
------------------
Gesamtaufgaben
```

---

## Projektfortschritt

Formel:

```text
Abgeschlossene Phasen
---------------------
Gesamtphasen
```

---

# Statuswerte

## Allgemein

```text
planned
in-progress
completed
on-hold
cancelled
```

---

# Zukunftsausbau

## Version 2.x

Geplant:

```text
Bearbeitung von ADRs

Bearbeitung von Regeln

Historisierung

Versionsvergleich

Automatische Fortschrittsberechnung
```

---

# Architekturregeln

## AR-001

Keine direkten Dateizugriffe.

---

## AR-002

Alle Datenzugriffe über DataStore.

---

## AR-003

Keine Hardcodierung von Projektdaten.

---

## AR-004

Darstellung und Datenhaltung strikt trennen.

---

# Erfolgskriterien

Das Modul gilt als fertig wenn:

- planning.json vollständig geladen wird
- alle Bereiche dargestellt werden
- Import funktioniert
- Export funktioniert
- keine Hardcodierungen vorhanden sind
- ausschließlich DataStore verwendet wird

---

# Änderungsverlauf

## Version 1.0

Erstfassung des Planning-Moduls.
