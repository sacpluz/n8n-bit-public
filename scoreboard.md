# Scoreboard – so funktioniert der Wettbewerb

Jeder Challenge-Workflow schickt sein Ergebnis am Ende an ein gemeinsames **Google Sheet**. Ein kleines Apps Script im Sheet nimmt die Abgabe an, die Rangliste rechnet das Sheet selbst aus. Niemand braucht dafür eine Credential.

**Das Sheet für alle:** [Scoreboard-Sheet](https://docs.google.com/spreadsheets/d/1DS4TBndsu4CaxJHX0MR9kY7Giit6CLYWVWOaPDk_WFs/edit?gid=2055228191#gid=2055228191). Es gibt keine Siegerehrung, das Sheet ist für alle offen und zeigt, wie weit die Teams sind.

## Die Regel

**Die Logik entscheidet, nicht das Tempo allein.**

1. Nur **korrekte** Abgaben kommen in die Wertung.
2. Unter den korrekten gewinnt die **früheste**.
3. Pro Name zählt die **früheste korrekte** Abgabe. Mehrfach abgeben schadet nicht und bringt keine zusätzlichen Plätze.
4. Modul 4: Es gewinnt, wer zuerst **alle drei Trigger** (Webhook, Schedule, Chat) ausgelöst hat.

Ein schneller, falscher Workflow bringt nichts. Erst richtig, dann schnell.

## Was technisch passiert

```
Teilnehmer-Workflow
… → Ergebnis prüfen → Scoreboard – Ergebnis eintragen ──POST──▶ Apps Script ──▶ Tab „Abgaben" ──▶ Tab „Rangliste" (Formeln)
                                                                              └──▶ Tab „Status" (pro Person und Modul, eine Spalte pro Aufgabe)
```

| Schritt | Was |
|---|---|
| **Ergebnis prüfen** | Prüft jede Aufgabe einzeln am Output ihres Nodes. Feld `aufgaben`: pro Aufgabe `✅`, `❌ Grund` oder `⚠️ Erst Aufgabe X beheben` (Folgefehler nach dem ersten Fehler). Dazu `korrekt` und `hinweise` (alle Gründe in einer Zeile) |
| **Scoreboard – Ergebnis eintragen** | HTTP Request an das Apps Script im Sheet: Name, Modul, Korrekt, Details, Aufgaben |
| **Apps Script** | Setzt die Zeit und hängt eine Zeile an `Abgaben` an. Schreibt außerdem den letzten Stand pro Name und Modul in den Tab `Status` (legt ihn beim ersten Mal selbst an, oder per Funktion `statusAnlegen`). In Modul 4 sammelt die Zeile die drei Trigger |
| **Rangliste** | Tab im Sheet, rechnet aus den Abgaben die Plätze aus |

- Der **Name** steht in Modul 0–3 und 6 im Node `AUFGABE 0 – Namen eintragen` (Feld `name`). Das Setup-Skript füllt ihn vor, sonst tragen ihn die Teilnehmer selbst ein. Fehlt er, meldet `Ergebnis prüfen` das, und das Skript lehnt die Abgabe ab.
- **Modul 4** hat drei Trigger und keinen gemeinsamen ersten Node. Dort kommt der Name aus dem Workflow-Namen (alles vor dem ersten ` – `). Umbenennen ist die erste Anweisung im Workflow.
- Die **Zeit** setzt das Apps Script beim Eintragen, also für alle auf derselben Uhr.
- In Modul 4 schreibt jeder Trigger eine eigene Zeile (`Scoreboard – Webhook eintragen` usw.).
- **Damit die Prüfung auch bei Fehlern läuft** (seit 09.12.2026): Alle `AUFGABE`-Nodes außer `AUFGABE 0` und `06b` stehen auf *On Error: Continue (using regular output)*, Nodes, die leer ausgehen können, auf *Always Output Data*. So bricht ein falsch eingestellter Node den Lauf nicht ab, `Ergebnis prüfen` findet das Fehler-Item und nennt die Meldung von n8n. Quelle des Prüfcodes: Kopf und Fuß sind in allen Modulen gleich, nur der Teil pro Aufgabe ist modulspezifisch. Am 09.12.2026 auf der Instanz getestet: Lösungen 0–3 alle ✅, absichtlich falsche Varianten (Split-Feld, Filter-Feld, Node-Name im Code, fehlende Sortierung, Typ Text statt Number) werden der richtigen Aufgabe zugeordnet. Modul 6 nur lokal mit Beispieldaten getestet (Azure-Credential ungültig).

## Was gewertet wird

| Modul | Korrekt, wenn |
|---|---|
| 0 | alle sieben Felder den richtigen Wert haben, `anzahl_positionen` als Zahl und `grosse_bestellung` als Boolean |
| 1 | genau die drei richtigen Leads `Qualifiziert` / `Hoch` und die zwei anderen `Abgelehnt` / `Niedrig` sind |
| 2 | genau die fünf erwarteten Abonnenten in der richtigen Reihenfolge ankommen |
| 3 | ein bekannter Lieferant und ein Preis größer 0 ankommen. Der Kurs ändert sich täglich, deshalb wird der Betrag nicht fest geprüft |
| 4 | jeder der drei Trigger einmal ausgelöst hat. Erst dann erscheint der Name in der Rangliste, Platz nach dem Zeitpunkt des dritten Triggers |
| 6 | PDF und Bild aus dem Ingest-Container mit richtiger Rechnungsnummer und richtigem Bruttobetrag im Export-Container liegen |

Ob eine Abgabe korrekt ist, entscheidet der Node `Ergebnis prüfen` im Workflow. Er steht als „BEREITS FERTIG – nicht verändern" im Workflow.
