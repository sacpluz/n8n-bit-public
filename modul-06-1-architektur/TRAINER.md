# Modul 06.1 – Workflows richtig bauen – Erklärungen

Was der Trainer per Bildschirmfreigabe in Teams zeigt, dazu der fachliche Hintergrund. Das Handout zum Nachlesen ist die [README.md](README.md). Reine Demo, keine Aufgabe.

**Dauer:** 13 min. **Vorbereitung:** Workflow `modul-06-1-architektur.json` importiert und einmal ausgeführt, damit die Outputs schon zu sehen sind. Keine Credentials nötig. Den Abschnitt [Fachlicher Hintergrund](#fachlicher-hintergrund) vorher lesen: Er erklärt, woher die sechs Fragen und die Körbe kommen, und beantwortet die typischen Rückfragen von Entwicklern.

---

## Einstieg (1 min)

![Die Poststelle: Ein Roboter sortiert Post in die Körbe Erledigen, Rückfrage, Weg damit und Technik, an der Wand ein STOP-Telefon](bilder/poststelle.webp)

Bild zeigen: links der Poststapel (wie `Poststapel laden (Testdaten)`), in der Mitte n8n, das sortiert, auf dem Tisch die vier Körbe, rechts das STOP-Telefon mit Anzeige (`max_rueckfragen_prozent`).

„Ihr habt gerade in Modul 6 einen Rechnungs-Parser gebaut. Was passiert, wenn morgen echte Post kommt?“

Die Geschichte: Eine Sachbearbeiterin bucht nicht blind jeden Brief. Sie schaut jeden an und legt ihn in einen von drei Körben: **Erledigen, Rückfrage, Weg damit**. Ist der halbe Stapel komisch, ruft sie den Chef an.

Der Satz, der hängen bleiben soll: **n8n ist eine Sachbearbeiterin ohne gesunden Menschenverstand. Die Körbe müsst ihr ihr hinstellen.**

| Schritt | Block | Nodes / Notizen im Workflow |
|---|---|---|
| 1 | **Ohne Körbe** | `Poststapel laden (Testdaten)` → `Ohne Körbe – In Buchhaltung schreiben (Platzhalter)`, Notiz `Sticky – Ohne Körbe` |
| 2 | **Sechs Fragen** | Notizen `Sticky – Sechs Fragen` und `Sticky – Bauplan` |
| 3 | **Mit Körben** | `Regeln`, `Post anschauen`, `Switch – Welcher Korb?`, die vier `Korb …`-Nodes, Notiz `Sticky – Mit Körben` |
| 4 | **Alles anhalten** | `IF – Zu viele Rückfragen?`, `Stop and Error – Alles anhalten`, Notiz `Sticky – Alles anhalten zeigen` |
| 5 | **Fachlich oder technisch?** | `Regeln` (`buchhaltung_erreichbar`), `Buchhaltung – Buchung senden`, `Korb Erledigen – Gebucht`, `Korb Technik – Später nochmal (Platzhalter)`, Notiz `Sticky – Fachlich oder technisch` |
| 6 | **Drei Regeln** | Notiz `Sticky – Bauregeln` |

---

## 1 · Ohne Körbe (2 min)

`Poststapel laden (Testdaten)` öffnen: sieben Dateien, so wie sie nach dem Auslesen durch die KI aus Modul 6 aussehen würden. Dann `Ohne Körbe – In Buchhaltung schreiben (Platzhalter)` öffnen: alle sieben grün.

**Frage an die Gruppe:** *Wie viele davon dürften wirklich in die Buchhaltung?*
**Antwort:** Zwei (`rechnung-01.pdf` und `rechnung-05.pdf`). Betrag fehlt, Mahnung, Kopie, Whiteboard-Foto, Betrag um Faktor 100 falsch. n8n meldet keinen davon, weil technisch nichts schiefging.

**Grün heißt nur „technisch gelaufen“, nicht „fachlich richtig“.**

## 2 · Sechs Fragen (3 min)

Notiz `Sticky – Sechs Fragen` zeigen. Wer nur an die schöne Rechnung denkt, baut nur einen Weg. Darum vor dem ersten Node, in dieser Reihenfolge:

| # | Frage | Fachbegriff | Antwort im Beispiel |
|---|---|---|---|
| 1 | Was ist **ein Vorgang**, und wann ist er **fertig**? | Transaktion, Definition of Done | Ein Brief = ein Item. Fertig = gebucht, zurückgefragt oder notiert. Nie: „irgendwie durchgelaufen“ |
| 2 | Was kommt **alles** rein? | Eingangsklassen, Testset | Rechnungen, aber auch Mahnungen, Fotos, Kopien, Leeres |
| 3 | Was kann **fachlich** falsch sein? Woran merke ich das? | Business Rule Exception | Pflichtfeld leer, falscher Dokumenttyp, Betrag über Grenze ➜ Korb Rückfrage |
| 4 | Was passiert, wenn dasselbe **zweimal** kommt? | Idempotenz | Rechnungsnummer + Lieferant schon gebucht ➜ Korb Weg damit |
| 5 | Was kann **technisch** schiefgehen? | System Exception | Buchhaltung nicht erreichbar ➜ Retry On Fail, dann Korb Technik / Error Workflow (Modul 5) |
| 6 | Woran merke ich, dass **das Ganze** kaputt ist? | Circuit Breaker | Zu viele Rückfragen ➜ alles anhalten |

Warum diese Reihenfolge: Frage 1 legt fest, was ein Item ist. Ohne sie weiß man nicht, wofür die Körbe gelten. Frage 2 liefert die Liste, aus der Frage 3 und 4 die Zweige machen. Frage 5 trennt bewusst, was **nicht** in einen Korb gehört. Frage 6 schaut erst am Ende auf den ganzen Stapel.

Die Tabelle in der Notiz `Sticky – Bauplan` ist der Bauplan: **Jede Zeile wird ein Zweig im Workflow und ein Testfall.**

## 3 · Mit Körben (3 min)

Den unteren Weg von links nach rechts durchgehen, bei jedem Node den Output zeigen.

| Node | Was zeigen |
|---|---|
| `Regeln` | Pflichtfelder und Grenzen stehen an einer Stelle. Neue Regel = nur diesen Node ändern |
| `Post anschauen` | Jedes Item hat jetzt `korb`, `grund` und `rueckfragen_prozent` (57). Der Code ist kommentiert wie die Sachbearbeiterin denkt: „Fehlt etwas? Ist es eine Rechnung? Ist der Betrag glaubwürdig? Hatten wir die schon?“ |
| `Switch – Welcher Korb?` | Drei Ausgänge, alle angeschlossen. Unbekanntes geht auch in den Korb Rückfrage, nichts verschwindet |
| `Buchhaltung – Buchung senden` | Steht für die echte Buchhaltung. Hat zwei Ausgänge: ok und Fehler. Kommt gleich in Block 5 |
| `Korb Erledigen – Gebucht` | Nur `rechnung-01.pdf`, Feld `ergebnis`: „OK, gebucht: …“ |
| `Korb Technik – …` | `rechnung-05.pdf`: in Ordnung, aber die Buchhaltung hat nicht geantwortet. Kommt in Block 5 |
| `Korb Rückfrage – …` | 4 Items, im Feld `ergebnis` steht die Rückfrage im Klartext („Rückfrage an den Fachbereich: "betrag" fehlt“). Node-Notiz: in echt Tabelle plus Mail, oder *Send and Wait for Response* |
| `Korb Weg damit – …` | Die Kopie wird nicht zweimal gebucht: „Nicht gebucht, nur notiert: …“ |

**Frage an die Gruppe:** *Warum nicht bei jedem Problem einfach Stop and Error?*
**Antwort:** Dann hält eine einzige schlechte Rechnung die anderen 99 auf. Die Sachbearbeiterin legt den einen Brief beiseite und macht weiter.

## 4 · Alles anhalten (1 min)

So rechnet der Workflow: `Post anschauen` zählt die Rückfragen, 4 von 7 Briefen = 57 % (Feld `rueckfragen_prozent`). `IF – Zu viele Rückfragen?` vergleicht mit `max_rueckfragen_prozent` aus `Regeln` (70). 57 ist nicht mehr als 70, also läuft alles normal.

Jetzt in `Regeln` den Wert `max_rueckfragen_prozent` von `70` auf `50` setzen, *Execute workflow*. `Stop and Error – Alles anhalten` wird rot: „Alles angehalten: 57 % des Stapels sind Rückfragen, erlaubt sind 50 % …“. Nichts wird gebucht, auch die zwei sauberen Rechnungen nicht.

Das ist der Anruf beim Chef: Ist plötzlich die Hälfte komisch, liegt es selten an den Briefen, sondern am Prozess (Prompt geändert, KI liest anders, Lieferant hat ein neues Layout). Mit dem Error Workflow aus Modul 5 erfährt es auch jemand.

Danach den Wert wieder auf `70` setzen.

## 5 · Fachlich oder technisch? (2 min)

`Buchhaltung – Buchung senden` öffnen: ein HTTP Request, der für die echte Buchhaltung steht (Test-URL wie in Modul 5). Reiter **Settings**: *Retry On Fail* (3 Versuche, 1 s Pause) und *On Error: Continue (using error output)*. Darum hat der Node zwei Ausgänge.

In `Regeln` den Wert `buchhaltung_erreichbar` auf `false` setzen, *Execute workflow*. Die URL gibt es dann nicht:

| Node | Was passiert |
|---|---|
| `Korb Rückfrage – …` | unverändert 4 Items, grün. Fachliche Fehler hängen nicht an der Technik |
| `Buchhaltung – Buchung senden` | versucht es dreimal, dann geht das Item über den roten Ausgang |
| `Korb Technik – Später nochmal (Platzhalter)` | jetzt `rechnung-01.pdf` und `rechnung-05.pdf`. Beide Rechnungen sind in Ordnung, nur die Buchhaltung war weg |
| `Korb Erledigen – Gebucht` | leer |

Danach den Wert wieder auf `true` setzen.

**Frage an die Gruppe:** *Warum geht die Rechnung in den Korb Technik und nicht in den Korb Rückfrage?*
**Antwort:** Der Fachbereich kann nichts tun, die Rechnung ist richtig. In 10 Minuten nochmal senden löst das Problem. Darum ein eigener Korb, und in echt der Error Workflow aus Modul 5.

**Frage an die Gruppe:** *Warum hat die Buchung Retry, der Korb Rückfrage aber nicht?*
**Antwort:** Ein fehlender Betrag ist beim dritten Versuch immer noch nicht da. Nochmal versuchen hilft nur bei technischen Fehlern. Fachliche Fehler muss man erkennen und einem Menschen geben, technische Fehler wiederholen und dann melden.

| | Fachlicher Fehler | Technischer Fehler |
|---|---|---|
| Beispiel | Betrag fehlt, Mahnung | API weg, Zugang abgelaufen |
| Hilft nochmal versuchen? | nein | ja |
| Wohin? | Korb Rückfrage | Retry On Fail, dann Korb Technik / Error Workflow (Modul 5) |
| Wird n8n rot? | nein, ihr müsst ihn erkennen | ja |

## 6 · Drei Regeln (1 min)

Notiz `Sticky – Bauregeln`:

1. **Jeder Ausgang hat einen Korb.** Ein offener false-Zweig ist ein Brief, der still im Papierkorb landet.
2. **Einzelnen Brief zurückfragen, komischen Stapel anhalten.**
3. **Mit schlechter Post testen.** Jede Zeile aus der Tabelle ist ein Testfall. Wer nur die eine schöne Rechnung testet, testet nichts.

---

## Fallen

- Die Testdaten stehen fest im Code-Node `Poststapel laden (Testdaten)`. In echt kämen sie aus Modul 6. So läuft die Demo ohne Storage, KI und Credentials.
- `Post anschauen` merkt sich Doppeltes nur innerhalb eines Laufs. In echt braucht es eine dauerhafte Liste (Data Table, Sheet, Datenbank), sonst wird dieselbe Rechnung morgen wieder gebucht.
- Der Anteil für „Alles anhalten“ zählt nur Rückfragen, kein Doppeltes. Doppeltes ist harmlos.
- Die Platzhalter-Nodes (`… (Platzhalter)`) tun nichts. Ihre Notizen sagen, was in echt dort stünde.
- `Buchhaltung – Buchung senden` ruft eine öffentliche Test-URL auf (wie Modul 5). Ohne Internet landet auch bei `true` alles im Korb Technik.
- `rechnung-05.pdf` hat in den Testdaten das Feld `demo_buchhaltung_antwortet_nicht: true`. Damit schickt `Buchhaltung – Buchung senden` diese eine Buchung an die URL, die es nicht gibt. Das ist nur für die Demo, damit der Korb Technik auch im normalen Lauf etwas zeigt.
- `Korb Erledigen – Gebucht` holt die Rechnungsdaten per `$('Buchungssatz bauen').item` zurück, weil der HTTP Request sie durch seine Antwort ersetzt.
- Wer `buchhaltung_erreichbar` auf `false` stehen lässt, wundert sich beim nächsten Lauf über einen leeren Korb Erledigen.

## Wenn Zeit fehlt (5 min)

Nur Block 1 (ohne Körbe, sieben grüne Items) und Block 3 (dieselben Daten in drei Körben) zeigen. Auf die sechs Fragen und die Regeln im Handout verweisen.

---

## Fachlicher Hintergrund

Die Körbe und die sechs Fragen sind keine Erfindung für den Workshop. Sie fassen zusammen, was es in der Automatisierung (RPA), in der Systemintegration und im Betrieb seit Jahren als Muster gibt. Wer aus der Entwicklung kommt, kennt die Begriffe. Für alle anderen reicht das Bild mit den Körben.

### Fachlicher und technischer Fehler (RPA, UiPath REFramework)

Das Robotic Enterprise Framework von UiPath ist die verbreitetste Vorlage für Automatisierungen in Unternehmen. Es verarbeitet Arbeit als einzelne **Transaktionen** (bei uns: ein Brief = ein Item) und kennt genau zwei Arten von Fehlern:

| REFramework | Bedeutung | Was passiert | Bei uns |
|---|---|---|---|
| **Business Rule Exception** | Die Daten verletzen eine fachliche Regel | Kein neuer Versuch. Der Vorgang wird mit Grund abgelegt, ein Mensch kümmert sich. Die nächste Transaktion läuft weiter | Korb Rückfrage, Feld `grund` |
| **System Exception** (im Orchestrator: *Application Exception*) | Technik versagt: Anwendung hängt, Datei fehlt, Netz weg | Neuer Versuch nach Einstellung, danach Fehlerstatus und Meldung | Retry On Fail, Error Workflow (Modul 5) |
| **Successful** | Alles erledigt | | Korb Erledigen |

Im Workflow sind beide Wege nebeneinander: `buchhaltung_erreichbar` = `false` erzeugt eine System Exception (Korb Technik), die Briefe mit Mängeln sind Business Exceptions (Korb Rückfrage).

Der UiPath Orchestrator wiederholt Transaktionen mit Business Exception standardmäßig **nicht**, weil ein neuer Versuch an den Daten nichts ändert. Genau das ist der Kern von Frage 3 und 5: Wer beide Fehlerarten gleich behandelt, wiederholt entweder sinnlos fachliche Fehler oder legt technische Fehler einem Menschen hin, die sich nach 30 Sekunden von selbst erledigt hätten.

In n8n gibt es diese Trennung nicht eingebaut. Technische Fehler werden rot und laufen in Retry On Fail und Error Workflow. Fachliche Fehler laufen grün durch, bis jemand sie mit IF, Switch oder Code erkennt. Darum Block 1: grün ist nicht richtig.

### Die Körbe als Integrationsmuster (Enterprise Integration Patterns)

Hohpe und Woolf haben 2003 in *Enterprise Integration Patterns* die Grundmuster für Systemintegration beschrieben. Viele n8n-Nodes setzen davon eines um, auch wenn sie anders heißen:

| Muster | Was es löst | Bei uns |
|---|---|---|
| **Content-Based Router** | Eine Nachricht nach ihrem Inhalt auf genau einen Weg schicken | `Switch – Welcher Korb?` |
| **Invalid Message Channel** | Nachrichten, die der Empfänger nicht sinnvoll verarbeiten kann, gesondert ablegen statt verwerfen, damit jemand sie prüft | Korb Rückfrage |
| **Idempotent Receiver** | Dieselbe Nachricht darf mehrfach ankommen, wirkt aber nur einmal | Korb Weg damit (Schlüssel Lieferant + Rechnungsnummer) |
| **Dead Letter Channel** | Nachrichten, die das System technisch nicht zustellen konnte | Korb Technik, was nach allen Retries noch scheitert. In echt: Error Workflow |

Regel 1 („Jeder Ausgang hat einen Korb“) ist die Kurzform davon: Eine Nachricht verschwindet nie still, sie landet immer in einem benannten Kanal.

### Alles anhalten (Circuit Breaker)

Der Circuit Breaker („Sicherung“) stammt aus Michael Nygards *Release It!* und wurde durch Martin Fowler bekannt. Ursprünglich schützt er vor einem ausgefallenen Fremdsystem: Schlagen zu viele Aufrufe fehl, werden keine weiteren mehr geschickt, bis jemand nachsieht oder eine Wartezeit abgelaufen ist.

`IF – Zu viele Rückfragen?` überträgt die Idee auf fachliche Fehler: Ist der Anteil der Rückfragen über der Schwelle, liegt der Fehler fast nie in den einzelnen Briefen, sondern im Prozess davor (Prompt geändert, KI-Modell gewechselt, neues Layout beim Lieferanten). Dann ist es besser, nichts zu buchen und laut zu melden, als 50 Rückfragen zu erzeugen, die alle denselben Grund haben. Die Schwelle (`max_rueckfragen_prozent`) ist eine fachliche Entscheidung und gehört deshalb in `Regeln`.

### Ein Mensch entscheidet (Human in the Loop)

Der Korb Rückfrage ist ein *Human in the Loop*: Die Automatisierung erledigt die klaren Fälle, unklare gehen mit Begründung an einen Menschen. Bei Daten aus einer KI (Modul 6, 8) ist das besonders wichtig, weil die KI auch dann eine Antwort liefert, wenn sie falsch gelesen hat (130.900 € statt 1.309 €). In n8n: Zeile in einer Tabelle plus Mail, oder der Node *Send and Wait for Response*, der den Workflow anhält, bis jemand per Klick entscheidet.

Zum Rückfrage-Korb gehört immer eine **zuständige Person**. Ein Korb, in den niemand schaut, ist nur ein langsamer Papierkorb.

### Mit schlechter Post testen (Testset)

Aus Frage 2 entsteht eine Liste aller Eingangsarten. Diese Liste ist zugleich das **Testset**: ein fester Satz bekannter Fälle, darunter alle schwierigen, der nach jeder Änderung durchläuft. Bei KI-Workflows heißt das oft *Golden Set*. In n8n: Testdaten in einem Code-Node (wie `Poststapel laden (Testdaten)`) oder als Pin Data. Wer nur mit dem einen schönen Beispiel testet, sieht die Hälfte der Zweige nie laufen.

### Checkliste für den Livebetrieb

In der n8n-Community kursiert eine Prüfliste für Workflows, die live gehen. Sie passt gut zu dem, was im Workshop vorkommt:

| Punkt | Frage | Im Workshop |
|---|---|---|
| Idempotenz | Was passiert bei doppelten Eingängen? | Modul 6.1, Korb Weg damit |
| Wiederholung | Welche Fehler werden wie oft wiederholt? | Modul 5, Retry On Fail |
| Protokoll | Kann man später nachvollziehen, was mit einem Vorgang passiert ist? | Feld `grund`, Executions |
| Geheimnisse | Stehen Schlüssel nur in Credentials? | Modul 0 |
| Fehlerablage | Wohin geht, was nicht klappt, und wer schaut hinein? | Korb Rückfrage, Error Workflow |
| Überwachung | Erfährt jemand, wenn der Workflow ausfällt oder auffällig wird? | Modul 5, Alles anhalten |

### Quellen

- UiPath: [Business Exception vs. Application Exception](https://docs.uipath.com/orchestrator/standalone/2023.4/user-guide/business-exception-vs-application-exception)
- Enterprise Integration Patterns: [Content-Based Router](https://www.enterpriseintegrationpatterns.com/patterns/messaging/ContentBasedRouter.html), [Invalid Message Channel](https://www.enterpriseintegrationpatterns.com/patterns/messaging/InvalidMessageChannel.html), [Idempotent Receiver](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html), [Dead Letter Channel](https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html)
- Martin Fowler: [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
- n8n Community: [The 6-dimension production-readiness checklist](https://community.n8n.io/t/the-6-dimension-production-readiness-checklist-ive-been-using-on-every-n8n-workflow-review/296612)
- n8n Docs: [Error handling](https://docs.n8n.io/flow-logic/error-handling/)
