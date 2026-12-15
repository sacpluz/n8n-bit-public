# Willkommen zum n8n-Workshop

**Heute: 09:00 bis 15:00 Uhr · Timo und Sascha**

---

## Ziel des Workshops

- **Grundverständnis für n8n:** Ihr wisst, was n8n kann und wo seine Grenzen liegen.
- **Nodes einsetzen:** Ihr baut eigene Workflows, die Daten holen, prüfen, umbauen, weitergeben und mit KI anreichern.
- **Prozesse optimieren:** Ihr erkennt, welche Abläufe sich für Automatisierung eignen und wo ein guter erster Kandidat bei euch steckt.
- **Spielerisch und hands-on:** Wenig Folien, viel selbst bauen, mit Challenges und Scoreboard.

## Warum n8n?

- **Prozesse statt Einzelaufgaben:** n8n verbindet Systeme (E-Mail, Formulare, APIs, Dateien, KI-Modelle) zu einem Ablauf, der von selbst startet und jedes Mal gleich läuft.
- **Sichtbar und nachvollziehbar:** Jeder Schritt ist ein Node, jede Ausführung lässt sich mit Ein- und Ausgaben nachlesen. Auch wer nicht programmiert, versteht den Ablauf.
- **KI kontrolliert einsetzen:** Das Modell erledigt einen klar abgegrenzten Schritt (Rechnung lesen, Anfrage sortieren), der Rest bleibt feste Logik.
- **Betreibbar:** Workflows laufen auf einer eigenen Instanz, mit Rechten, Credentials und Fehlerbehandlung. So wird aus einem Experiment ein Prozess im Unternehmen.
- **Wissen, das mitwandert:** n8n bringt über 500 fertige Nodes mit. Wichtiger ist das Prinzip dahinter: Trigger, Schritte, Daten zuordnen, Bedingungen, Schleifen, Fehlerbehandlung. Make, Zapier, Power Automate und die Agent-Flows in Copilot Studio funktionieren nach derselben Logik. Wer n8n versteht, findet sich dort schnell zurecht, nur Begriffe und Bedienung sind anders.

## n8n oder Claude Code?

Beide können KI-Agenten laufen lassen. Der Unterschied liegt darin, **wer den Ablauf festlegt**: In n8n legt ihr ihn fest, und die KI entscheidet nur in einzelnen Nodes. In Claude Code plant der Agent den Weg selbst.

| | **n8n** | **Claude Code** |
|---|---|---|
| **Was es ist** | Workflow-Plattform: ihr baut den Ablauf aus Nodes, die Instanz führt ihn aus | KI-Agent von Anthropic („agentic coding tool“): liest Dateien, schreibt Code, führt Befehle aus. Läuft im Terminal, in der IDE, in der Desktop-App, im Browser |
| **Wer steuert** | der Workflow. Ein AI-Agent-Node darf innerhalb seines Schritts selbst Tools wählen, aber nur die, die ihr ihm gebt | das Modell. Es entscheidet bei jeder Aufgabe neu, welche Schritte und Werkzeuge es braucht |
| **Start** | Trigger: Formular, Webhook, Zeitplan, E-Mail, Chat | meist eine Aufgabe im Dialog. Geht auch ohne Dialog: per Kommandozeile (`claude -p`), in GitHub Actions oder als geplante Aufgabe (noch Vorschau) |
| **Systeme anbinden** | über 500 fertige Nodes, Credentials zentral | über MCP-Server und Kommandozeilen-Werkzeuge, meist pro Arbeitsplatz eingerichtet |
| **Nachvollziehen** | jede Ausführung mit Ein- und Ausgabe pro Node, Error-Workflow, Freigabe-Schritt vor heiklen KI-Aktionen (Human in the Loop) | Gesprächsverlauf und Änderungen (z. B. im Git-Diff). Jeder Lauf kann anders ausfallen, das Ergebnis prüft ein Mensch |
| **Betrieb im Unternehmen** | Rollen und Projekte, SSO, Git-Umgebungen, externe Secrets, Log-Streaming (Enterprise) | Rechte-Modi und Hooks begrenzen, was der Agent darf. Gedacht für Arbeit mit Mensch im Blick, nicht als Prozess-Engine |
| **Gut für** | wiederkehrende Prozesse mit klaren Regeln, die unbeaufsichtigt laufen sollen | Software entwickeln, Analysen, Recherche, Dokumente, einmalige oder offene Aufgaben |

**Faustregel:** Gleicher Ablauf, oft, unbeaufsichtigt → n8n. Jede Aufgabe anders, braucht Nachdenken, ein Mensch schaut drauf → Claude Code.

**Zusammen:** Über MCP sprechen beide miteinander. Claude kann freigegebene n8n-Workflows als Werkzeug aufrufen und (ab n8n 2.13) Workflows bauen oder ändern. Umgekehrt kann ein n8n-Agent die Tools eines MCP-Servers nutzen. Ein typischer Weg: mit Claude Code den Workflow oder einen Code-Node entwerfen, in n8n betreiben.

## Unsere Plattform

Ihr arbeitet heute auf der **n8n-Enterprise-Plattform von bridgingIT**: selbst betrieben in Azure (Region Schweden), die KI-Modelle kommen aus Azure AI Foundry, Dateien aus Azure Blob Storage. Die Daten bleiben in unserer eigenen Umgebung. Was es für den produktiven Einsatz darüber hinaus braucht, steht im [Enterprise-Ausblick](enterprise-ausblick.md).

## Training v2.0: Was ist neu?

Die erste Runde lief im Mai 2026. Aus eurem Feedback und dem Umzug auf die eigene Plattform ist diese Fassung entstanden.

**Aus dem Feedback:**

- **Neues Modul 0** für UI, JSON und Data Mapping. Das hat in Modul 1 damals am meisten Zeit gekostet.
- **Handouts im GitHub-Repo** statt in Sticky Notes: im zweiten Tab offen, Code per Knopf kopieren.
- **Alles vorverdrahtet:** Ihr füllt nur Einstellungen aus und müsst nichts einrichten. Die Credentials sind schon angelegt.
- **Node „Ergebnis prüfen“** in jeder Challenge sagt euch, was noch nicht stimmt, dazu eine Fehlertabelle im Handout.
- **„Schon fertig?“-Aufgaben** für alle, die schneller sind.
- **Scoreboard** als gemeinsames Google Sheet, die Abgabe geht automatisch dorthin.
- **Ein ganzer Tag** mit festem Ablauf pro Modul (Erklärung, Aufgabe, Besprechung) und zwei Trainern.
- **Enterprise-Ausblick:** Was es für den produktiven Einsatz braucht.

**Eigene Plattform:**

- Die Instanz läuft auf der **bridgingIT-n8n-Enterprise-Plattform** in Azure statt in der n8n-Cloud.
- KI-Modelle kommen aus **Azure AI Foundry** (`gpt-5-mini`) statt von Google Gemini.
- Dateien in Modul 6 liest n8n direkt aus **Azure Blob Storage**, ohne eigene Zugangsdaten.

---

## Das Setting

| Was | Wie |
|---|---|
| **Format** | Online in Microsoft Teams, ein Tag, alles hands-on |
| **Gruppe** | höchstens 12 Teilnehmende, **jede Person arbeitet für sich** an ihrem eigenen Workflow |
| **Trainer** | Timo und Sascha, einer erklärt, einer hilft in den Breakout-Räumen |
| **Werkzeug** | eine gemeinsame Instanz der bridgingIT-n8n-Enterprise-Plattform, jede Person hat einen eigenen Ordner |
| **Material** | Handouts und Vorlagen im öffentlichen GitHub-Repo, zum Mitnehmen nach dem Workshop |
| **Wettbewerb** | Scoreboard pro Modul, aber ohne Siegerehrung: Es geht ums Lernen |
| **Tipp** | Eine Maus macht das Verbinden von Nodes viel leichter |

---

## Was ihr erwarten könnt

- Den Workshop gab es vor gut einem halben Jahr schon einmal. Das Feedback von damals steckt in dieser Fassung.
- Wir sind intern unter uns: Ihr seid auch Testgruppe. Nicht alles wird beim ersten Mal rund laufen.
- Wo es hakt (unklare Aufgabe, Tempo zu schnell oder zu langsam, Fehler im Handout): bitte gleich sagen. Nur so wird der Kurs für die nächste Gruppe besser.
- Ein Einstieg, kein Expertenkurs: Ihr lernt die Grundlagen, nicht jede Funktion von n8n.
- Nicht jedes Modul muss fertig werden. Lieber verstehen als durchklicken, die Lösung zeigen wir in der Besprechung.
- Werden wir früher fertig, ist das auch gut.

---

## Was ihr heute mitnehmt

- Ihr könnt n8n bedienen: Nodes verbinden, JSON lesen, Daten mappen.
- Ihr baut Workflows, die Daten filtern, zusammenführen und weiterreichen.
- Ihr startet Workflows per Formular, Webhook, Zeitplan, Chat und E-Mail.
- Ihr lasst KI Rechnungen lesen, Texte schreiben und Anfragen sortieren.
- Ihr wisst, was es braucht, damit Workflows im Unternehmen produktiv laufen.

---

## Der Tag

| Zeit | Was | Wer |
|---|---|---|
| 09:00 | Intro | Sascha |
| 09:10 | [Modul 0](modul-00-grundlagen/README.md) – UI, JSON & Data Mapping | Sascha |
| 09:35 | [Modul 1](modul-01-data-1/README.md) – Data 1 | Sascha |
| 10:20 | ☕ Pause | |
| 10:35 | [Modul 2](modul-02-data-2/README.md) – Data 2 | Timo |
| 11:00 | [Modul 3](modul-03-workflows-steuern/README.md) – Workflows steuern | Timo |
| 11:30 | [Modul 4](modul-04-triggers/README.md) – Triggers | Sascha |
| 12:00 | 🍽 Mittagspause | |
| 13:00 | [Modul 5](modul-05-error-handling/README.md) – Error Handling (Demo) | Sascha |
| 13:15 | [Modul 6](modul-06-files/README.md) – Files | Timo |
| 13:55 | [Modul 6.1](modul-06-1-architektur/README.md) – Workflows richtig bauen (Demo) | Sascha |
| 14:05 | ☕ Pause | |
| 14:15 | [Modul 7](modul-07-ai-model/README.md) – AI + Model | Sascha |
| 14:55 | Feedback | Sascha |
| 15:00 | Ende (früher fertig ist auch gut) | |

---

## So läuft jedes Modul

1. **Erklärung** online in Teams per Bildschirmfreigabe: Wir zeigen die wichtigsten Nodes im Playground.
2. **Aufgabe**: Jede Person für sich. Alles, was ihr eintragen müsst, steht im Handout.
3. **Besprechung**, 5 Minuten: Lösung zeigen, kurz klären, wo es gehakt hat.

### Ihr hängt fest?

✋ **In Teams die Hand heben.** Wir schieben dich in einen eigenen Breakout-Raum, Timo oder Sascha kommen dazu. Danach geht's zurück in den Hauptraum.

---

## Eure Arbeitsumgebung

- **n8n-Instanz:** Ihr seid angemeldet? In eurem **Ordner mit eurem Namen** liegen die Workflows. Bitte nur dort arbeiten.
- **Credentials** (Azure, Gmail) sind schon angelegt und geteilt. Ihr müsst nichts einrichten.
- **Handouts:** [github.com/sacpluz/n8n-bit-public](https://github.com/sacpluz/n8n-bit-public). Im **zweiten Browser-Tab** offen lassen, Code-Blöcke haben einen Kopieren-Knopf.
- Jeder Workflow hat links den **Playground** (zum Ausprobieren) und rechts die **Challenge** (Nodes `AUFGABE …`).

---

## Scoreboard

- Euer **Name** steht im ersten Node `AUFGABE 0 – Namen eintragen` (Modul 4: im Workflow-Namen).
- Am Ende jeder Challenge prüft der Node **Ergebnis prüfen**, ob alles stimmt. Im Feld `hinweise` steht, was noch fehlt.
- Die Abgabe landet automatisch im [Scoreboard-Sheet](https://docs.google.com/spreadsheets/d/1DS4TBndsu4CaxJHX0MR9kY7Giit6CLYWVWOaPDk_WFs/edit?gid=2055228191#gid=2055228191). Das ist für alle offen.

**Erst richtig, dann schnell:** Nur korrekte Abgaben zählen. Mehrfach abgeben schadet nicht.

---

## Instanz-Check (jetzt)

1. n8n öffnen und den eigenen Ordner finden.
2. Workflow **Modul 0** öffnen.
3. Im Node `AUFGABE 0 – Namen eintragen` steht euer Name.
4. Handout von [Modul 0](modul-00-grundlagen/README.md) im zweiten Tab öffnen.

Klappt etwas nicht: ✋ Hand heben.

**Los geht's mit [Modul 0](modul-00-grundlagen/README.md).**
