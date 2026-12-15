# Modul 06 – Files

**Was der Workflow macht:** Rechnungen (PDF oder Bild) liegen im Azure-Speicher. Der Workflow holt jede Datei, lässt die KI die Rechnungsdaten auslesen und speichert sie als JSON-Datei in eurem Ordner.

![Aus einem blauen Cloud-Schrank kommen PDF, Bild und Scan aufs Band, der Scan wird an einer roten Schranke gestoppt, eine KI-Kamera liest, der Roboter legt ein JSON-Blatt in den zweiten Schrank](bilder/rechnungen-lesen.webp)

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-06-files.json`](modul-06-files.json)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

# Files – Rechnungs-Automatisierung Challenge
## Automatischer Rechnungs-Parser

**Dauer:** 25 Min | **Einzelarbeit** | **Aufgaben:** 0 bis 08

---

## 🎯 Szenario

Täglich landen Rechnungen in einem Azure Blob Storage, als digitales PDF, als Scan-PDF oder als Bild (PNG/JPG). Baut einen Workflow, der jede Datei holt, per KI die Daten extrahiert und das Ergebnis als JSON-Datei in euren eigenen Ordner im Export-Container schreibt.

**Besonderheit:** Der Workflow erkennt automatisch, ob es ein digitales PDF, ein Scan oder ein Bild ist, und wählt den passenden Weg. Scan-PDFs (kein extrahierbarer Text) werden mit einer klaren Fehlermeldung gestoppt.

| Container | Inhalt |
|---|---|
| `n8n-workshop-ingest` | die Testrechnungen (Eingang) |
| `n8n-workshop-export` | eure Ergebnisse, pro Person ein Ordner `<vorname-nachname>/` |

Die Anmeldung am Storage läuft über die Managed Identity der n8n-Instanz. Ihr braucht keine Credential.

## Test-Dateien

Im Container `n8n-workshop-ingest` liegen zwei Dateien mit derselben Rechnung, einmal als PDF und einmal als Bild:

| Datei | Art | Erwartet |
|---|---|---|
| [`beispielrechnung-digital-01.pdf`](rechnungen/beispielrechnung-digital-01.pdf) | Digitales PDF | Information Extractor |
| [`beispielrechnung-digital-02.png`](rechnungen/beispielrechnung-digital-02.png) | Bild | Bild analysieren |

Klickt beide einmal an: So seht ihr, welche Felder auf der Rechnung stehen, die ihr in Aufgabe 06a und 06c herausholt.

Ein Scan-PDF liegt gerade nicht im Container. Der Scan-Zweig (Aufgabe 05 false und 06b) gehört trotzdem dazu: Kommt später ein Scan dazu, darf der Workflow nicht abbrechen.

---

## Die komplette Pipeline

```
Schedule Trigger                                   (fertig)
→ AUFGABE 0  Namen eintragen
→ MI-Token holen → Blobs auflisten → Namen parsen  (fertig)
→ AUFGABE 01 Loop Over Items (Batch 1)
  → AUFGABE 02 HTTP Request: Blob herunterladen (Response Format: File)
  → AUFGABE 03 Switch: PDF oder Bild?
      PDF  → AUFGABE 04 Extract from File
             → AUFGABE 05 IF: Digital oder Scan? (text.length >= 50)
                 true  → AUFGABE 06a Information Extractor → 07
                 false → AUFGABE 06b Stop and Error → zurück zum Loop
      Bild → AUFGABE 06c Bild analysieren → Code: JSON parsen (fertig) → 07
  → AUFGABE 07 Edit Fields
  → AUFGABE 08 HTTP Request: Ergebnis hochladen (PUT)
  → Ergebnis merken (fertig) → zurück zum Loop
Loop fertig → Ergebnis prüfen → Scoreboard        (fertig)
```

Alle Nodes sind schon verbunden. Ihr füllt nur die Einstellungen aus.

---

## Aufgaben

### 0 · SET – Namen eintragen

| Name | Typ | Wert |
|---|---|---|
| `name` | String | euer Name, z. B. `Vorname Nachname` |

Daraus entsteht euer Ordner im Export (`vorname-nachname/`) und der Eintrag im Scoreboard.

Die drei Nodes danach (**MI-Token (Storage) holen**, **Blobs auflisten (Ingest)**, **Blob-Namen parsen**) sind fertig. Kontrolle nach *Execute step* an `Blob-Namen parsen`: 2 Items mit dem Feld `Name`.

---

### 01 · LOOP OVER ITEMS – nacheinander verarbeiten

| Einstellung | Wert |
|---|---|
| Batch Size | `1` |

Ausgang *loop* geht in Aufgabe 02, Ausgang *done* in `Ergebnis prüfen`. Beides ist schon verbunden.

---

### 02 · HTTP REQUEST – Blob herunterladen

URL und Header (`x-ms-version`, `Authorization`) sind schon eingetragen.

| Einstellung | Wert |
|---|---|
| Options → Response → Response Format | `File` |
| Options → Response → Put Output in Field | `data` |

Kontrolle: Im Output gibt es den Reiter **Binary** mit dem Feld `data`.

---

### 03 · SWITCH – PDF oder Bild?

Nach dem Download ist `$json` leer, die Datei steckt im Binary. Den Dateityp holen die Regeln deshalb aus dem Dateinamen. Regel 1 (`PDF`) ist fertig, bei Regel 2 (`Bild`) fehlt nur der Vergleichswert:

| Einstellung | Wert |
|---|---|
| Routing Rule 2 → Wert rechts (neben `matches regex`) | `^(png\|jpe?g)$` |

Ausgang *PDF* geht in Aufgabe 04, Ausgang *Bild* in Aufgabe 06c.

---

### 04 · EXTRACT FROM FILE – Text aus dem PDF

| Einstellung | Wert |
|---|---|
| Operation | `Extract From PDF` |
| Input Binary Field | `data` |
| Options → Keep Source | `Both` |

Kontrolle: `$json.text` enthält den Rechnungstext. Beim Scan bleibt `text` leer, ohne Fehler.

---

### 05 · IF – Digital oder Scan?

Links steht schon die Textlänge (`{{ $json.text.trim().length }}`). Ihr stellt den Vergleich ein:

| Einstellung | Wert |
|---|---|
| Operator | `Number` → `is greater than or equal to` |
| Wert rechts | `50` |

Ausgang *true* geht in 06a, *false* in 06b.

---

### 06a · INFORMATION EXTRACTOR – Felder aus dem Text *(digitale PDFs)*

Text, Chat Model und 8 Attribute sind schon eingetragen. Es fehlen die zwei Felder, die das Scoreboard prüft. Unter **Attributes** → *Add Attribute*:

| Name | Type | Description |
|---|---|---|
| `rechnungsnummer` | String | `Die Rechnungsnummer` |
| `betrag_brutto` | Number | `Gesamtbetrag inkl. MwSt` |

---

### 06b · STOP AND ERROR – Scan-PDF abfangen *(false-Zweig)*

Die Fehlermeldung steht schon. Ihr stellt ein, dass der Fehler den Workflow nicht abbricht:

| Einstellung | Wert |
|---|---|
| Settings → On Error | `Continue (using regular output)` |

Warum? Ohne diese Einstellung bricht der ganze Workflow beim Scan ab. So läuft der Fehler als normales Item zurück in den Loop (schon verbunden), und der Loop macht mit der nächsten Datei weiter.

---

### 06c · BASIC LLM CHAIN – Bild analysieren *(Bild-Zweig)*

Prompt und Chat Model sind schon eingetragen. Der Prompt ist aber nur Text: Ohne die nächste Einstellung sieht das Modell das Bild gar nicht und erfindet Werte.

| Einstellung | Wert |
|---|---|
| Chat Messages → *Add Prompt* → Type Name or ID | `User` |
| Message Type | `Image (Binary)` |
| Image Data Field Name | `data` |

Danach macht der fertige Node `Code: JSON parsen` aus der Antwort ein JSON-Objekt.

---

### 07 · EDIT FIELDS (SET) – Felder vereinheitlichen

Beide Wege liefern unterschiedliche Strukturen: der Information Extractor `$json.output.rechnungsnummer`, die Bildanalyse `$json.rechnungsnummer`. Das JSON im Node gleicht das schon aus (`$json.output?.feld ?? $json.feld`). Es fehlt ein Wert:

| Feld im JSON | Wert |
|---|---|
| `"dateiname"` | `"{{ $('Blob-Namen parsen').item.json.Name }}"` |

`dateiname` ist Pflicht: Daran erkennt `Ergebnis prüfen`, welche Rechnung es ist, und Aufgabe 08 baut daraus den Dateinamen im Export.

---

### 08 · HTTP REQUEST – Ergebnis hochladen

URL, Header und Body sind schon eingetragen. Die URL baut aus eurem Namen und dem Dateinamen den Pfad `n8n-workshop-export/vorname-nachname/beispielrechnung-digital-01.json`.

| Einstellung | Wert |
|---|---|
| Method | `PUT` |

Kontrolle: Der Node läuft grün durch (Azure antwortet mit `201 Created` und leerem Body).

---

## ✅ Erwartetes Ergebnis

Nach **Execute workflow**:

| Datei | Weg | `rechnungsnummer` | `betrag_brutto` |
|---|---|---|---|
| `beispielrechnung-digital-01.pdf` | Information Extractor | `RE-2026-0142` | `1309` |
| `beispielrechnung-digital-02.png` | Bild analysieren | `RE-2026-0142` | `1309` |

`Ergebnis prüfen` zeigt `korrekt: ✅ Ja` und `hochgeladen: 2`. Im Export liegen danach `vorname-nachname/beispielrechnung-digital-01.json` und `…-02.json`.

## 🏆 Wertung

Die schnellste **korrekte** Abgabe gewinnt. Korrekt heißt: PDF und Bild hochgeladen, beide mit richtiger Rechnungsnummer und richtigem Bruttobetrag. Ein Scan darf nicht hochgeladen werden. Mehrfach ausführen schadet nicht. Details: [Scoreboard](../scoreboard.md).

## 🔧 Wenn es nicht klappt

| Symptom | Ursache |
|---|---|
| Extract from File: kein Binary-Feld `data` | Aufgabe 02: *Response Format* steht nicht auf `File` |
| Switch schickt das Bild nicht weiter | In Regel 2 fehlt der Wert `^(png\|jpe?g)$` |
| Der Workflow bricht beim Scan ab | Aufgabe 06b: *On Error* steht nicht auf *Continue (using regular output)* |
| Bild-Werte sind erfunden | Aufgabe 06c: Chat Message `Image (Binary)` mit Feld `data` fehlt, das Modell sieht nur den Text |
| Aufgabe 08: `404` oder `405` | Method steht noch auf `GET` statt `PUT` |
| Aufgabe 08: `403` | Token abgelaufen (gilt rund eine Stunde). Workflow komplett neu starten, nicht nur den Node |
| `Ergebnis prüfen` meldet „kein Ergebnis hochgeladen“ | `dateiname` fehlt in Aufgabe 07, oder die Datei ist vorher hängen geblieben |
| `Ergebnis prüfen` läuft gar nicht | Der Loop ist nicht bis zum Ende gekommen. Läuft jede Datei bis „Ergebnis merken“ bzw. 06b? |
| Workflow grün, aber `korrekt: ❌ Nein` | In `Ergebnis prüfen` unter `aufgaben` steht pro Aufgabe ✅ oder der Grund. Dasselbe steht im Scoreboard im Tab `Status`. ⚠️ heißt: erst die frühere Aufgabe beheben |

---

## 💡 Tipps

**`?.` und `??`**: `$json.output?.rechnungsnummer` wirft keinen Fehler, wenn `output` nicht existiert. `??` nimmt den rechten Wert, wenn links `null` oder `undefined` steht.

**Execute step**: Nach Aufgabe 04 prüfen, ob `$json.text` sichtbar ist. Nach Aufgabe 07 prüfen, ob alle Felder ohne `.output` ankommen.

**Eure Dateien ansehen**: Der Trainer kann den Export-Container in Teams zeigen, dort liegt pro Person ein Ordner.

---

## 🚀 Schon fertig?

1. **Fälligkeit:** Ergänzt in Aufgabe 07 ein Feld `faellig_in_tagen`. Tipp: `DateTime.fromFormat(…, 'dd.MM.yyyy')` und `.diff($now, 'days')`.
2. **Ohne zweiten Zweig:** Schickt auch die digitalen PDFs durch eine Basic LLM Chain mit JSON im Prompt statt durch den Information Extractor. Was ist günstiger, was zuverlässiger?
3. **Scan trotzdem lesen:** Was bräuchte es, damit ein Scan-PDF nicht gestoppt, sondern als Bild analysiert wird?
4. Helft jemandem beim Debuggen.
