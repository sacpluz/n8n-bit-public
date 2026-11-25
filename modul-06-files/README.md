# Modul 06 – Files

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Datei:** [`modul-06-files.json`](modul-06-files.json)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

---

# Files – Rechnungs-Automatisierung Challenge
## Automatischer Rechnungs-Parser

**Dauer:** 25 Min | **Einzelarbeit** | **Nodes:** 13 Nodes

---

## 🎯 Szenario

Täglich kommen Rechnungen an — als digitales PDF, als Scan-PDF oder als Bild (JPG/PNG). Baut einen Workflow, der alle Rechnungen verarbeitet, per KI die Daten extrahiert, in einer n8n **Data Table** speichert und eine E-Mail verschickt.

Die Testrechnungen liegen im öffentlichen Repo. Eine kleine Liste `dateien.json` sagt, welche Dateien es gibt. In echt käme die Liste aus einem Dateiablage-Node (SharePoint, Drive, S3, FTP), der Rest des Workflows bleibt gleich.

**Besonderheit:** Der Workflow erkennt automatisch ob es ein digitales PDF, ein Scan oder ein Bild ist — und wählt den passenden Weg. Print-PDFs (gescannte PDFs ohne extrahierbaren Text) werden mit einer klaren Fehlermeldung gestoppt.

---

## Vorbereitung: Data Table anlegen

**Overview → Data tables → Create Data table**, Name `Rechnungen <Vorname>` (jede Person ihre eigene). Spalten, alle Typ *String*:

| Spalte |
|---|
| `rechnungsnummer` |
| `datum` |
| `faelligkeitsdatum` |
| `lieferant` |
| `betrag_netto` |
| `mwst_satz` |
| `betrag_brutto` |
| `waehrung` |
| `kategorie` |
| `quelle` |
| `dateiname` |
| `verarbeitet_am` |

Die Namen müssen genau so heißen wie die Felder aus Aufgabe 09, dann ordnet n8n sie automatisch zu.

## Test-Dateien

| Datei | Art | Erwartet |
|---|---|---|
| [`rechnung-01-digital.pdf`](rechnungen/rechnung-01-digital.pdf) | Digitales PDF | Information Extractor |
| [`rechnung-02-digital.pdf`](rechnungen/rechnung-02-digital.pdf) | Digitales PDF | Information Extractor |
| [`rechnung-03-scan.pdf`](rechnungen/rechnung-03-scan.pdf) | Scan-PDF (nur Bild, kein Text) | Stop and Error |
| [`beleg-04-bild.png`](rechnungen/beleg-04-bild.png) | Bild | Bild analysieren |

Liste aller Dateien: [`dateien.json`](rechnungen/dateien.json)

---

## Die komplette Pipeline

```
Schedule Trigger
→ HTTP Request: Dateiliste (dateien.json)
→ Loop Over Items (Batch 1)
  → HTTP Request: Datei laden (Response Format: File)
  → IF: PDF oder Bild? (fileExtension = pdf)
      true (PDF)  → Extract from File  ← keepSource: both!
                    → IF: Digital oder Scan? (text.length >= 50)
                        true  → Information Extractor (Azure gpt-5-mini)
                                → Edit Fields
                        false → Stop and Error  ← Print-PDF!
      false (Bild) → Basic LLM Chain: Bild analysieren (Azure)
                    → Parse Image JSON
                    → Edit Fields
  → Data Table: Zeile einfügen
  → Basic LLM Chain (Azure, gpt-5-mini)
  → Gmail
  → [zurück zu Loop]
```

---

## Aufgaben

### 01 · SCHEDULE TRIGGER — Workflow alle 5 Minuten starten

| Einstellung | Wert |
|---|---|
| Field | `Minutes` |
| Every | `5` |

Nicht aktivieren. Zum Testen unten **Execute workflow** klicken.

---

### 02 · HTTP REQUEST — Dateiliste laden

| Einstellung | Wert |
|---|---|
| Method | `GET` |
| URL | `https://raw.githubusercontent.com/sacpluz/n8n-bit-public/main/modul-06-files/rechnungen/dateien.json` |
| Options → Response → Response Format | `JSON` |

Kontrolle: 4 Items mit `name`, `fileExtension` und `url`.

---

### 03 · LOOP OVER ITEMS — Nacheinander verarbeiten

| Einstellung | Wert |
|---|---|
| Batch Size | `1` |

⚠️ Gmail am Ende zurück zu **Input 0** des Loop verbinden!

---

### 04 · HTTP REQUEST — Datei laden

| Einstellung | Wert |
|---|---|
| Method | `GET` |
| URL | `{{ $json.url }}` |
| Options → Response → Response Format | `File` |
| Options → Response → Put Output in Field | `data` |

Kontrolle: Im Output gibt es den Reiter **Binary** mit dem Feld `data`.

---

### 05 · IF: PDF ODER BILD? — Dateityp prüfen

Nach dem Download ist `$json` leer, die Datei steckt im Binary. Den Dateityp holt ihr deshalb aus dem Item der Liste.

| Einstellung | Wert |
|---|---|
| Bedingung | `{{ $('AUFGABE 03 – Loop Over Items').item.json.fileExtension }}` equals `pdf` |
| Ausgang *true* | Extract from File |
| Ausgang *false* | Bild analysieren |

---

### 06 · EXTRACT FROM FILE — Text extrahieren *(PDF-Zweig)*

| Einstellung | Wert |
|---|---|
| Operation | `PDF` |
| Options → Keep Source | **Both** ⚠️ wichtig! |

Warum? Damit das Binary erhalten bleibt falls Bild analysieren es später braucht.

---

### 07 · IF: DIGITAL ODER SCAN? — Textinhalt prüfen

| Einstellung | Wert |
|---|---|
| Bedingung | `{{ $json.text.trim().length }}` >= `50` (Typ: Number) |
| Ausgang *true* | Information Extractor |
| Ausgang *false* | Stop and Error |

---

### 08a · INFORMATION EXTRACTOR — Felder aus Text *(digitale PDFs)*

Verbinde **Azure AI Foundry Chat Model** (`gpt-5-mini`) als Subnode.

| Einstellung | Wert |
|---|---|
| Text | `{{ $json.text }}` |

**Felder:**

| Name | Typ | Beschreibung |
|---|---|---|
| rechnungsnummer | String | Die Rechnungsnummer |
| datum | String | Rechnungsdatum TT.MM.JJJJ |
| faelligkeitsdatum | String | Fälligkeitsdatum |
| lieferant | String | Name des Lieferanten |
| betrag_netto | Number | Nettobetrag ohne MwSt |
| mwst_satz | Number | MwSt-Satz in Prozent |
| betrag_brutto | Number | Gesamtbetrag inkl. MwSt |
| waehrung | String | Währung z.B. EUR |
| kategorie | String | z.B. Software, Reise, Bewirtung |
| quelle | String | Immer: `Digitales PDF` |

---

### 08b · STOP AND ERROR — Print-PDF abfangen *(false-Zweig)*

| Einstellung | Wert |
|---|---|
| Error Message | `Das PDF ist kein digitales, sondern ein Print. Das Bild muss zu einem Bild konvertiert werden.` |
| Settings → On Error | **Continue Regular Output** |
| Ausgang | zurück zu **Loop Over Items (Input 0)** verbinden |

Warum `Continue Regular Output` und der Pfeil zurück? Damit der Loop nicht abbricht, sondern mit der nächsten Datei weitermacht. Ohne den Pfeil endet der Loop trotzdem bei der ersten Print-PDF.

---

### 08c · BASIC LLM CHAIN — Bild analysieren *(Bild-Zweig)*

| Einstellung | Wert |
|---|---|
| Source for Prompt (User Message) | `Define below` |
| Prompt (User Message) | siehe unten |
| Chat Messages → Type Name or ID | `User` |
| Chat Messages → Message Type | `Image (Binary)` |
| Chat Messages → Image Data Field Name | `data` |
| Chat Model (Subnode) | `Azure AI Foundry Chat Model`, Model `gpt-5-mini` |

**Prompt:**
```
Du bist ein Buchhaltungs-Assistent. Extrahiere alle relevanten Daten.

Antworte NUR mit validem JSON, keine Backticks:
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
Falls ein Wert fehlt: null. Falls unleserlich: lesbar: false.
```

---

### 08d · CODE: JSON PARSEN — Bild-Analyse bereinigen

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

### 09 · EDIT FIELDS (SET) — Felder normalisieren

Beide Wege liefern unterschiedliche Strukturen:
- Information Extractor → `$json.output.rechnungsnummer`
- Bild analysieren + Parse JSON → `$json.rechnungsnummer`

**Mode: Raw JSON:**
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
  "dateiname":         "{{ $('AUFGABE 03 – Loop Over Items').item.json.name }}",
  "verarbeitet_am":    "{{ $now.format('dd.MM.yyyy HH:mm') }}"
}
```

---

### 10 · DATA TABLE — Zeile einfügen

| Einstellung | Wert |
|---|---|
| Resource | `Row` |
| Operation | `Insert` |
| Data table | `Rechnungen <Vorname>` (eure Tabelle aus der Vorbereitung) |
| Mapping Column Mode | `Map Automatically` |

Kontrolle: Nach dem Lauf stehen die Zeilen unter **Overview → Data tables → Rechnungen <Vorname>**. Der Output enthält die eingefügte Zeile mit `id`.

---

### 11 · BASIC LLM CHAIN — E-Mail-Text generieren

Verbinde **Azure AI Foundry Chat Model** (`gpt-5-mini`) als Subnode.

**Prompt:**
```
Du bist ein Buchhaltungs-Assistent. Erstelle eine kurze professionelle
E-Mail-Zusammenfassung auf Deutsch.

- Lieferant: {{ $json.lieferant }}
- Rechnungsnummer: {{ $json.rechnungsnummer }}
- Datum: {{ $json.datum }}
- Fällig am: {{ $json.faelligkeitsdatum }}
- Betrag brutto: {{ $json.betrag_brutto }} {{ $json.waehrung }}
- Kategorie: {{ $json.kategorie }}

2-3 Satz Zusammenfassung + Hinweis falls Fälligkeit < 7 Tage + Zahlungsempfehlung.
Kein JSON, nur Text.
```

---

### 12 · GMAIL — Benachrichtigung senden

| Einstellung | Wert |
|---|---|
| To | eure eigene Adresse (`vorname.nachname@bridging-it.de`) |
| Subject | `✅ Rechnung: {{ $('AUFGABE 10 – Data Table: Zeile einfügen').item.json.rechnungsnummer }} - {{ $('AUFGABE 10 – Data Table: Zeile einfügen').item.json.lieferant }}` |
| Email Type | `Text` |
| Message | `{{ $json.text }}` |

---

⚠️ Danach Gmail zurück zu **Loop Over Items (Input 0)** verbinden!

---

## 💡 Tipps

**keepSource: both** — Im Extract from File Node unter Options. Ohne das verschwindet das Binary und die Bild-Analyse findet kein Bild im Feld `data`.

**Stop and Error → Continue Regular Output** — In den Node-Settings, nicht in den Parameters. Ohne das bricht der gesamte Workflow bei einer Print-PDF ab statt weiterzumachen.

**Loop-Rückpfeil** — Gmail und Stop and Error müssen mit **Input 0** des Loop verbunden werden. Input 1 ist der interne Weiterloopen-Ausgang, Input 0 ist der Eingang für neue Items von außen.

**`?.` und `??`** — `$json.output?.rechnungsnummer` wirft keinen Fehler wenn `output` nicht existiert. `??` nimmt den rechten Wert wenn links `null` oder `undefined`.

**Bild als Chat Message** — Das Bild steckt nicht im Prompt. In der Basic LLM Chain unter *Chat Messages* eine Nachricht `User` mit Message Type `Image (Binary)` und Feld `data` anlegen. Ohne sie sieht das Modell nur den Text und erfindet Werte.

**Response Format: File** — Ohne diese Option kommt die Datei als Textsalat in `$json` an statt im Binary. Extract from File meldet dann, dass es kein Binary-Feld `data` gibt.

**Execute Step** — Nach Extract from File prüfen ob `$json.text` sichtbar ist UND ob Binary-Tab noch da ist. Nach Edit Fields prüfen ob alle Felder ohne `.output` ankommen.

---

*n8n Training · Files & Dokumentenverarbeitung · Lösung-JSON für Facilitator vorhanden 🚀*

---

# 🧾 Rechnungs-Automatisierung Challenge

**01** Schedule Trigger – alle 5 Minuten
**02** HTTP Request – Dateiliste
**03** Loop Over Items – Batch Size 1
**04** HTTP Request – Datei laden (Response Format: File)
**05** IF – PDF oder Bild? (`fileExtension = pdf`)
**06** Extract from File – `keepSource: both` ⚠️
**07** IF – Digital oder Scan? (`text.length >= 50`)
**08a** Information Extractor + Azure gpt-5-mini (true)
**08b** Stop and Error (false) → `Continue Regular Output`
**08c** Basic LLM Chain – Bild als Chat Message `Image (Binary)` (Bild-Zweig)
**08d** Code – JSON parsen
**09** Edit Fields – `?.` und `??` normalisieren
**10** Data Table – Zeile einfügen
**11** Basic LLM Chain + Azure
**12** Gmail

⚠️ **Gmail → Loop Over Items INPUT 0 verbinden!**
