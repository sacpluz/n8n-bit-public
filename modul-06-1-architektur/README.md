# Modul 06.1 – Workflows richtig bauen

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-06-1-architektur.json`](modul-06-1-architektur.json) (zum Ausprobieren, läuft ohne Credentials)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

## Die Poststelle

Eine Sachbearbeiterin bekommt morgens einen Stapel Post. Sie bucht nicht blind alles, sondern schaut jeden Brief an und legt ihn in einen von **drei Körben**:

| Korb | Was reinkommt |
|---|---|
| ✅ **Erledigen** | Saubere, neue Rechnung: wird gebucht |
| ❓ **Rückfrage** | Betrag fehlt, Mahnung, Betrag komisch: geht an einen Menschen, mit Grund |
| 🗑 **Weg damit** | Hatten wir schon: wird nur notiert |

Und wenn plötzlich der halbe Stapel komisch ist? Dann legt sie nicht alles in den Rückfrage-Korb, sondern **ruft den Chef an**. Vermutlich stimmt etwas Grundsätzliches nicht.

n8n macht das nicht von allein. Fehlt ein Feld oder kommt eine Mahnung statt einer Rechnung, ist das für n8n **kein Fehler**. Der Workflow läuft grün durch.

> **n8n ist eine Sachbearbeiterin ohne gesunden Menschenverstand. Die Körbe müsst ihr ihr hinstellen.**

## Bevor ihr baut: drei Fragen

1. **Was kommt rein?** Nicht nur die schöne Rechnung. Auch Mahnungen, Fotos, Doppeltes, Leeres.
2. **Was kann daran falsch sein?** Und woran merke ich das?
3. **In welchen Korb kommt es?** Erledigen, Rückfrage, Weg damit, oder alles anhalten.

Aus den Antworten wird eine Tabelle. Jede Zeile wird ein Zweig im Workflow. Beispiel Rechnungseingang:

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

Sechs Dateien kommen rein, so wie sie nach dem Auslesen durch die KI aus Modul 6 aussehen würden:

| Datei | Was ist los? | Korb |
|---|---|---|
| `rechnung-01.pdf` | nichts | Erledigen |
| `rechnung-02.pdf` | Betrag fehlt | Rückfrage |
| `mahnung-01.pdf` | Mahnung statt Rechnung | Rückfrage |
| `rechnung-01-kopie.pdf` | dieselbe Rechnung noch einmal | Weg damit |
| `foto-whiteboard.jpg` | gar kein Beleg | Rückfrage |
| `rechnung-04.png` | 130.900 € statt 1.309 € (Komma falsch gelesen) | Rückfrage |

| Weg | Ergebnis |
|---|---|
| **Ohne Körbe** | 6 grüne Items in der Buchhaltung, 1 davon richtig |
| **Mit Körben** | 1 gebucht, 4 als Rückfrage mit Grund, 1 nur notiert |

```
Trigger → Regeln → Poststapel laden → Post anschauen
  → IF – Zu viele Rückfragen?  ── ja ──→ Stop and Error – Alles anhalten
  → Switch – Welcher Korb?
      Erledigen  → Buchungssatz bauen → Korb Erledigen
      Rückfrage  → Korb Rückfrage
      Weg damit  → Korb Weg damit
```

| Node | Was er tut |
|---|---|
| `Regeln` | Pflichtfelder und Grenzen an einer Stelle. Ändert sich eine Regel, ändert ihr nur diesen Node |
| `Poststapel laden (Testdaten)` | Steht für Modul 6 (Datei holen, KI liest sie aus) |
| `Post anschauen` | Schaut jeden Brief an und schreibt `korb` und `grund` dazu |
| `IF – Zu viele Rückfragen?` | Ist zu viel vom Stapel komisch, wird nichts gebucht |
| `Stop and Error – Alles anhalten` | „Chef anrufen“: lesbare Meldung, der Error Workflow aus Modul 5 springt an |
| `Switch – Welcher Korb?` | Jeder Korb hat einen eigenen Ausgang. Unbekanntes geht auch in den Korb Rückfrage |
| `Korb Rückfrage – An Fachbereich (Platzhalter)` | In echt: Zeile in einer Tabelle „Rückfragen“ und Mail an den Fachbereich, oder *Send and Wait for Response* |
| `Korb Weg damit – Nur notieren (Platzhalter)` | Doppeltes wird nicht nochmal gebucht |

## Drei Regeln zum Mitnehmen

| Regel | Warum |
|---|---|
| **Jeder Ausgang hat einen Korb** | Ein offener false-Zweig ist ein Brief, der still im Papierkorb landet |
| **Einzelnen Brief zurückfragen, komischen Stapel anhalten** | Eine schlechte Rechnung darf nicht die anderen 99 aufhalten. Ist die Hälfte kaputt, lieber alles stoppen |
| **Mit schlechter Post testen** | Nicht nur mit der einen schönen Rechnung. Testdaten mit Fehlern in einen Code-Node oder als Pin Data |

Für **technische** Fehler (API nicht erreichbar, Zugang abgelaufen) gilt Modul 5: Retry on Fail und Error Workflow.

## Selbst ausprobieren

1. `modul-06-1-architektur.json` importieren und *Execute workflow*.
2. `Ohne Körbe – In Buchhaltung schreiben (Platzhalter)` mit den drei `Korb …`-Nodes vergleichen.
3. In `Regeln` den Wert `max_anteil_rueckfrage` von `0.7` auf `0.5` setzen und erneut ausführen: 67 % des Stapels sind Rückfragen, `Stop and Error – Alles anhalten` wird rot.
4. In `Poststapel laden (Testdaten)` einen eigenen schlechten Brief ergänzen und schauen, in welchem Korb er landet.
