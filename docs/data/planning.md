# planning.json

## Datei

```text
data/planning/planning.json
```

## Zweck

Diese Datei ist die zentrale Datenquelle für die Projektplanung der Plattform
„Digitalbotschafter Pirmasenser Land 2.0“.

Sie enthält:

- Projektinformationen
- Roadmap
- Sprintplanung
- Architekturentscheidungen (ADR)
- Projektregeln
- Ideen
- Wünsche
- Offene Fragen
- Projektnotizen

Die Datei wird durch die `planning.html` verwaltet und ausgewertet.

---

# Verantwortlichkeit

Diese Datei dient als führende Quelle für die Projektsteuerung.

Änderungen an:

- Roadmap
- Sprints
- ADRs
- Projektregeln

werden ausschließlich hier gespeichert.

---

# JSON-Struktur

```json
{
  "project": {},
  "roadmap": [],
  "sprints": [],
  "decisions": [],
  "rules": [],
  "ideas": [],
  "wishes": [],
  "questions": [],
  "notes": []
}
```

---

# Bereich: project

## Beschreibung

Allgemeine Projektinformationen.

## Struktur

```json
{
  "name": "Digitalbotschafter Pirmasenser Land 2.0",
  "version": "0.1.0",
  "status": "Planung"
}
```

## Felder

| Feld | Typ | Beschreibung |
|--------|--------|--------|
| name | String | Projektname |
| version | String | Aktuelle Version |
| status | String | Projektstatus |

---

# Bereich: roadmap

## Beschreibung

Enthält die Projektphasen.

## Beispiel

```json
{
  "id": "PHASE-01",
  "title": "Projektplanung",
  "status": "in-progress",
  "description": "Grundlagen des Projekts definieren"
}
```

## Felder

| Feld | Typ | Beschreibung |
|--------|--------|--------|
| id | String | Eindeutige ID |
| title | String | Phasenname |
| status | String | Status |
| description | String | Beschreibung |

## Erlaubte Statuswerte

```text
planned
in-progress
completed
on-hold
cancelled
```

---

# Bereich: sprints

## Beschreibung

Verwaltet die Umsetzungsplanung.

## Beispiel

```json
{
  "id": "SPR-01",
  "title": "Projektgrundlage",
  "status": "in-progress",
  "tasks": []
}
```

## Felder

| Feld | Typ | Beschreibung |
|--------|--------|--------|
| id | String | Sprint-ID |
| title | String | Sprintname |
| status | String | Sprintstatus |
| tasks | Array | Aufgabenliste |

## Erlaubte Statuswerte

```text
planned
in-progress
completed
on-hold
cancelled
```

---

# Bereich: decisions

## Beschreibung

Enthält alle Architecture Decision Records (ADR).

## Beispiel

```json
{
  "id": "ADR-001",
  "title": "Lokale Entwicklung",
  "status": "accepted"
}
```

## Felder

| Feld | Typ | Beschreibung |
|--------|--------|--------|
| id | String | ADR-ID |
| title | String | Titel |
| status | String | Entscheidungsstatus |

## Erlaubte Statuswerte

```text
proposed
accepted
deprecated
superseded
rejected
```

---

# Bereich: rules

## Beschreibung

Projektregeln und Entwicklungsrichtlinien.

## Beispiel

```json
{
  "id": "PR-001",
  "title": "Entwicklung lokal",
  "mandatory": true
}
```

---

# Bereich: ideas

## Beschreibung

Sammlung neuer Ideen.

## Beispiel

```json
{
  "id": "IDEA-001",
  "title": "Newsletter",
  "priority": "medium"
}
```

## Prioritäten

```text
low
medium
high
critical
```

---

# Bereich: wishes

## Beschreibung

Wunschliste für zukünftige Erweiterungen.

## Beispiel

```json
{
  "id": "WISH-001",
  "title": "Community Forum",
  "priority": "low"
}
```

---

# Bereich: questions

## Beschreibung

Offene Fragen und Entscheidungen.

## Beispiel

```json
{
  "id": "Q-001",
  "question": "Eigene Domain verwenden?",
  "status": "open"
}
```

## Statuswerte

```text
open
clarified
closed
```

---

# Bereich: notes

## Beschreibung

Projektjournal und allgemeine Notizen.

## Beispiel

```json
{
  "date": "2026-12-09",
  "text": "Sprint 1 abgeschlossen."
}
```

---

# Benennungskonventionen

## IDs

Roadmap

```text
PHASE-001
```

Sprints

```text
SPR-001
```

Architecture Decisions

```text
ADR-001
```

Projektregeln

```text
PR-001
```

Ideen

```text
IDEA-001
```

Wünsche

```text
WISH-001
```

Fragen

```text
Q-001
```

---

# Architekturregel

Gemäß ADR-005:

> Keine relevanten Projektdaten werden ausschließlich im Browser gespeichert.

Die Datei `planning.json` ist die führende Datenquelle der Projektplanung.

---

# Zukünftige Erweiterungen

Geplant:

```text
roadmap.json
sprints.json
decisions.json
rules.json
notes.json
```

Diese können später aus der zentralen Datei ausgelagert werden, ohne die fachliche Struktur zu verändern.
