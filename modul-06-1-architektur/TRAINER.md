# Modul 06.1 – Workflows richtig bauen – Erklärungen

Was der Trainer per Bildschirmfreigabe in Teams zeigt. Das Handout zum Nachlesen ist die [README.md](README.md). Reine Demo, keine Aufgabe.

**Dauer:** 10 min. **Vorbereitung:** Workflow `modul-06-1-architektur.json` importiert, einmal ausgeführt, damit die Outputs schon zu sehen sind. Keine Credentials nötig.

---

## Einstieg (1 min)

„Ihr habt gerade in Modul 6 einen Rechnungs-Parser gebaut. Was passiert, wenn morgen echte Post kommt?“

Die Lehre des Moduls in einem Satz: **Der Workflow läuft immer durch. Die Fehlerfälle müsst ihr selbst planen und abfangen.**

| Schritt | Block | Nodes / Notizen im Workflow |
|---|---|---|
| 1 | **Naiv: läuft immer durch** | `Rechnungen laden (Testdaten)` → `Naiv – In Buchhaltung schreiben (Platzhalter)`, Notiz `Sticky – Naiv` |
| 2 | **Vor dem ersten Node** | Notiz `Sticky – Vor dem Bauen` (SIPOC, Fehlerfall-Tabelle) |
| 3 | **Referenzarchitektur** | `Konfiguration`, `Eingang prüfen`, `IF – Fehlerquote zu hoch?`, `Switch – Status`, `Parkplatz – …`, `Duplikat – …`, `Ausgabe – …`, Notiz `Sticky – Referenzarchitektur` |
| 4 | **Band anhalten** | `Stop and Error – Band anhalten`, Notiz `Sticky – Jidoka zeigen` |
| 5 | **Bauregeln** | Notiz `Sticky – Bauregeln` |

---

## 1 · Naiv: läuft immer durch (2 min)

`Rechnungen laden (Testdaten)` öffnen: sechs Dateien, so wie sie nach der KI-Extraktion aus Modul 6 aussehen würden. Dann `Naiv – In Buchhaltung schreiben (Platzhalter)` öffnen: alle sechs grün.

**Frage an die Gruppe:** *Wie viele davon dürften wirklich in die Buchhaltung?*
**Antwort:** Eine. Betrag fehlt, Mahnung, Duplikat, Whiteboard-Foto, Betrag um Faktor 100 falsch. n8n meldet keinen davon, weil technisch nichts schiefging.

**Der Satz für die Folie:** Grün heißt nur „technisch gelaufen“, nicht „fachlich richtig“.

## 2 · Vor dem ersten Node (2 min)

Notiz `Sticky – Vor dem Bauen` zeigen. Die meisten Fehler im Workflow sind Fehler in der Planung: Man baut den Happy Path und vergisst den Rest.

- **SIPOC**: Wer liefert (Lieferanten, Postfach), was kommt rein (PDF, Scan, Foto, auch Müll), was passiert, was kommt raus (Buchungssatz), wer braucht es (Buchhaltung). Daraus folgen Trigger, Eingangsprüfung und Ausgabe.
- **Keine Verschwendung automatisieren**: Ist ein Schritt heute schon unnötig, wird er automatisiert nur schneller unnötig. Erst den Prozess vereinfachen.
- **Fehlerfall-Tabelle** (Pre-Mortem): Für jeden Schritt fragen „Was kann hier schiefgehen?“ Pro Fall: Woran erkenne ich ihn, wie reagiere ich?

Die vier möglichen Reaktionen:

| Reaktion | Wann | In n8n |
|---|---|---|
| **Stoppen** | Weitermachen richtet Schaden an, oder der Prozess selbst ist kaputt | Stop and Error |
| **Nochmal versuchen** | Kurzer technischer Ausfall | Retry on Fail (Modul 5) |
| **Parken** | Einzelfall, ein Mensch muss entscheiden | eigener Zweig, Tabelle, Mail, *Send and Wait for Response* |
| **Ignorieren und protokollieren** | Harmlos, z. B. Duplikat | eigener Zweig, nur Log |

## 3 · Referenzarchitektur (3 min)

Den unteren Weg von links nach rechts durchgehen, bei jedem Node den Output zeigen.

| Node | Lean-Begriff | Was zeigen |
|---|---|---|
| `Konfiguration` | Standard | Grenzwerte (`betrag_max`, `max_fehlerquote`) und Regeln an einer Stelle. Ändert sich eine Regel, ändert man genau diesen Node |
| `Eingang prüfen` | Poka-Yoke | Jedes Item hat jetzt `status` und `gruende`. Der Fehler wird sichtbar, mit Begründung |
| `IF – Fehlerquote zu hoch?` | Jidoka | Hier noch false (67 % unter 70 %), dazu gleich mehr |
| `Switch – Status` | | Drei Ausgänge, alle angeschlossen. Der Fallback geht auch zum Parkplatz: Ein unbekannter Status verschwindet nicht |
| `Ausgabe – …` | | Nur `rechnung-01.pdf` |
| `Parkplatz – …` | Mensch im Prozess | 4 Items, jedes mit Grund. Node-Notiz: in echt Tabelle plus Mail oder *Send and Wait for Response* |
| `Duplikat – …` | Idempotenz | Die Kopie wird nicht zweimal gebucht. In echt prüft man gegen eine Tabelle der schon verarbeiteten Rechnungen |

**Frage an die Gruppe:** *Warum nicht einfach bei jedem Problem Stop and Error?*
**Antwort:** Dann hält eine einzige schlechte Rechnung die anderen 99 auf. Einzelfälle parken, nur Systemfehler stoppen.

## 4 · Band anhalten (1 min)

In `Konfiguration` den Wert `max_fehlerquote` von `0.7` auf `0.5` setzen, *Execute workflow*. `Stop and Error – Band anhalten` wird rot: „Band angehalten: 67 % der Dateien sind fehlerhaft …“. Nichts wird gebucht, nichts geparkt.

Das ist **Jidoka** aus dem Toyota-Produktionssystem: Wenn auffällig viel schiefgeht, ist vermutlich nicht die einzelne Rechnung kaputt, sondern der Prozess (Prompt geändert, Modell antwortet anders, Lieferant hat neues Layout). Dann lieber anhalten, als 500 Rechnungen auf den Parkplatz zu kippen. Mit dem Error Workflow aus Modul 5 (**Andon**) erfährt es jemand.

Danach den Wert wieder auf `0.7` setzen.

## 5 · Bauregeln (1 min)

Notiz `Sticky – Bauregeln` zeigen, nicht vorlesen. Drei hervorheben:

1. **Jeder Ausgang ist angeschlossen.** Ein offener false-Zweig ist ein stiller Fehler.
2. **Einzelfall parken, Systemfehler stoppen.**
3. **Negativfälle als Testdaten.** Wer nur die eine schöne Rechnung testet, testet nichts.

Die vollständige Checkliste steht im Handout.

---

## Fallen

- Die Testdaten stehen fest im Code-Node `Rechnungen laden (Testdaten)`. In echt kämen sie aus Modul 6 (Blob holen, KI-Extraktion). So läuft die Demo ohne Storage, KI und Credentials.
- `Eingang prüfen` merkt sich Duplikate nur innerhalb eines Laufs. In echt braucht es eine dauerhafte Liste (Data Table, Sheet, Datenbank), sonst wird dieselbe Rechnung morgen wieder gebucht.
- Die Fehlerquote zählt nur `pruefen`, keine Duplikate. Duplikate sind harmlos und sollen das Band nicht anhalten.
- Die Platzhalter-Nodes (`… (Platzhalter)`) tun nichts. Ihre Notizen sagen, was in echt dort stünde.

## Wenn Zeit fehlt (5 min)

Nur Block 1 (naiv, sechs grüne Items) und Block 3 (dieselben Daten sauber verteilt) zeigen. Auf Fehlerfall-Tabelle und Bauregeln im Handout verweisen.
