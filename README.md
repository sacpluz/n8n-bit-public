# n8n Workshop – bridgingIT

Handouts und Workflow-Vorlagen für den hands-on n8n-Workshop.

> 💡 Lasst das Handout des aktuellen Moduls in einem **zweiten Browser-Tab** offen. Code-Blöcke haben oben rechts einen Kopieren-Knopf.

## Diese Links braucht ihr

| Was | Link |
|---|---|
| **n8n-Instanz** | siehe Teams-Nachricht oder Einladung |
| **Scoreboard** | [Scoreboard-Sheet](https://docs.google.com/spreadsheets/d/1DS4TBndsu4CaxJHX0MR9kY7Giit6CLYWVWOaPDk_WFs/edit?gid=2055228191#gid=2055228191) |
| **Handouts (dieses Repo)** | [github.com/sacpluz/n8n-bit-public](https://github.com/sacpluz/n8n-bit-public) |

## Ablauf: 09:00 bis 15:00 Uhr

**So läuft jedes Modul:**

1. **Erklärung** online in Teams per Bildschirmfreigabe: was das Modul zeigt, die wichtigsten Nodes im Playground.
2. **Aufgabe**: Jede Person arbeitet für sich. Kommst du nicht weiter: in Teams die **Hand heben**. Du wirst in einen eigenen Breakout-Raum verschoben, Timo oder Sascha kommen dazu.
3. **Besprechung** (5 min): Lösung zeigen und kurz durchgehen, wo es gehakt hat.

| Zeit | Block | Erklärung | Aufgabe | Besprechung | Wer |
|---|---|---|---|---|---|
| 09:00–09:10 | **[Intro](intro.md)**: Ziele, Ablauf, Scoreboard, Instanz-Check | 10 | | | Sascha |
| 09:10–09:35 | **[Modul 0](modul-00-grundlagen/README.md)** – UI, JSON & Data Mapping | 5 | 15 | 5 | Sascha |
| 09:35–10:20 | **[Modul 1](modul-01-data-1/README.md)** – Data 1 | 10 | 30 | 5 | Sascha |
| 10:20–10:35 | ☕ Pause | | | |  |
| 10:35–11:00 | **[Modul 2](modul-02-data-2/README.md)** – Data 2 | 5 | 15 | 5 | Timo |
| 11:00–11:30 | **[Modul 3](modul-03-workflows-steuern/README.md)** – Workflows steuern | 5 | 20 | 5 | Timo |
| 11:30–12:00 | **[Modul 4](modul-04-triggers/README.md)** – Triggers | 5 | 20 | 5 | Sascha |
| 12:00–13:00 | 🍽 Mittagspause | | | |  |
| 13:00–13:15 | **[Modul 5](modul-05-error-handling/README.md)** – Error Handling (Demo) | 10 | | 5 | Sascha |
| 13:15–13:55 | **[Modul 6](modul-06-files/README.md)** – Files | 10 | 25 | 5 | Timo |
| 13:55–14:05 | **[Modul 6.1](modul-06-1-architektur/README.md)** – Workflows richtig bauen (Demo) | 10 | | | Sascha |
| 14:05–14:15 | ☕ Pause | | | |  |
| 14:15–14:55 | **[Modul 7](modul-07-ai-model/README.md)** – AI + Model | 10 | 25 | 5 | Sascha |
| 14:55–15:00 | **Abschluss**: Feedback | 5 | | | Sascha |

Alle Angaben in Minuten. Sind wir früher fertig, ist das auch in Ordnung.

Den [Enterprise-Ausblick](enterprise-ausblick.md) und [Modul 8](modul-08-ai-structured-data/README.md) – AI + Structured Data gibt es zum Nachlesen.

## So arbeitet ihr

1. Pro Modul gibt es ein **Handout** mit den Aufgaben (`README.md`), die **Erklärungen** des Trainers zum Nachlesen (`TRAINER.md`) und eine **Workflow-Vorlage** (`.json`). Die Vorlage liegt meist schon in eurem Ordner in n8n. Sonst: in n8n neuer Workflow → Menü `⋯` → **Import from File**.
2. Der Node **Ergebnis prüfen** sagt euch im Feld `hinweise`, was noch nicht stimmt.
3. Euer Name fürs Scoreboard steht in **AUFGABE 0**, dem ersten Node jedes Workflows (Modul 4: im Workflow-Namen). Wie gewertet wird: [Scoreboard](scoreboard.md). Die Abgaben aller Teams seht ihr live im [Scoreboard-Sheet](https://docs.google.com/spreadsheets/d/1DS4TBndsu4CaxJHX0MR9kY7Giit6CLYWVWOaPDk_WFs/edit?gid=2055228191#gid=2055228191).

## Module

| # | Modul | Handout | Wer |
|---|---|---|---|
| 0 | Grundlagen: UI, JSON & Data Mapping | [modul-00-grundlagen](modul-00-grundlagen/README.md) | Sascha |
| 1 | Data 1: Lead Qualification | [modul-01-data-1](modul-01-data-1/README.md) | Sascha |
| 2 | Data 2: Datenqualität | [modul-02-data-2](modul-02-data-2/README.md) | Timo |
| 3 | Workflows steuern | [modul-03-workflows-steuern](modul-03-workflows-steuern/README.md) | Timo |
| 4 | Triggers | [modul-04-triggers](modul-04-triggers/README.md) | Sascha |
| 5 | Error Handling | [modul-05-error-handling](modul-05-error-handling/README.md) | Sascha |
| 6 | Files | [modul-06-files](modul-06-files/README.md) | Timo |
| 6.1 | Workflows richtig bauen (Demo) | [modul-06-1-architektur](modul-06-1-architektur/README.md) | Sascha |
| 7 | AI + Model | [modul-07-ai-model](modul-07-ai-model/README.md) | Sascha |
| 8 | AI + Structured Data (zum Nachlesen, nicht im Ablauf) | [modul-08-ai-structured-data](modul-08-ai-structured-data/README.md) | Sascha |

## Weiterlesen

- [Enterprise-Ausblick](enterprise-ausblick.md): Was es braucht, damit Workflows im Unternehmen produktiv laufen.
- [Scoreboard](scoreboard.md): Regeln des Wettbewerbs.

## Beispiele

Fertige Workflows zum Anschauen und Weiterbauen: MCP Client und Server, Human in the Loop, Multi Agent, Parallelisierung, n8n-Backup nach GitHub. Übersicht und Einrichtung: [z_beispiele](z_beispiele/README.md).
