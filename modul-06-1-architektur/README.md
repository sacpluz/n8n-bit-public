# Modul 06.1 – Workflows richtig bauen

**Was der Workflow macht:** Sieben ausgelesene Rechnungen kommen rein. Der Workflow sortiert sie in Körbe: buchen, beim Fachbereich nachfragen, verwerfen, oder alles anhalten.

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-06-1-architektur.json`](modul-06-1-architektur.json) (zum Ausprobieren, läuft ohne Credentials)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

## Die Poststelle

![Die Poststelle: Ein Roboter sortiert Post in die Körbe Erledigen, Rückfrage, Weg damit und Technik, an der Wand ein STOP-Telefon](bilder/poststelle.webp)

Eine Sachbearbeiterin bekommt morgens einen Stapel Post. Sie bucht nicht blind alles, sondern schaut jeden Brief an und legt ihn in einen von **drei Körben**:

| Korb | Was reinkommt |
|---|---|
| ✅ **Erledigen** | Saubere, neue Rechnung: wird gebucht |
| ❓ **Rückfrage** | Betrag fehlt, Mahnung, Betrag komisch: geht an einen Menschen, mit Grund |
| 🗑 **Weg damit** | Hatten wir schon: wird nur notiert |

Und wenn plötzlich der halbe Stapel komisch ist? Dann legt sie nicht alles in den Rückfrage-Korb, sondern **ruft den Chef an**. Vermutlich stimmt etwas Grundsätzliches nicht.

n8n macht das nicht von allein. Fehlt ein Feld oder kommt eine Mahnung statt einer Rechnung, ist das für n8n **kein Fehler**. Der Workflow läuft grün durch.

> **n8n ist eine Sachbearbeiterin ohne gesunden Menschenverstand. Die Körbe müsst ihr ihr hinstellen.**

## Bevor ihr baut: sechs Fragen

| # | Frage | Im Beispiel |
|---|---|---|
| 1 | Was ist **ein Vorgang**, und wann ist er **fertig**? | Ein Brief = ein Item. Fertig = gebucht, zurückgefragt oder notiert |
| 2 | Was kommt **alles** rein? | Nicht nur die schöne Rechnung. Auch Mahnungen, Fotos, Doppeltes, Leeres |
| 3 | Was kann **fachlich** falsch sein? Woran merke ich das? | Pflichtfeld leer, keine Rechnung, Betrag zu hoch ➜ Korb Rückfrage |
| 4 | Was passiert, wenn dasselbe **zweimal** kommt? | Schon gebucht ➜ Korb Weg damit |
| 5 | Was kann **technisch** schiefgehen? | Buchhaltung nicht erreichbar ➜ Retry On Fail, dann Korb Technik / Error Workflow (Modul 5) |
| 6 | Woran merke ich, dass **das Ganze** kaputt ist? | Zu viele Rückfragen ➜ alles anhalten |

Aus den Antworten auf 2–4 und 6 wird eine Tabelle. Jede Zeile wird ein Zweig im Workflow und ein Testfall. Beispiel Rechnungseingang:

| Was | Woran merke ich das? | Korb |
|---|---|---|
| Saubere Rechnung | alles da | Erledigen |
| Betrag fehlt | Feld leer | Rückfrage |
| Mahnung statt Rechnung | Dokumenttyp | Rückfrage |
| Foto, kein Beleg | Dokumenttyp, Felder leer | Rückfrage |
| Betrag 130.900 € statt 1.309 € | über Grenze | Rückfrage |
| Schon gebucht | Rechnungsnummer + Lieferant bekannt | Weg damit |
| Der halbe Stapel ist komisch | zu viele Rückfragen | alles anhalten |

Leere Vorlage zum Kopieren:

| Was | Woran merke ich das? | Korb |
|---|---|---|
| | | |

## Der Demo-Workflow

Sieben Dateien kommen rein, so wie sie nach dem Auslesen durch die KI aus Modul 6 aussehen würden:

| Datei | Was ist los? | Korb |
|---|---|---|
| `rechnung-01.pdf` | nichts | Erledigen |
| `rechnung-02.pdf` | Betrag fehlt | Rückfrage |
| `mahnung-01.pdf` | Mahnung statt Rechnung | Rückfrage |
| `rechnung-01-kopie.pdf` | dieselbe Rechnung noch einmal | Weg damit |
| `foto-whiteboard.jpg` | gar kein Beleg | Rückfrage |
| `rechnung-04.png` | 130.900 € statt 1.309 € (Komma falsch gelesen) | Rückfrage |
| `rechnung-05.pdf` | nichts, aber die Buchhaltung antwortet beim Buchen nicht | Technik |

| Weg | Ergebnis |
|---|---|
| **Ohne Körbe** | 7 grüne Items in der Buchhaltung, 2 davon richtig |
| **Mit Körben** | 1 gebucht, 1 später nochmal (Technik), 4 als Rückfrage mit Grund, 1 nur notiert. Jeder Korb sagt pro Brief im Feld `ergebnis`, was los ist |

```
Trigger → Regeln → Poststapel laden → Post anschauen
  → IF – Zu viele Rückfragen?  ── ja ──→ Stop and Error – Alles anhalten
  → Switch – Welcher Korb?
      Erledigen  → Buchungssatz bauen → Buchhaltung – Buchung senden
                                          ├─ ok ──→ Korb Erledigen
                                          └─ Fehler → Korb Technik
      Rückfrage  → Korb Rückfrage
      Weg damit  → Korb Weg damit
```

| Node | Was er tut |
|---|---|
| `Regeln` | Pflichtfelder und Grenzen an einer Stelle. Ändert sich eine Regel, ändert ihr nur diesen Node |
| `Poststapel laden (Testdaten)` | Steht für Modul 6 (Datei holen, KI liest sie aus) |
| `Post anschauen` | Schaut jeden Brief an und schreibt `korb` und `grund` dazu |
| `IF – Zu viele Rückfragen?` | Sind mehr als `max_rueckfragen_prozent` (70 %) des Stapels Rückfragen, wird nichts gebucht |
| `Stop and Error – Alles anhalten` | „Chef anrufen“: lesbare Meldung, der Error Workflow aus Modul 5 springt an |
| `Switch – Welcher Korb?` | Jeder Korb hat einen eigenen Ausgang. Unbekanntes geht auch in den Korb Rückfrage |
| `Buchhaltung – Buchung senden` | Steht für die echte Buchhaltung (Test-URL wie in Modul 5). Retry On Fail 3×, On Error: *Continue (using error output)* |
| `Korb Erledigen – Gebucht` | Nur saubere, neue Rechnungen, die die Buchhaltung angenommen hat |
| `Korb Technik – Später nochmal (Platzhalter)` | Buchhaltung nicht erreichbar: später nochmal senden oder Error Workflow (Modul 5). Nicht an den Fachbereich |
| `Korb Rückfrage – An Fachbereich (Platzhalter)` | In echt: Zeile in einer Tabelle „Rückfragen“ und Mail an den Fachbereich, oder *Send and Wait for Response* |
| `Korb Weg damit – Nur notieren (Platzhalter)` | Doppeltes wird nicht nochmal gebucht |

## Alles anhalten: was heißt 70 %?

`Post anschauen` zählt, wie viel vom Stapel im Korb Rückfrage landet. Im Beispiel sind es 4 von 7 Briefen, also 57 %. In `Regeln` steht `max_rueckfragen_prozent` = `70`:

| Rückfragen | Was passiert |
|---|---|
| bis 70 % | normal weiter, jeder Brief kommt in seinen Korb |
| über 70 % | `Stop and Error – Alles anhalten`, es wird **nichts** gebucht |

Warum? Eine einzelne komische Rechnung ist normal. Ist aber mehr als die Hälfte komisch, liegt es fast nie an den Briefen, sondern am Ablauf davor (KI liest falsch, neues Layout beim Lieferanten). Dann lieber anhalten und nachsehen als 50 Rückfragen mit demselben Grund.

## Fachlich oder technisch?

| | Fachlicher Fehler | Technischer Fehler |
|---|---|---|
| Beispiel | Betrag fehlt, Mahnung | API weg, Zugang abgelaufen |
| Hilft nochmal versuchen? | nein | ja |
| Wohin? | Korb Rückfrage, an einen Menschen | Retry On Fail, dann Korb Technik / Error Workflow (Modul 5) |
| Wird n8n rot? | nein, ihr müsst ihn erkennen | ja |

## Drei Regeln zum Mitnehmen

| Regel | Warum |
|---|---|
| **Jeder Ausgang hat einen Korb** | Ein offener false-Zweig ist ein Brief, der still im Papierkorb landet |
| **Einzelnen Brief zurückfragen, komischen Stapel anhalten** | Eine schlechte Rechnung darf nicht die anderen 99 aufhalten. Ist die Hälfte kaputt, lieber alles stoppen |
| **Mit schlechter Post testen** | Jede Zeile aus der Tabelle ist ein Testfall. Testdaten mit Fehlern in einen Code-Node oder als Pin Data |

## Wie das in der Fachwelt heißt

Die Körbe sind bekannte Muster aus Automatisierung und Systemintegration. Mehr dazu, mit Quellen, in der [TRAINER.md](TRAINER.md#fachlicher-hintergrund).

| Bei uns | Fachbegriff |
|---|---|
| Fachlicher / technischer Fehler | Business Rule Exception / System Exception (UiPath REFramework) |
| `Switch – Welcher Korb?` | Content-Based Router |
| Korb Rückfrage | Invalid Message Channel, Human in the Loop |
| Korb Weg damit | Idempotent Receiver |
| Alles anhalten | Circuit Breaker |
| Mit schlechter Post testen | Testset, Golden Set |

## Selbst ausprobieren

1. `modul-06-1-architektur.json` importieren und *Execute workflow*.
2. `Ohne Körbe – In Buchhaltung schreiben (Platzhalter)` mit den drei `Korb …`-Nodes vergleichen.
3. In `Regeln` den Wert `max_rueckfragen_prozent` von `70` auf `50` setzen und erneut ausführen: 57 % des Stapels sind Rückfragen, `Stop and Error – Alles anhalten` wird rot.
4. In `Regeln` den Wert `buchhaltung_erreichbar` auf `false` setzen und erneut ausführen: Die Rückfragen bleiben grün, `Buchhaltung – Buchung senden` versucht es dreimal und gibt jetzt auch `rechnung-01.pdf` an `Korb Technik – Später nochmal (Platzhalter)`. In den **Settings** des Nodes stehen Retry On Fail und On Error. Danach wieder `true`.
5. In `Poststapel laden (Testdaten)` einen eigenen schlechten Brief ergänzen und schauen, in welchem Korb er landet.
