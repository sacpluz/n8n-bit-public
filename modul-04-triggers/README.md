# Modul 04 – Triggers

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-04-triggers.json`](modul-04-triggers.json)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

# 🏋️ ZONE 2 – CHALLENGE
## "Wer zuerst alle 5 Trigger zum Feuern bringt, gewinnt!"

### ⚠️ Vor dem Start – einmalig:
Workflow umbenennen: oben links auf den Namen klicken und **VORLAGE** durch euren Vor- und Nachnamen ersetzen, z. B. `Anna Müller – Modul 04 – Triggers`.
Daraus liest jeder Trigger euren Namen fürs Scoreboard. In den Edit-Fields-Nodes nichts eintragen.

### Eure Aufgabe:
Konfiguriert alle 5 Trigger-Nodes und bringt jeden einmal zum Feuern.
Jeder Trigger trägt sich selbst ins Scoreboard ein.

### So löst ihr einen Trigger aus
Mit der Maus über den Trigger-Node fahren und links am Node auf ▶ **Execute workflow** klicken. Dann läuft der Workflow ab diesem Trigger, inklusive Scoreboard.
*Execute step* im geöffneten Node reicht **nicht**: Das führt nur den Trigger selbst aus, das Scoreboard bekommt nichts.
Den Workflow aktivieren müsst ihr nicht.

### Die 5 Trigger:
1. 📝 **Formular** → 3 Felder (Name, Abteilung, Nachricht)
2. 🌐 **Webhook** → GET auf euren eigenen Pfad, im Browser aufrufen
3. ⏱️ **Schedule** → alle 10 Sekunden
4. 💬 **Chat** → beliebige Nachricht
5. 📧 **Gmail** → bei neuer E-Mail an die Trainings-Adresse

### 🏆 Wertung:
Es gewinnt, wer zuerst alle 5 Trigger ausgelöst hat. Jeder Trigger zählt pro Person einmal.

---

### AUFGABE 1 – Formular
📝 Erstelle ein Formular mit 3 Feldern.

Pflichtfelder:

| Field Label | Element Type | Hinweis |
|---|---|---|
| Name | Text | |
| Abteilung | Text | |
| Nachricht | Textarea | |

| Einstellung | Wert |
|---|---|
| Form Title | `Test` (beliebig) |
| Required Field | bei allen drei Feldern an |

Auslösen: ▶ **Execute workflow** am Node, das Formular öffnet sich in einem neuen Tab. Ausfüllen und abschicken.

---

### 🎯 AUFGABE 2 – Webhook
Konfiguriere einen Webhook, den ihr selbst im Browser aufruft.

| Einstellung | Wert |
|---|---|
| HTTP Method | `GET` |
| Path | `briefing-vorname-nachname` mit eurem Namen, klein, ohne Umlaute, z. B. `briefing-anna-mueller` |

Warum ein eigener Pfad? Auf einer n8n-Instanz darf jeder Pfad nur einmal vergeben sein. Mit demselben Pfad würdet ihr euch gegenseitig blockieren.

Auslösen: ▶ **Execute workflow** am Node, n8n wartet jetzt auf einen Aufruf. Im Node oben unter **Webhook URLs** die **Test URL** kopieren und im Browser öffnen.

---

### AUFGABE 3 – Schedule
⏱️ Konfiguriere den Schedule Trigger.

| Einstellung | Wert |
|---|---|
| Trigger Interval | `Seconds` |
| Seconds Between Triggers | `10` |

Auslösen: ▶ **Execute workflow** am Node feuert ihn sofort einmal. Von selbst alle 10 Sekunden liefe er nur in einem aktiven Workflow, das brauchen wir hier nicht.

---

### AUFGABE 4 – Chat
💬 Am Chat Trigger ist nichts einzustellen.

Auslösen: unten im Editor auf **Open chat** klicken und eine beliebige Nachricht schicken. Das startet den Workflow ab dem Chat Trigger.

---

### AUFGABE 5 – Gmail Trigger
📧 Konfiguriere den Gmail Trigger.

| Einstellung | Wert |
|---|---|
| Poll Times | Every Minute |
| Filters → Search | `Trigger_Aufgabe_5` (schon gesetzt) |
| Filters → Sender | deine bridgingIT-Adresse, z. B. `vorname.nachname@bridging-it.de` |

Schicke danach eine Mail an n8n.training.bridgingit@gmail.com mit **`Trigger_Aufgabe_5` im Betreff**. Dann ▶ **Execute workflow** am Node: Er holt die neueste passende Mail sofort, ohne auf die nächste Minute zu warten.
