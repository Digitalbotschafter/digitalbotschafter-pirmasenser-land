# Projekt Charta

## Projekt

Digitalbotschafter Pirmasenser Land 2.0

Version: 0.1.0

Status: Planung

---

# Vision

Die Plattform wird die zentrale digitale Anlaufstelle für Bürgerinnen und Bürger im Pirmasenser Land.

Langfristig soll die Plattform:

- die bestehende Teams Community ablösen
- Fachwissen dauerhaft verfügbar machen
- Veranstaltungen verwalten
- Hilfestellungen bereitstellen
- Facebook und WhatsApp als Verteilerkanäle nutzen
- Fragen aus dem digitalen Alltag beantworten

---

# Mission

Digitale Informationen verständlich, dauerhaft und leicht auffindbar bereitstellen.

---

# Zielgruppen

- Seniorinnen und Senioren
- Bürgerinnen und Bürger im Pirmasenser Land
- Teilnehmer von Digitalbotschafter-Veranstaltungen
- Mitglieder der bisherigen Teams Community

---

# Nicht-Ziele

Die Plattform soll nicht sein:

- ein soziales Netzwerk
- ein Messenger
- ein komplexes Forum

Community-Funktionen werden schrittweise ergänzt.

---

# Projektziele

## Kurzfristig

- Projektplanung abschließen
- Architektur definieren
- Datenmodell entwickeln
- Grundsystem aufbauen

## Mittelfristig

- Artikelverwaltung
- Veranstaltungsverwaltung
- FAQ-System
- Downloadbereich

## Langfristig

- Ablösung der Teams Community
- zentrale Wissensplattform
- Community-Bereich
- Social-Media-Integration

---

# Entwicklungsumgebung

## Projektpfad

C:\Users\jschn\Documents\Schneidmann Jürgen\Projekte\DigiBo\Projekt 27

## Veröffentlichungsbereich

...\Projekt 27\GitHub

---

# Architekturprinzipien

## Daten vor Oberfläche

Datenmodell vor UI.

## Dokumentation vor Umsetzung

Jede Funktion wird dokumentiert.

## Modulare Entwicklung

Jedes Modul besitzt:

- definierten Zweck
- definierte Datenquelle
- definierte Schnittstellen

## Wiederverwendbarkeit

Gemeinsame Komponenten werden nur einmal entwickelt.

---

# Zielarchitektur

```text
Projekt 27
│
├── planning.html
├── dashboard.html
├── index.html
│
├── admin
├── assets
├── pages
├── docs
├── backups
├── export
│
├── data
│   ├── planning
│   ├── articles
│   ├── categories
│   ├── events
│   ├── faq
│   └── settings
│
└── GitHub
```

---

# Wissensbereiche

- Digitale Grundlagen
- Hilfe im digitalen Alltag
- Sicherheit & Betrugsschutz
- Smartphone-Tipps
- WhatsApp-Hilfe
- KI & Copilot

---

# Projektregeln

- Keine Datei ohne Dokumentation
- Keine Datenstruktur ohne Schema
- Keine produktiven Daten ausschließlich im Browser
- Entwicklung lokal
- Tests lokal
- GitHub nur für freigegebene Versionen
- Beschreibende Namen verwenden
- Kommentare verpflichtend
- Modular entwickeln

---

# Erfolgskriterien

Die Plattform ist erfolgreich, wenn:

- Inhalte dauerhaft auffindbar sind
- die Teams Community ersetzt werden kann
- Fachbeiträge zentral verwaltet werden
- Veranstaltungen veröffentlicht werden können
- Facebook und WhatsApp auf die Plattform verweisen
- Wissen langfristig erhalten bleibt

---

# Genehmigte ADRs

- ADR-001 Entwicklungsmodell
- ADR-002 Design
- ADR-003 Plattformziel
- ADR-004 Projektablage
- ADR-005 Zielarchitektur
- ADR-006 Dokumentationspflicht
- ADR-007 Projektmethodik
- ADR-008 Data First
- ADR-009 Architektur vor Implementierung
- ADR-010 Modulare Architektur
