# Modul 07 – AI + Model

**Was der Workflow macht:** Eine Kundennachricht kommt per Chat rein. Der Workflow erkennt Stimmung und Thema und antwortet passend, bei Rechnungsfragen mit echten Kundendaten.

![Chat-Blasen laufen an einer Stimmungsampel vorbei, eine rote wird zum Stop-Schild umgeleitet, der Roboter sortiert die übrigen in die Körbe Rechnung, Technik und Feedback und schreibt Antworten, daneben ein Karteikasten mit Kundendaten](bilder/kundennachrichten.webp)

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-07-ai-model.json`](modul-07-ai-model.json)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

Automatisierter Support mit AI

| ⏱ Dauer | ca. 20 Minuten | 8 Nodes | 👤 Einzelarbeit |

---

## 🎯 Szenario

Euer Unternehmen bekommt täglich Nachrichten von Kunden — Rechnungsfragen, technische Probleme, Feedback. Bisher landet alles im selben Postfach und wird manuell sortiert. Ihr baut einen Workflow, der eingehende Chat-Nachrichten automatisch nach Stimmung filtert, nach Thema klassifiziert und jeweils mit einer passenden KI-Antwort reagiert. Rechnungsanfragen werden zusätzlich mit echten Kundendaten aus der Datenbank beantwortet.

Der Workflow ist bereits vollständig aufgebaut und verdrahtet. Eure Aufgabe: die einzelnen Nodes konfigurieren, sodass der Flow korrekt funktioniert.

---

## Workflow-Übersicht

```
Chat-Nachricht
  → Sentiment Analysis
      → [negativ]  Stop and Error
      → [sonst]    Text Classifier
                     → Rechnung          → Information Extractor → GetCustomer → Invoice Answer
                     → Tech. Problem     → Technical Support Answer
                     → Feedback          → Answer Feedback
```

---

## Aufgaben

Prompts, Kategorien und System Messages stehen schon in den Nodes. Ihr sagt jedem Node, mit welchen Daten er arbeitet. Expressions müsst ihr nicht abtippen: Feld links im Input-Panel suchen und ins Eingabefeld **ziehen**. Steht die Chat-Nachricht nicht im Input, oben im Input-Panel den Node `When chat message received` auswählen.

### 1. Sentiment Analysis – Eingabe (`Sentiment Analysis`)

| Einstellung | Wert |
|---|---|
| Text to Analyze | `{{ $json.chatInput }}` |

> 💡 System Prompt (Stimmung nach Ton, nicht nach Thema) und *Include Detailed Results* sind schon eingestellt. Der Node hat drei Ausgänge: positiv, neutral, negativ. Negativ führt zu *Stop and Error*, unhöfliche Nachrichten brechen ab.

---

### 2. Text Classifier – Eingabe (`Text Classifier`)

| Einstellung | Wert |
|---|---|
| Text to Classify | `{{ $('When chat message received').item.json.chatInput }}` |

> 💡 Die drei Kategorien mit Beschreibung sind schon angelegt und verbunden: `Rechnung` → `Information Extractor`, `technisches Problem` → `Technical Support Answer`, `Feedback` → `Answer Feedback`. Schaut euch die Beschreibungen an: Ohne sie entscheidet das Modell nur nach dem Namen der Kategorie. Kategorien nicht umsortieren, die Ausgänge folgen der Reihenfolge.

---

### 3. Information Extractor – Felder definieren (`Information Extractor`)

Unter **Attributes** drei Felder anlegen:

| Name | Description |
|---|---|
| `Name` | `Name des Kunden im Format Vorname Nachname — kann fehlen` |
| `Kundennummer` | `Kundennummer im Format CUST-001 — kann fehlen` |
| `Rechnungsnummer` | `Rechnungsnummer im Format INV-001 — kann fehlen` |

> 💡 Alle drei sind optional: Kunden nennen mal den Namen, mal nur eine Nummer. Der Output landet unter `$json.output.Name` usw. `GetCustomer` danach ist fertig: ein Code-Node mit 10 Testkunden statt einer Datenbank. Findet er niemanden, liefert er `gefunden: false`.

---

### 4. Invoice Answer Chain – Kundendaten in den Prompt (`Invoice Answer Chain`)

Der Prompt steht schon, bei zwei Zeilen fehlt der Wert. Die Felder aus dem Input (`GetCustomer`) hinter den Doppelpunkt ziehen:

| Zeile im Prompt | Wert |
|---|---|
| `Bezahlstatus:` | `{{ $json.status }}` |
| `Betrag:` | `{{ $json.amount }}` |

---

### 5. Technical Support Answer – Eingabe (`Technical Support Answer`)

| Einstellung | Wert |
|---|---|
| Prompt (User Message) | `{{ $('When chat message received').item.json.chatInput }}` |

> 💡 **Warum ein Schritt und eine Längengrenze in der System Message?** Der Chat wartet, bis der ganze Workflow fertig ist. Dauert das länger als etwa 30 Sekunden, bricht die Anmeldung vor unserer n8n-Instanz die Verbindung ab und im Chat erscheint eine HTML-Fehlerseite (`502`). Jeder KI-Aufruf kostet Zeit, lange Antworten auch.

`Answer Feedback` ist fertig: Er nimmt die Chat-Nachricht automatisch und bedankt sich kurz.

---

### 6. Workflow testen
- [ ] Schickt mindestens **vier Testnachrichten** im Chat aus den Chat Beispielen und überprüfe was die Agenten jeweils Antworten.

---

## 💡 Tipps

- **Sentiment Analysis testen**: Schickt zuerst eine neutrale Nachricht — so seht ihr den Output-Aufbau bevor ihr weiter konfiguriert. Manchmal sind technische Probleme negativ :D
- **HTML-Code oder `502` im Chat**: Der Workflow hat länger als etwa 30 Sekunden gebraucht. Unter *Executions* nachsehen: Meist ist er trotzdem durchgelaufen, nur die Antwort kam zu spät. Prompts kürzer halten, Antworten begrenzen.
- **Execute Step**: Jeden Node einzeln ausführen bevor ihr weiterbaut. So seht ihr sofort ob die Konfiguration stimmt.
- **Information Extractor Output**: Schaut euch den Output genau an — `$json.output.Name`, `$json.output.Kundennummer` und `$json.output.Rechnungsnummer` müssen exakt so referenziert werden.
- **Kein passender Datensatz?**: Liefert GetCustomer `gefunden: false`, prüft im Output des Information Extractors, ob Name, Kundennummer oder Rechnungsnummer so ankommen wie in der Tabelle unten (Groß-/Kleinschreibung egal).

---

## Testkunden (in GetCustomer hinterlegt)

Zum Testen im Chat, z. B. „Ich bin Jan Richter, ist meine Rechnung bezahlt?“ oder „Wie ist der Stand von INV-006?“

| nr | invoice_nr | fullname | email | date | status | amount | product |
|---|---|---|---|---|---|---|---|
| CUST-001 | INV-001 | sabine müller | sabine.mueller@example.com | 2025-01-14 | bezahlt | 1.249,00 € | Consulting Paket M |
| CUST-002 | INV-002 | tom berger | tom.berger@example.com | 2025-02-03 | offen | 380,00 € | Support Flatrate |
| CUST-003 | INV-003 | lisa schmitt | lisa.schmitt@example.com | 2025-01-28 | bezahlt | 2.490,00 € | Consulting Paket L |
| CUST-004 | INV-004 | jan richter | jan.richter@example.com | 2025-03-11 | überfällig | 380,00 € | Support Flatrate |
| CUST-005 | INV-005 | petra klein | petra.klein@example.com | 2025-02-19 | bezahlt | 1.249,00 € | Consulting Paket M |
| CUST-006 | INV-006 | markus weber | markus.weber@example.com | 2025-03-05 | offen | 2.490,00 € | Consulting Paket L |
| CUST-007 | INV-007 | anna fischer | anna.fischer@example.com | 2025-01-07 | bezahlt | 380,00 € | Support Flatrate |
| CUST-008 | INV-008 | david schröder | david.schroeder@example.com | 2025-02-25 | überfällig | 1.249,00 € | Consulting Paket M |
| CUST-009 | INV-009 | julia braun | julia.braun@example.com | 2025-03-18 | offen | 2.490,00 € | Consulting Paket L |
| CUST-010 | INV-010 | michael wolf | michael.wolf@example.com | 2025-03-01 | bezahlt | 1.249,00 € | Consulting Paket M |

---

# Chat-Beispiele – Automatisierter Support mit AI

---

## Rechnung

1. *„Hallo, ich bin Sabine Müller. Ich wollte fragen ob meine Rechnung schon bezahlt wurde?"*
2. *„Guten Tag, ich bin Kunde CUST-004. Was ist der aktuelle Status meiner Rechnung?"*
3. *„Hi, ich habe die Rechnungsnummer INV-009 — können Sie mir sagen welches Produkt ich damals gekauft habe?"*
4. *„Hallo, ich bin Markus Weber, Kundennummer CUST-006, Rechnungsnummer INV-006. Ist meine Rechnung schon bezahlt?"*

---

## Technisches Problem

1. *„Seit dem letzten Update lässt sich das Dashboard nicht mehr öffnen. Ich bekomme nur einen weißen Bildschirm."*
2. *„Meine Exportfunktion hängt sich immer auf wenn ich mehr als 100 Datensätze auswähle. Das passiert seit gestern."*
3. *„Ich kann mich nicht mehr einloggen — das Passwort ist korrekt aber nach dem Klick auf 'Anmelden' passiert nichts."*

---

## Feedback

### Positiv

1. *„Ich wollte mich kurz melden — euer Support-Team hat mein Problem gestern super schnell gelöst. Danke!"*
2. *„Die neue Oberfläche ist wirklich gelungen, viel übersichtlicher als vorher. Weiter so!"*
3. *„Ich bin sehr zufrieden mit dem Consulting Paket. Die Einrichtung hat reibungslos geklappt."*

### Neutral

1. *„Ich nutze den Service jetzt seit drei Monaten. Läuft soweit, nichts zu beanstanden."*
2. *„Die Antwortzeiten sind okay. Manchmal dauert es etwas länger, aber es klappt."*
3. *„Das Onboarding war in Ordnung. Ein bisschen mehr Dokumentation wäre hilfreich gewesen."*

### Negativ

1. *„Das ist doch totaler Mist hier, nichts funktioniert wie es soll!!!"*
2. *„Ich bin stinksauer — zum dritten Mal dasselbe Problem und keine Lösung in Sicht. Was soll das?!"*
3. *„Euer Support ist eine absolute Katastrophe. Ich warte seit einer Woche auf eine Antwort!!!"*
