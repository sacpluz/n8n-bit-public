# Modul 07 – AI + Model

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

### 1. Sentiment Analysis – Eingabe konfigurieren (`Sentiment Analysis`)
- [ ] Setze das **Input**-Feld auf: `{{ $json.chatInput }}`
- [ ] Technisches Feedback wertet die KI als Negativ, weshalb ein **System Prompt Template** gesetzt werden muss: `Analyze the sentiment based on the tone and language of the message, not the topic. A neutral description of a technical problem should be classified as neutral, even if the topic is negative. Only classify a message as negative if the user is rude, insulting or clearly angry.`
- [ ] Optional: Aktiviere unter **Add Option** die Einstellung **Include Detailed Results**.

> 💡 **Hinweis:** Der Node hat drei Ausgänge: positiv, neutral, negativ. Der negative Ausgang führt direkt zu *Stop and Error* — unhöfliche Nachrichten brechen den Workflow ab.

---

### 2. Text Classifier – Text und Beschreibungen (`Text Classifier`)

Die drei Kategorien sind schon angelegt und ihre Ausgänge verbunden: `Rechnung` → `Information Extractor`, `technisches Problem` → `Technical Support Answer`, `Feedback` → `Answer Feedback`.

- [ ] Setze das **Text to Classify**-Feld auf: `{{ $('When chat message received').item.json.chatInput }}`
- [ ] Ergänze bei jeder Kategorie die **Description**:

  | Category | Description |
  |---|---|
  | `Rechnung` | `Fragen zu einer Rechnung, zum Bezahlstatus oder zu einem gekauften Produkt.` |
  | `technisches Problem` | `Ein technisches Problem, das gelöst werden muss.` |
  | `Feedback` | `Positives, neutrales oder negatives Feedback.` |

> 💡 **Hinweis:** Ohne Beschreibung entscheidet das Modell nur nach dem Namen der Kategorie. Die Beschreibung macht die Zuordnung genauer, gerade bei Grenzfällen wie „Mein gekauftes Produkt startet nicht“. Die Ausgänge folgen der Reihenfolge der Kategorien: Ausgang 0 = Rechnung, 1 = technisches Problem, 2 = Feedback. Kategorien also nicht umsortieren.

---

### 3. Information Extractor LLM Chain – Felder definieren (`Information Extractor`)
- [ ] Füge folgende **Attributes** hinzu:

  | Name | Description |
  |---|---|
  | `Name` | Name des Kunden im Format Vorname Nachname — kann fehlen |
  | `Kundennummer` | Kundennummer im Format CUST-001 — kann fehlen |
  | `Rechnungsnummer` | Rechnungsnummer im Format INV-001 — kann fehlen |

> 💡 **Hinweis:** Alle drei Felder sind optional — Kunden nennen manchmal nur ihren Namen, manchmal nur eine Nummer. Der Output landet unter `$json.output.Name`, `$json.output.Kundennummer` und `$json.output.Rechnungsnummer`.

---

#### 3.1 GetCustomer – fertig

`GetCustomer` ist ein fertiger Code-Node mit den 10 Testkunden (Tabelle unten). Er sucht den Kunden zu `Name`, `Kundennummer` oder `Rechnungsnummer` aus Aufgabe 3; ein Treffer reicht. Nichts einzustellen.

> 💡 Im echten Betrieb steht hier eine Datenbank-Abfrage (Data Table, Postgres, CRM). Findet `GetCustomer` niemanden, liefert er `gefunden: false`, und die Invoice Answer Chain fragt höflich nach.

---

#### 3.2 Invoice Answer Chain

| Einstellung | Wert |
|---|---|
| Source for Prompt (User Message) | `Define below` |
| Prompt (User Message) | siehe unten |

````
Folgende Rechnungsdaten sind in der Datenbank bekannt:    
Kundennummer: {{ $json.nr }}
Rechnungsdatum: {{ $json.date }}
Bezahlstatus: {{ $json.status }}
Betrag: {{ $json.amount }} Euro
Produkt: {{ $json.product }}    
Beantworte seine ursprüngliche Frage:    
{{ $('When chat message received').item.json.chatInput }}
````

Unter **Chat Messages (if Using a Chat Model)** eine Nachricht anlegen:

| Type Name or ID | Message |
|---|---|
| System | `Du bist ein freundlicher Support-Mitarbeiter. Du beantwortest Rechnungsfragen ausschließlich auf Basis der Kundendaten die dir übergeben werden. Erfinde keine Daten. Wenn kein passender Datensatz gefunden wurde, bitte den Kunden höflich um mehr Informationen.` |

---

### 4. Technical Support Answer LLM Chain
Beantwortet technische Probleme in einem Schritt: Das Modell überlegt die Ursache und antwortet dem Kunden direkt, kurz und mit konkreten Schritten.

| Einstellung | Wert |
|---|---|
| Source for Prompt (User Message) | `Define below` |
| Prompt (User Message) | `{{ $('When chat message received').item.json.chatInput }}` |

Unter **Chat Messages (if Using a Chat Model)** eine Nachricht anlegen:

| Type Name or ID | Message |
|---|---|
| System | `Du arbeitest im technischen Support von bIT. Überlege zuerst für dich, welche Ursache am wahrscheinlichsten ist. Antworte dann direkt dem Kunden: höchstens 5 kurze Stichpunkte mit konkreten Schritten zum Ausprobieren, ohne lange Einleitung. Fehlt dir eine wichtige Information, stelle am Ende genau eine Rückfrage.` |

> 💡 **Warum so kurz?** Der Chat wartet, bis der ganze Workflow fertig ist. Dauert das länger als etwa 30 Sekunden, bricht die Anmeldung vor unserer n8n-Instanz die Verbindung ab und im Chat erscheint eine HTML-Fehlerseite (`502`). Jeder KI-Aufruf kostet Zeit, lange Antworten auch. Deshalb ein Aufruf statt zwei und eine Längengrenze im Prompt.

---

### 5. Answer Feedback LLM Chain
Unter **Chat Messages (if Using a Chat Model)**:

| Type Name or ID | Message |
|---|---|
| System | `Du bist Support-Mitarbeiter bei bIT. Du weißt, dass Feedback wichtig ist, und würdigst es mit einer kurzen Rückmeldung. Bei bIT sind wir alle eine Familie. Antworte zügig – einfach, um den Leuten zu zeigen, dass du dankbar bist.` |

---

### 6. Workflow testen
- [ ] Schickt mindestens **vier Testnachrichten** im Chat aus den Chat Beispielen und überprüfe was die Agenten jeweils Antworten.

---

## 💡 Tipps

- **Sentiment Analysis testen**: Schickt zuerst eine neutrale Nachricht — so seht ihr den Output-Aufbau bevor ihr weiter konfiguriert. Manchmal sind technische Probleme negativ :D
- **HTML-Code oder `502` im Chat**: Der Workflow hat länger als etwa 30 Sekunden gebraucht. Unter *Executions* nachsehen: Meist ist er trotzdem durchgelaufen, nur die Antwort kam zu spät. Prompts kürzer halten, Antworten begrenzen.
- **Execute Step**: Jeden Node einzeln einzeln ausführen bevor ihr weiterbaut. So seht ihr sofort ob die Konfiguration stimmt.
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
