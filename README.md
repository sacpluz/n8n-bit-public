# n8n Workshop – bridgingIT

Handouts und Workflow-Vorlagen für den hands-on n8n-Workshop.

> 💡 Lasst das Handout des aktuellen Moduls in einem **zweiten Browser-Tab** offen. Code-Blöcke haben oben rechts einen Kopieren-Knopf.

## Ablauf: 09:00 bis 15:00 Uhr

**So läuft jedes Modul:**

1. **Erklärung** am Beamer: was das Modul zeigt, die wichtigsten Nodes im Playground.
2. **Aufgabe** im Team. Kommt ihr nicht weiter: in Teams die **Hand heben**. Ihr werdet in einen eigenen Breakout-Raum verschoben, Timo oder Sascha kommen dazu.
3. **Besprechung** (5 min): Lösung zeigen und kurz durchgehen, wo es gehakt hat.

| Zeit | Block | Erklärung | Aufgabe | Besprechung |
|---|---|---|---|---|
| 09:00–09:10 | **Intro**: Ziele, Ablauf, Scoreboard, Instanz-Check | 10 | | |
| 09:10–09:35 | **[Modul 0](modul-00-grundlagen/README.md)** – UI, JSON & Data Mapping | 5 | 15 | 5 |
| 09:35–10:20 | **[Modul 1](modul-01-data-1/README.md)** – Data 1 | 10 | 30 | 5 |
| 10:20–10:35 | ☕ Pause | | | |
| 10:35–11:00 | **[Modul 2](modul-02-data-2/README.md)** – Data 2 | 5 | 15 | 5 |
| 11:00–11:30 | **[Modul 3](modul-03-workflows-steuern/README.md)** – Workflows steuern | 5 | 20 | 5 |
| 11:30–12:00 | **[Modul 4](modul-04-triggers/README.md)** – Triggers | 5 | 20 | 5 |
| 12:00–12:45 | 🍽 Mittagspause | | | |
| 12:45–13:00 | **[Modul 5](modul-05-error-handling/README.md)** – Error Handling (Demo) | 10 | | 5 |
| 13:00–13:40 | **[Modul 6](modul-06-files/README.md)** – Files | 10 | 25 | 5 |
| 13:40–13:55 | ☕ Pause | | | |
| 13:55–14:35 | **[Modul 7](modul-07-ai-model/README.md)** – AI + Model | 10 | 25 | 5 |
| 14:35–14:45 | **[Modul 8](modul-08-ai-structured-data/README.md)** – AI + Structured Data (Demo) | 5 | | 5 |
| 14:45–15:00 | **[Enterprise-Ausblick](enterprise-ausblick.md)** und Abschluss: Siegerehrung, Feedback | 15 | | |

Alle Angaben in Minuten.

Modul 3.1 (Looping) und Modul 9 (Tools und DBs) sind nicht im Workshop, das Material bleibt zum Selbststudium.

## So arbeitet ihr

1. **Vor dem Workshop:** [Credentials anlegen](modul-00-credentials/README.md) (10 min).
2. Pro Modul gibt es ein **Handout** mit den Aufgaben (`README.md`), die **Erklärungen** des Trainers zum Nachlesen (`TRAINER.md`) und eine **Workflow-Vorlage** (`.json`). Die Vorlage liegt meist schon in eurem Ordner in n8n. Sonst: in n8n neuer Workflow → Menü `⋯` → **Import from File**.
3. Der Node **Ergebnis prüfen** sagt euch im Feld `hinweise`, was noch nicht stimmt.
4. Euer Name fürs Scoreboard steht in **AUFGABE 0**, dem ersten Node jedes Workflows (Modul 4: im Workflow-Namen). Wie gewertet wird: [Scoreboard](scoreboard.md).

## Module

| # | Modul | Handout |
|---|---|---|
| vorab | Credentials anlegen | [modul-00-credentials](modul-00-credentials/README.md) |
| 0 | Grundlagen: UI, JSON & Data Mapping | [modul-00-grundlagen](modul-00-grundlagen/README.md) |
| 1 | Data 1: Lead Qualification | [modul-01-data-1](modul-01-data-1/README.md) |
| 2 | Data 2: Datenqualität | [modul-02-data-2](modul-02-data-2/README.md) |
| 3 | Workflows steuern | [modul-03-workflows-steuern](modul-03-workflows-steuern/README.md) |
| 3.1 | Looping (Bonus, nicht im Workshop) | [modul-03-1-looping-bonus](modul-03-1-looping-bonus/README.md) |
| 4 | Triggers | [modul-04-triggers](modul-04-triggers/README.md) |
| 5 | Error Handling | [modul-05-error-handling](modul-05-error-handling/README.md) |
| 6 | Files | [modul-06-files](modul-06-files/README.md) |
| 7 | AI + Model | [modul-07-ai-model](modul-07-ai-model/README.md) |
| 8 | AI + Structured Data | [modul-08-ai-structured-data](modul-08-ai-structured-data/README.md) |
| 9 | Tools und DBs (nicht im Workshop) | [modul-09-tools-dbs](modul-09-tools-dbs/README.md) |

## Weiterlesen

- [Enterprise-Ausblick](enterprise-ausblick.md): Was es braucht, damit Workflows im Unternehmen produktiv laufen.
- [Scoreboard](scoreboard.md): Regeln des Wettbewerbs.

## Beispiele

Fertige Workflows zum Anschauen und Weiterbauen: MCP Client und Server, Human in the Loop, Multi Agent, Parallelisierung, n8n-Backup nach GitHub. Übersicht und Einrichtung: [z_beispiele](z_beispiele/README.md).
