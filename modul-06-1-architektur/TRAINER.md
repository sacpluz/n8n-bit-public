# Modul 06.1 – Workflows richtig bauen – Erklärungen

Was der Trainer per Bildschirmfreigabe in Teams zeigt. Das Handout zum Nachlesen ist die [README.md](README.md). Reine Demo, keine Aufgabe.

**Dauer:** 10 min. **Vorbereitung:** Workflow `modul-06-1-architektur.json` importiert und einmal ausgeführt, damit die Outputs schon zu sehen sind. Keine Credentials nötig.

---

## Einstieg (1 min)

„Ihr habt gerade in Modul 6 einen Rechnungs-Parser gebaut. Was passiert, wenn morgen echte Post kommt?“

Die Geschichte: Eine Sachbearbeiterin bucht nicht blind jeden Brief. Sie schaut jeden an und legt ihn in einen von drei Körben: **Erledigen, Rückfrage, Weg damit**. Ist der halbe Stapel komisch, ruft sie den Chef an.

Der Satz, der hängen bleiben soll: **n8n ist eine Sachbearbeiterin ohne gesunden Menschenverstand. Die Körbe müsst ihr ihr hinstellen.**

| Schritt | Block | Nodes / Notizen im Workflow |
|---|---|---|
| 1 | **Ohne Körbe** | `Poststapel laden (Testdaten)` → `Ohne Körbe – In Buchhaltung schreiben (Platzhalter)`, Notiz `Sticky – Ohne Körbe` |
| 2 | **Drei Fragen** | Notiz `Sticky – Drei Fragen` |
| 3 | **Mit Körben** | `Regeln`, `Post anschauen`, `Switch – Welcher Korb?`, die drei `Korb …`-Nodes, Notiz `Sticky – Mit Körben` |
| 4 | **Alles anhalten** | `IF – Zu viele Rückfragen?`, `Stop and Error – Alles anhalten`, Notiz `Sticky – Alles anhalten zeigen` |
| 5 | **Drei Regeln** | Notiz `Sticky – Bauregeln` |

---

## 1 · Ohne Körbe (2 min)

`Poststapel laden (Testdaten)` öffnen: sechs Dateien, so wie sie nach dem Auslesen durch die KI aus Modul 6 aussehen würden. Dann `Ohne Körbe – In Buchhaltung schreiben (Platzhalter)` öffnen: alle sechs grün.

**Frage an die Gruppe:** *Wie viele davon dürften wirklich in die Buchhaltung?*
**Antwort:** Eine. Betrag fehlt, Mahnung, Kopie, Whiteboard-Foto, Betrag um Faktor 100 falsch. n8n meldet keinen davon, weil technisch nichts schiefging.

**Grün heißt nur „technisch gelaufen“, nicht „fachlich richtig“.**

## 2 · Drei Fragen (2 min)

Notiz `Sticky – Drei Fragen` zeigen. Wer nur an die schöne Rechnung denkt, baut nur einen Weg. Darum vor dem ersten Node:

1. **Was kommt rein?** Auch Müll, Doppeltes, Leeres.
2. **Was kann daran falsch sein?** Und woran merke ich das?
3. **In welchen Korb kommt es?**

Die Tabelle in der Notiz ist der Bauplan: Jede Zeile wird ein Zweig im Workflow.

## 3 · Mit Körben (3 min)

Den unteren Weg von links nach rechts durchgehen, bei jedem Node den Output zeigen.

| Node | Was zeigen |
|---|---|
| `Regeln` | Pflichtfelder und Grenzen stehen an einer Stelle. Neue Regel = nur diesen Node ändern |
| `Post anschauen` | Jedes Item hat jetzt `korb` und `grund`. Der Code ist kommentiert wie die Sachbearbeiterin denkt: „Fehlt etwas? Ist es eine Rechnung? Ist der Betrag glaubwürdig? Hatten wir die schon?“ |
| `Switch – Welcher Korb?` | Drei Ausgänge, alle angeschlossen. Unbekanntes geht auch in den Korb Rückfrage, nichts verschwindet |
| `Korb Erledigen – …` | Nur `rechnung-01.pdf` |
| `Korb Rückfrage – …` | 4 Items, jedes mit Grund. Node-Notiz: in echt Tabelle plus Mail, oder *Send and Wait for Response* |
| `Korb Weg damit – …` | Die Kopie wird nicht zweimal gebucht |

**Frage an die Gruppe:** *Warum nicht bei jedem Problem einfach Stop and Error?*
**Antwort:** Dann hält eine einzige schlechte Rechnung die anderen 99 auf. Die Sachbearbeiterin legt den einen Brief beiseite und macht weiter.

## 4 · Alles anhalten (1 min)

In `Regeln` den Wert `max_anteil_rueckfrage` von `0.7` auf `0.5` setzen, *Execute workflow*. `Stop and Error – Alles anhalten` wird rot: „Alles angehalten: 67 % des Stapels sind Rückfragen …“. Nichts wird gebucht.

Das ist der Anruf beim Chef: Ist plötzlich die Hälfte komisch, liegt es selten an den Briefen, sondern am Prozess (Prompt geändert, KI liest anders, Lieferant hat ein neues Layout). Mit dem Error Workflow aus Modul 5 erfährt es auch jemand.

Danach den Wert wieder auf `0.7` setzen.

## 5 · Drei Regeln (1 min)

Notiz `Sticky – Bauregeln`:

1. **Jeder Ausgang hat einen Korb.** Ein offener false-Zweig ist ein Brief, der still im Papierkorb landet.
2. **Einzelnen Brief zurückfragen, komischen Stapel anhalten.**
3. **Mit schlechter Post testen.** Wer nur die eine schöne Rechnung testet, testet nichts.

---

## Fallen

- Die Testdaten stehen fest im Code-Node `Poststapel laden (Testdaten)`. In echt kämen sie aus Modul 6. So läuft die Demo ohne Storage, KI und Credentials.
- `Post anschauen` merkt sich Doppeltes nur innerhalb eines Laufs. In echt braucht es eine dauerhafte Liste (Data Table, Sheet, Datenbank), sonst wird dieselbe Rechnung morgen wieder gebucht.
- Der Anteil für „Alles anhalten“ zählt nur Rückfragen, kein Doppeltes. Doppeltes ist harmlos.
- Die Platzhalter-Nodes (`… (Platzhalter)`) tun nichts. Ihre Notizen sagen, was in echt dort stünde.

## Wenn Zeit fehlt (5 min)

Nur Block 1 (ohne Körbe, sechs grüne Items) und Block 3 (dieselben Daten in drei Körben) zeigen. Auf die drei Fragen und Regeln im Handout verweisen.
