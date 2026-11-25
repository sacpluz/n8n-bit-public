# Modul 06 – Files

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
      Bild → AUFGABE 06c Bild analysieren → AUFGABE 06d Code: JSON parsen → 07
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

Nach dem Download ist `$json` leer, die Datei steckt im Binary. Den Dateityp holt ihr deshalb aus dem Dateinamen.

| Einstellung | Wert |
|---|---|
| Mode | `Rules` |
| Routing Rule 1 | `{{ $('Blob-Namen parsen').item.json.Name.split('.').pop().toLowerCase() }}` · String · `is equal to` · `pdf` |
| Routing Rule 1 → Rename Output | an, Output Name `PDF` |
| Routing Rule 2 | `{{ $('Blob-Namen parsen').item.json.Name.split('.').pop().toLowerCase() }}` · String · `matches regex` · `^(png\|jpe?g)$` |
| Routing Rule 2 → Rename Output | an, Output Name `Bild` |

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

| Einstellung | Wert |
|---|---|
| Bedingung | `{{ $json.text.trim().length }}` · Number · `is greater than or equal to` · `50` |
| Ausgang *true* | Aufgabe 06a |
| Ausgang *false* | Aufgabe 06b |

---

### 06a · INFORMATION EXTRACTOR – Felder aus dem Text *(digitale PDFs)*

Chat Model ist schon verbunden (`AUFGABE 06a – Azure AI Foundry Chat Model`, `gpt-5-mini`).

| Einstellung | Wert |
|---|---|
| Text | `{{ $json.text }}` |
| Schema Type | `From Attribute Descriptions` |

**Attributes:**

| Name | Type | Description |
|---|---|---|
| `rechnungsnummer` | String | Die Rechnungsnummer |
| `datum` | String | Rechnungsdatum TT.MM.JJJJ |
| `faelligkeitsdatum` | String | Fälligkeitsdatum |
| `lieferant` | String | Name des Lieferanten |
| `betrag_netto` | Number | Nettobetrag ohne MwSt |
| `mwst_satz` | Number | MwSt-Satz in Prozent |
| `betrag_brutto` | Number | Gesamtbetrag inkl. MwSt |
| `waehrung` | String | Währung z.B. EUR |
| `kategorie` | String | Kategorie z.B. Software, Reise, Bewirtung etc. |
| `quelle` | String | Immer: Digitales PDF |

---

### 06b · STOP AND ERROR – Scan-PDF abfangen *(false-Zweig)*

| Einstellung | Wert |
|---|---|
| Error Message | `Das PDF ist kein digitales, sondern ein Print. Das Bild muss zu einem Bild konvertiert werden.` |
| Settings → On Error | `Continue (using regular output)` |

Warum? Ohne diese Einstellung bricht der ganze Workflow beim Scan ab. So läuft der Fehler als normales Item zurück in den Loop (schon verbunden), und der Loop macht mit der nächsten Datei weiter.

---

### 06c · BASIC LLM CHAIN – Bild analysieren *(Bild-Zweig)*

Chat Model ist schon verbunden (`AUFGABE 06c – Azure AI Foundry Chat Model`, `gpt-5-mini`).

| Einstellung | Wert |
|---|---|
| Source for Prompt (User Message) | `Define below` |
| Prompt (User Message) | siehe unten |
| Chat Messages → Type Name or ID | `User` |
| Chat Messages → Message Type | `Image (Binary)` |
| Chat Messages → Image Data Field Name | `data` |

**Prompt:**
```
Du bist ein Buchhaltungs-Assistent. Extrahiere alle relevanten Daten aus diesem Bewirtungsbeleg.

Antworte NUR mit validem JSON, kein Text davor oder danach, keine Markdown-Backticks:

{
  "rechnungsnummer": "",
  "datum": "",
  "faelligkeitsdatum": "",
  "lieferant": "",
  "betrag_netto": 0,
  "mwst_satz": 0,
  "betrag_brutto": 0,
  "waehrung": "EUR",
  "kategorie": "",
  "quelle": "Scan/Bild",
  "lesbar": true
}

Die Kategorie bestimmt auf Basis der Rechnung.

Falls ein Wert nicht erkennbar ist, setze null. Falls der Beleg unleserlich ist, setze lesbar: false.
```

---

### 06d · CODE – JSON parsen

| Einstellung | Wert |
|---|---|
| Mode | `Run Once for All Items` |
| Language | `JavaScript` |

```javascript
const raw = $json.text || $json.content || '';
const cleaned = raw.replace(/```json\n?/g, '').replace(/```/g, '').trim();
try {
  return [{ json: JSON.parse(cleaned) }];
} catch(e) {
  return [{ json: { parse_error: true, raw: cleaned } }];
}
```

---

### 07 · EDIT FIELDS (SET) – Felder vereinheitlichen

Beide Wege liefern unterschiedliche Strukturen:
- Information Extractor → `$json.output.rechnungsnummer`
- Bild analysieren + JSON parsen → `$json.rechnungsnummer`

| Einstellung | Wert |
|---|---|
| Mode | `JSON` |
| JSON | siehe unten |

```json
{
  "rechnungsnummer":   "{{ $json.output?.rechnungsnummer ?? $json.rechnungsnummer }}",
  "datum":             "{{ $json.output?.datum ?? $json.datum }}",
  "faelligkeitsdatum": "{{ $json.output?.faelligkeitsdatum ?? $json.faelligkeitsdatum }}",
  "lieferant":         "{{ $json.output?.lieferant ?? $json.lieferant }}",
  "betrag_netto":      "{{ $json.output?.betrag_netto ?? $json.betrag_netto }}",
  "mwst_satz":         "{{ $json.output?.mwst_satz ?? $json.mwst_satz }}",
  "betrag_brutto":     "{{ $json.output?.betrag_brutto ?? $json.betrag_brutto }}",
  "waehrung":          "{{ $json.output?.waehrung ?? $json.waehrung }}",
  "kategorie":         "{{ $json.output?.kategorie ?? $json.kategorie }}",
  "quelle":            "{{ $json.output?.quelle ?? $json.quelle }}",
  "dateiname":         "{{ $('Blob-Namen parsen').item.json.Name }}",
  "verarbeitet_am":    "{{ $now.format('dd.MM.yyyy HH:mm') }}"
}
```

`dateiname` ist Pflicht: Daran erkennt `Ergebnis prüfen`, welche Rechnung es ist.

---

### 08 · HTTP REQUEST – Ergebnis hochladen

URL und Header (`x-ms-version`, `x-ms-blob-type`, `Content-Type`, `Authorization`) sind schon eingetragen. Die URL baut aus eurem Namen und dem Dateinamen den Pfad `n8n-workshop-export/vorname-nachname/beispielrechnung-digital-01.json`.

| Einstellung | Wert |
|---|---|
| Method | `PUT` |
| Send Body | an |
| Body Content Type | `JSON` |
| Specify Body | `Using JSON` |
| JSON | `{{ JSON.stringify($json) }}` |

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
| Switch schickt nichts weiter | Regel 2 steht nicht auf `matches regex`, oder Ausgänge vertauscht |
| Der Workflow bricht beim Scan ab | Aufgabe 06b: *On Error* steht nicht auf *Continue (using regular output)* |
| Bild-Werte sind erfunden | Aufgabe 06c: Chat Message `Image (Binary)` mit Feld `data` fehlt, das Modell sieht nur den Text |
| Aufgabe 08: `404` oder `405` | Method steht noch auf `GET` statt `PUT` |
| Aufgabe 08: `403` | Token abgelaufen (gilt rund eine Stunde). Workflow komplett neu starten, nicht nur den Node |
| `Ergebnis prüfen` meldet „kein Ergebnis hochgeladen“ | `dateiname` fehlt in Aufgabe 07, oder die Datei ist vorher hängen geblieben |
| `Ergebnis prüfen` läuft gar nicht | Der Loop ist nicht bis zum Ende gekommen. Läuft jede Datei bis „Ergebnis merken“ bzw. 06b? |
| Workflow grün, aber `korrekt: ❌ Nein` | `hinweise` in `Ergebnis prüfen` lesen |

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
