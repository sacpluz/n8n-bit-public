# Modul 04 – Triggers

**Was der Workflow macht:** Keine Daten, nur Starts: Ihr startet denselben Workflow auf drei Wegen (Webhook im Browser, Zeitplan, Chat-Nachricht). Jeder Start trägt euch ins Scoreboard ein.

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-04-triggers.json`](modul-04-triggers.json)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

![Ein Haus mit vier Eingängen, die alle zum selben Schreibtisch führen: Zeit (Wecker), Manuell (Knopf), Push (Brief, Formular und Chat werden eingeworfen) und Polling (der Roboter schaut selbst im Briefkasten nach)](bilder/vier-eingaenge.webp)

---

# 🏋️ ZONE 2 – CHALLENGE
## "Wer zuerst alle 3 Trigger zum Feuern bringt, gewinnt!"

### ⚠️ Vor dem Start – einmalig:
Workflow umbenennen: oben links auf den Namen klicken und **VORLAGE** durch euren Vor- und Nachnamen ersetzen, z. B. `Anna Müller – Modul 04 – Triggers`.
Daraus liest jeder Trigger euren Namen fürs Scoreboard. In den Edit-Fields-Nodes nichts eintragen.

### Eure Aufgabe:
Konfiguriert die 3 Trigger-Nodes und bringt jeden einmal zum Feuern.
Jeder Trigger trägt sich selbst ins Scoreboard ein.

### So löst ihr einen Trigger aus
Mit der Maus über den Trigger-Node fahren und links am Node auf ▶ **Execute workflow** klicken. Dann läuft der Workflow ab diesem Trigger, inklusive Scoreboard.
*Execute step* im geöffneten Node reicht **nicht**: Das führt nur den Trigger selbst aus, das Scoreboard bekommt nichts.
Den Workflow aktivieren müsst ihr nicht.

### Die 3 Trigger:
1. 🌐 **Webhook** → GET auf euren eigenen Pfad, im Browser aufrufen
2. ⏱️ **Schedule** → alle 10 Sekunden
3. 💬 **Chat** → beliebige Nachricht

### 🏆 Wertung:
Es gewinnt, wer zuerst alle 3 Trigger ausgelöst hat. Jeder Trigger zählt pro Person einmal.

---

### 🎯 AUFGABE 1 – Webhook
Konfiguriert einen Webhook, den ihr selbst im Browser aufruft.

| Einstellung | Wert |
|---|---|
| HTTP Method | `GET` |
| Path | `briefing-vorname-nachname` mit eurem Namen, klein, ohne Umlaute, z. B. `briefing-anna-mueller` |

Warum ein eigener Pfad? Auf einer n8n-Instanz darf jeder Pfad nur einmal vergeben sein. Mit demselben Pfad würdet ihr euch gegenseitig blockieren.

**Auslösen, genau in dieser Reihenfolge:**

1. Node öffnen. Ganz oben unter **Webhook URLs** ist **Test URL** gewählt. Die Adresse kopieren, sie enthält `/webhook-test/`.
2. Node schließen und auf der Arbeitsfläche anklicken, damit er ausgewählt ist.
3. ▶ **Execute workflow** klicken. Der Node zeigt jetzt, dass er wartet.
4. Die kopierte Adresse aus der Zwischenablage in einem neuen Browser-Tab öffnen.

Im Browser steht `{"message":"Workflow was started"}`, im Editor laufen `Edit Fields Webhook` und das Scoreboard grün durch.

Wichtig: n8n wartet nach dem Klick nur **2 Minuten** und nimmt **genau einen** Aufruf an. Danach antwortet die Adresse mit einer Fehlermeldung. Dann einfach wieder bei Schritt 3 anfangen, die Adresse bleibt dieselbe.

---

### AUFGABE 2 – Schedule
⏱️ Konfiguriert den Schedule Trigger.

| Einstellung | Wert |
|---|---|
| Trigger Interval | `Seconds` |
| Seconds Between Triggers | `10` |

Auslösen: ▶ **Execute workflow** am Node feuert ihn sofort einmal. Von selbst alle 10 Sekunden liefe er nur in einem aktiven Workflow, das brauchen wir hier nicht.

---

### AUFGABE 3 – Chat
💬 Am Chat Trigger ist nichts einzustellen.

Auslösen: unten im Editor auf **Open chat** klicken und eine beliebige Nachricht schicken. Das startet den Workflow ab dem Chat Trigger.

---

## Wenn es nicht klappt

| Was ihr seht | Woran es liegt | Was hilft |
|---|---|---|
| Browser: `This webhook is not registered for GET requests. Did you mean to make a POST request?` | HTTP Method steht noch auf `POST` | In Aufgabe 1 auf `GET` stellen, dann wieder ▶ *Execute workflow* |
| Browser: `The requested webhook "…" is not registered.` mit dem Hinweis, erst *Execute workflow* zu klicken | n8n wartet gerade nicht: nicht geklickt, länger als 2 Minuten her oder schon einmal aufgerufen | ▶ *Execute workflow* am Webhook-Node klicken, dann sofort die Test URL öffnen |
| Browser: Fehler, obwohl ihr gerade geklickt habt, und die Adresse enthält `/webhook/` ohne `-test` | Production URL statt Test URL kopiert | Oben im Node auf **Test URL** umschalten und diese Adresse nehmen |
| Editor: Meldung, der Pfad sei schon vergeben | Jemand anderes nutzt denselben Pfad | Euren vollen Namen in den Pfad schreiben |
| Workflow läuft, aber kein Eintrag im Scoreboard | Mit *Execute step* im Node ausgelöst, oder Workflow heißt noch `VORLAGE …` | ▶ *Execute workflow* am Node auf der Arbeitsfläche nehmen, Workflow umbenennen |
