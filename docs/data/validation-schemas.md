# Validation Schemas

## Projekt

Digitalbotschafter Pirmasenser Land 2.0

Version: 1.0

Status: Verbindlich

---

# Zweck

Dieses Dokument definiert die Validierungsregeln für sämtliche JSON-Dateien des Projekts.

Ziele:

- Einheitliche Datenstrukturen
- Früherkennung von Fehlern
- Saubere Datenhaltung
- Unterstützung des DataStore
- Vorbereitung späterer Datenmigrationen

---

# Allgemeine Regeln

## VS-001 Pflichtfelder

Alle als Pflichtfeld definierten Eigenschaften müssen vorhanden sein.

---

## VS-002 Datentypen

Der Datentyp muss dem Schema entsprechen.

Beispiel:

```json
{
  "title": "Artikel"
}
```

Gültig:

```text
title = String
```

Ungültig:

```text
title = Number
```

---

## VS-003 IDs

Alle IDs müssen eindeutig sein.

---

## VS-004 Statuswerte

Statuswerte dürfen ausschließlich definierte Werte enthalten.

---

## VS-005 SchemaVersion

Jede Hauptdatei besitzt:

```json
{
  "schemaVersion": "1.0"
}
```

---

# planning.json

## project

### Schema

```json
{
  "name": "string",
  "version": "string",
  "schemaVersion": "string",
  "status": "string"
}
```

### Pflichtfelder

- name
- version
- schemaVersion
- status

---

## roadmap

### Schema

```json
{
  "id": "string",
  "title": "string",
  "status": "string",
  "goal": "string",
  "successCriteria": []
}
```

### Statuswerte

```text
planned
in-progress
completed
on-hold
cancelled
```

---

## milestones

### Schema

```json
{
  "id": "string",
  "title": "string",
  "status": "string"
}
```

### Statuswerte

```text
planned
in-progress
completed
on-hold
cancelled
```

---

## sprints

### Schema

```json
{
  "id": "string",
  "title": "string",
  "status": "string",
  "priority": "string",
  "goal": "string",
  "tasks": []
}
```

### Statuswerte

```text
planned
in-progress
completed
on-hold
cancelled
```

### Prioritäten

```text
low
medium
high
critical
```

---

## sprint task

### Schema

```json
{
  "id": "string",
  "title": "string",
  "completed": true
}
```

### Datentypen

```text
id -> String
title -> String
completed -> Boolean
```

---

## decisions

### Schema

```json
{
  "id": "string",
  "title": "string",
  "status": "string",
  "description": "string"
}
```

### Statuswerte

```text
proposed
accepted
deprecated
superseded
rejected
```

---

## rules

### Schema

```json
{
  "id": "string",
  "title": "string",
  "mandatory": true
}
```

### Datentypen

```text
mandatory -> Boolean
```

---

## ideas

### Schema

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "priority": "string",
  "status": "string"
}
```

### Prioritäten

```text
low
medium
high
critical
```

### Statuswerte

```text
open
planned
implemented
cancelled
```

---

## wishes

### Schema

```json
{
  "id": "string",
  "title": "string",
  "description": "string",
  "priority": "string"
}
```

---

## questions

### Schema

```json
{
  "id": "string",
  "question": "string",
  "status": "string"
}
```

### Statuswerte

```text
open
clarified
closed
```

---

## notes

### Schema

```json
{
  "date": "YYYY-MM-DD",
  "text": "string"
}
```

---

# articles.json

## article

### Schema

```json
{
  "id": "ART-001",
  "title": "string",
  "slug": "string",
  "categoryId": "CAT-001",
  "summary": "string",
  "content": "string",
  "author": "string",
  "createdAt": "YYYY-MM-DD",
  "updatedAt": "YYYY-MM-DD",
  "status": "draft",
  "featured": false,
  "tags": []
}
```

### Statuswerte

```text
draft
review
published
archived
```

---

# categories.json

## category

### Schema

```json
{
  "id": "CAT-001",
  "title": "string",
  "description": "string",
  "icon": "string",
  "active": true
}
```

---

# events.json

## event

### Schema

```json
{
  "id": "EVT-001",
  "title": "string",
  "description": "string",
  "location": "string",
  "date": "YYYY-MM-DD",
  "startTime": "HH:mm",
  "endTime": "HH:mm",
  "status": "planned"
}
```

### Statuswerte

```text
planned
active
completed
cancelled
```

---

# faq.json

## faq

### Schema

```json
{
  "id": "FAQ-001",
  "question": "string",
  "answer": "string",
  "categoryId": "CAT-001",
  "featured": false
}
```

---

# settings.json

## settings

### Schema

```json
{
  "projectName": "string",
  "version": "string",
  "schemaVersion": "string",
  "theme": "default",
  "maintenanceMode": false
}
```

---

# Validierungsergebnis

Der DataStore liefert ein einheitliches Ergebnisobjekt:

```javascript
{
  valid: true,
  message: "",
  location: ""
}
```

Im Fehlerfall:

```javascript
{
  valid: false,
  message: "Pflichtfeld fehlt",
  location: "roadmap[0].title"
}
```

---

# Architekturregel

Alle Validierungen erfolgen ausschließlich über:

```text
assets/js/datastore.js
```

Direkte Validierungslogik in:

- planning.js
- dashboard.js
- articles.js
- categories.js
- events.js
- faq.js

ist nicht zulässig.

---

# Änderungsverlauf

## Version 1.0

Erstfassung der Validierungsschemata.
