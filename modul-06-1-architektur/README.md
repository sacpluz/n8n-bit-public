# Modul 06.1 – Workflows richtig bauen

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-06-1-architektur.json`](modul-06-1-architektur.json) (zum Nachbauen und Ausprobieren, läuft ohne Credentials)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

## Worum es geht

Ein n8n-Workflow läuft fast immer durch. Fehlt ein Feld, kommt eine Mahnung statt einer Rechnung oder dieselbe Rechnung zweimal, ist das für n8n **kein Fehler**. Alles bleibt grün, und der Fehler landet beim Kunden oder in der Buchhaltung.

> **Grün heißt nur „technisch gelaufen“, nicht „fachlich richtig“.**

Modul 5 hat gezeigt, wie ihr Fehler abfangt. Hier geht es um die Frage davor: **Welche Fehlerfälle gibt es überhaupt, und wie baut ihr den Workflow so, dass jeder davon einen Weg hat?**

## Der Demo-Workflow

Sechs Dateien kommen rein, so wie sie nach der KI-Extraktion aus Modul 6 aussehen würden. Nur eine davon ist eine saubere, neue Rechnung.

| Datei | Problem |
|---|---|
| `rechnung-01.pdf` | keins |
| `rechnung-02.pdf` | Betrag fehlt |
| `mahnung-01.pdf` | Mahnung statt Rechnung |
| `rechnung-01-kopie.pdf` | dieselbe Rechnung noch einmal |
| `foto-whiteboard.jpg` | gar kein Beleg |
| `rechnung-04.png` | Betrag 130.900 € statt 1.309 € (Komma falsch gelesen) |

| Weg | Ergebnis |
|---|---|
| **Naiv** (alles durchreichen) | 6 grüne Items in der Buchhaltung, 1 davon richtig |
| **Mit Architektur** | 1 in der Buchhaltung, 4 auf dem Parkplatz mit Grund, 1 Duplikat übersprungen |

## Vor dem ersten Node: vom Prozess her denken

Werkzeuge aus Lean Management und Prozessanalyse, die beim Bauen helfen:

| Werkzeug | Frage | In n8n |
|---|---|---|
| **SIPOC** | Wer liefert was, was passiert damit, wer braucht das Ergebnis? | Trigger, Eingangsdaten, Ausgabe und Empfänger stehen fest, bevor ihr baut |
| **Muda** (Verschwendung) | Braucht es den Schritt überhaupt? | Erst den Prozess vereinfachen, dann automatisieren. Sonst ist der Unsinn danach nur schneller |
| **Pre-Mortem / FMEA light** | Was kann bei jedem Schritt schiefgehen? | Die Fehlerfall-Tabelle (unten) |
| **Poka-Yoke** (Fehler unmöglich machen) | Wie erkenne ich schlechte Daten am Eingang? | Prüf-Node direkt nach dem Laden: Pflichtfelder, Typ, Plausibilität, Duplikat |
| **Jidoka** (Band anhalten) | Wann ist nicht die Rechnung kaputt, sondern der Prozess? | Fehlerquote zu hoch → Stop and Error, nichts wird verarbeitet |
| **Andon** (Signal geben) | Wer erfährt davon? | Error Workflow aus Modul 5, Meldung an den Fachbereich |

### Fehlerfall-Tabelle

Für jeden Schritt: Was kann schiefgehen, woran erkenne ich es, wie reagiert der Workflow? Beispiel Rechnungseingang:

| Fall | Erkennen | Reaktion |
|---|---|---|
| Betrag fehlt | Pflichtfeld leer | Parkplatz (manuelle Prüfung) |
| Mahnung statt Rechnung | Dokumenttyp | Parkplatz |
| Rechnung doppelt geschickt | Rechnungsnummer + Lieferant schon verarbeitet | überspringen, protokollieren |
| Kein Beleg | Typ und Felder leer | Parkplatz |
| Betrag absurd | über Grenzwert | Parkplatz |
| Extraktion insgesamt kaputt | Fehlerquote über Grenzwert | Band anhalten (Stop and Error) |
| API nicht erreichbar | Fehler im Node | Retry on Fail, danach Error Workflow |

Es gibt vier Reaktionen: **stoppen**, **nochmal versuchen**, **parken** (Mensch entscheidet), **ignorieren und protokollieren**. Jeder Fall bekommt genau eine davon.

Leere Vorlage zum Kopieren:

| Schritt | Fall | Erkennen | Reaktion |
|---|---|---|---|
| | | | |

## Referenzarchitektur

```
Trigger → Konfiguration → Daten holen → Eingang prüfen
  → IF – Fehlerquote zu hoch?  ── ja ──→ Stop and Error (Band anhalten)
  → Switch – Status
      OK        → Verarbeiten → Ausgabe
      Prüfen    → Parkplatz (Mensch entscheidet)
      Duplikat  → überspringen, protokollieren
Global: Error Workflow (Modul 5) für technische Fehler
```

| Node im Workflow | Lean | Was er tut |
|---|---|---|
| `Konfiguration` | Standard | Grenzwerte und Regeln an einer Stelle, nicht in Expressions verstreut |
| `Rechnungen laden (Testdaten)` | | Steht für Modul 6 (Blob holen, KI-Extraktion) |
| `Eingang prüfen` | Poka-Yoke | Gibt jedem Item `status` (`ok`, `pruefen`, `duplikat`) und `gruende` |
| `IF – Fehlerquote zu hoch?` | Jidoka | Hält den ganzen Lauf an, wenn zu viele Items kaputt sind |
| `Stop and Error – Band anhalten` | Jidoka | Lesbare Meldung, der Error Workflow springt an |
| `Switch – Status` | | Jeder Status hat einen eigenen Ausgang, der Fallback geht auch zum Parkplatz |
| `Parkplatz – Zur manuellen Prüfung (Platzhalter)` | Mensch im Prozess | In echt: Zeile in einer Tabelle „Zur Prüfung“ und Mail an den Fachbereich, oder *Send and Wait for Response* |
| `Duplikat – Überspringen (Platzhalter)` | Idempotenz | Doppelte Läufe richten keinen Schaden an |

## Bauregeln (Checkliste)

| Regel | Warum |
|---|---|
| Ein Workflow, eine Aufgabe. Wiederkehrende Teile als Sub-Workflow (*Execute Workflow*) | Klein, testbar, wiederverwendbar |
| Jeder Ausgang ist angeschlossen | Ein offener false-Zweig ist ein stiller Fehler |
| Einzelfall parken, Systemfehler stoppen | Eine schlechte Rechnung hält nicht die anderen 99 auf. Ist die Hälfte kaputt, lieber anhalten |
| Doppelte Läufe vertragen | Vor dem Schreiben prüfen, ob es den Datensatz schon gibt |
| Auch das Ergebnis prüfen | Hat die API wirklich gebucht, stimmt die Summe? |
| Konfiguration vorne | Grenzwert ändern, ohne fünf Expressions zu suchen |
| Sprechende Node-Namen | `IF – Fehlerquote zu hoch?` statt `If1`. Im Execution Log sofort lesbar |
| Negativfälle als Testdaten | Nicht nur die eine schöne Rechnung testen. Pin Data oder ein Code-Node wie hier |
| Error Workflow setzen, bevor der Workflow aktiv geht | Sonst steht er still, und niemand merkt es |

## Selbst ausprobieren

1. `modul-06-1-architektur.json` importieren und *Execute workflow*.
2. Output von `Naiv – In Buchhaltung schreiben (Platzhalter)` mit `Ausgabe – …`, `Parkplatz – …` und `Duplikat – …` vergleichen.
3. In `Konfiguration` den Wert `max_fehlerquote` von `0.7` auf `0.5` setzen und erneut ausführen: Die Fehlerquote liegt bei 67 %, `Stop and Error – Band anhalten` wird rot.
4. In `Rechnungen laden (Testdaten)` eine eigene schlechte Rechnung ergänzen und schauen, wo sie landet.
