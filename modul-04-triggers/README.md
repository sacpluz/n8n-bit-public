# Modul 04 – Triggers

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-04-triggers.json`](modul-04-triggers.json)

**Erklärungen zum Modul** (was der Trainer am Beamer zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

# 🏋️ ZONE 2 – CHALLENGE
## "Wer zuerst alle 5 Trigger zum Feuern bringt, gewinnt!"

### ⚠️ Vor dem Start – einmalig:
Workflow umbenennen: oben links auf den Namen klicken und **VORLAGE** durch euren Vor- und Nachnamen ersetzen, z. B. `Anna Müller – Modul 04 – Triggers`.
Daraus liest jeder Trigger euren Namen fürs Scoreboard. In den Edit-Fields-Nodes nichts eintragen.

### Eure Aufgabe:
Konfiguriert alle 5 Trigger-Nodes und bringt jeden einmal zum Feuern.
Jeder Trigger trägt sich selbst ins Scoreboard ein.

### Die 5 Trigger:
1. 📝 **Formular** → 3 Felder (Name, Abteilung, Nachricht)
2. 🌐 **Webhook** → POST auf `challenge-webhook`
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

Auslösen: Node öffnen → **Execute step** → das Formular öffnet sich mit der Test-URL, ausfüllen und abschicken.

---

### 🎯 AUFGABE 2 – Webhook
Konfiguriere einen Webhook der auf POST-Anfragen reagiert.

| Einstellung | Wert |
|---|---|
| HTTP Method | `POST` |
| Path | `challenge-webhook` |

Der Facilitator-Workflow schickt alle 10 sekunden etwas gegen diesen Webook. Der Faciliator-Workflow wird vom Workshop-Moderator gesteuert. Kein To Do für dich.

---

### AUFGABE 3 – Schedule
⏱️ Konfiguriere den Schedule Trigger.

| Einstellung | Wert |
|---|---|
| Trigger Interval | `Seconds` |
| Seconds Between Triggers | `10` |

Auslösen: **Execute step** am Node feuert ihn sofort einmal. Von selbst alle 10 Sekunden läuft er nur, wenn der Workflow aktiv ist (*Publish* bzw. Schalter oben rechts).

⚠️ Danach den Workflow wieder deaktivieren, sonst schreibt er alle 10 Sekunden ins Scoreboard.

---

### AUFGABE 4 – Chat
💬 Am Chat Trigger ist nichts einzustellen.

Auslösen: unten im Editor auf **Open chat** klicken und eine beliebige Nachricht schicken.

---

### AUFGABE 5 – Gmail Trigger
📧 Konfiguriere den Gmail Trigger.

| Einstellung | Wert |
|---|---|
| Poll Times | Every Minute |
| Filters → Search | `Trigger_Aufgabe_5` (schon gesetzt) |
| Filters → Sender | deine bridgingIT-Adresse, z. B. `vorname.nachname@bridging-it.de` |

Schicke danach eine Mail an n8n.training.bridgingit@gmail.com mit **`Trigger_Aufgabe_5` im Betreff**. Dann am Node **Execute step**: Er holt die neueste passende Mail sofort, ohne auf die nächste Minute zu warten.

