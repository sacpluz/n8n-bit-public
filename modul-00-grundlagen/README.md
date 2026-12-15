# Modul 0 – Grundlagen: UI, JSON & Data Mapping

**Was der Workflow macht:** Eine Bestellung kommt als JSON rein. Ihr holt einzelne Werte heraus (Kundenname, erster Artikel, …) und legt sie als neue Felder an.

| ⏱ Dauer | 30 Minuten (15 min gemeinsam, 15 min Aufgaben) | 5 Nodes | 👥 jede:r für sich | 🏆 Scoreboard |
|---|---|---|---|---|

**Workflow-Datei:** [`modul-00-grundlagen-challenge.json`](modul-00-grundlagen-challenge.json)

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

> 💡 Handout im **zweiten Browser-Tab** offen lassen. Code-Blöcke haben oben rechts einen Kopieren-Knopf. Voraussetzung: keine.

---

## 🎯 Ziel

Am Ende könnt ihr in jedem Node Werte aus den Daten holen, ohne sie abzutippen: aus einem Objekt (`customer.name`), aus einer Liste (`items[0]`), aus einem früheren Node und als Ja/Nein-Wert. Das braucht ihr in jedem weiteren Modul, weil fast jede Einstellung in n8n eine Expression sein kann.

![Ein Roboter holt mit einem Greifer die Karte „name“ aus der Box „customer“ im Paket „Bestellung“ und legt sie in ein Formular. Daneben das Fach „items“ mit den Plätzen 0, 1, 2, im Formular ein Schalter ja/nein](bilder/daten-holen.webp)

## 🎯 Szenario

Ihr bekommt eine Bestellung als JSON. Holt mit **Expressions** einzelne Werte heraus und legt sie als neue Felder an: aus verschachtelten Objekten, aus Arrays, aus einem anderen Node und als Ja/Nein-Wert.

**Input (steckt schon im Node `Beispieldaten`):**

```json
{
  "orderId": "A-1042",
  "Status": "offen",
  "customer": {
    "name": "Miriam Koch",
    "email": "miriam.koch@example.com",
    "address": { "city": "Mannheim", "zip": "68159" }
  },
  "items": [
    { "product": "Laptop-Ständer", "quantity": 2, "price": 39.9 },
    { "product": "USB-C Dock", "quantity": 1, "price": 129 },
    { "product": "Maus", "quantity": 3, "price": 24.5 }
  ],
  "total": 282.3
}
```

## Datentypen

Ein einfaches JSON:

```json
{
  "name": "Anna",
  "alter": 34,
  "aktiv": true
}
```

| Links vom Doppelpunkt | Rechts vom Doppelpunkt |
|---|---|
| **Key** (Feldname), z. B. `"name"` | **Value** (Wert), z. B. `"Anna"` |
| steht immer in Anführungszeichen | hat einen Typ, siehe Tabelle unten |
| im Edit-Fields-Node das Feld *Name* | im Edit-Fields-Node das Feld *Value* |

Jeder Value hat einen Typ. Der Typ bestimmt, was man damit machen kann.

| Typ | Was ist das? | Beispiel | Wofür? |
|---|---|---|---|
| String | Text | `"offen"` | Namen, Status, E-Mail |
| Number | Zahl | `238.8` | rechnen, vergleichen |
| Boolean | Ja oder Nein | `true` / `false` | Bedingungen, z. B. im IF |
| Object | Gruppe von Feldern | `{ "name": "Anna" }` | zusammengehörige Daten, z. B. Kunde |
| Array | Liste | `[ "A", "B" ]` | mehrere Einträge, gezählt ab 0 |
| null | leer, kein Wert | `null` | Feld da, aber nichts drin |
| Binary | Datei | PDF, Bild, CSV | Dateien (kommt in Modul 6) |

⚠️ **Beim Key zählt Groß- und Kleinschreibung.** `Status` ist ein anderes Feld als `status`. In der Bestellung heißt das Feld `Status`, darum findet `{{ $json.status }}` nichts.

💡 Text steht in Anführungszeichen, Zahlen und `true`/`false` nicht. `"100"` ist Text, `100` ist eine Zahl.

## So arbeitet ihr

1. **Gemeinsam** (15 min per Bildschirmfreigabe): Die Grundlagen aus der [TRAINER.md](TRAINER.md) durchgehen.
2. **Playground** (links im Workflow): `Playground – Bestellung` und `Playground – Expressions` mit **Execute step** ausführen, Input mit Output vergleichen, Expressions ändern.
3. **Aufgaben** (rechts): Die Nodes sind schon verbunden. Ihr tragt in jedem Node die Felder ein, von links nach rechts.
4. Einmal **Execute workflow** klicken, dann jeden Aufgaben-Node mit **Execute step** testen, bevor ihr weitergeht.
5. Der Node **Ergebnis prüfen** zeigt im Feld `aufgaben` pro Aufgabe ✅ oder was nicht stimmt. Dasselbe steht im Scoreboard im Tab `Status`. ⚠️ heißt: erst die frühere Aufgabe beheben, dann neu ausführen.
6. Tragt in **AUFGABE 0** euren Namen ein. Daraus liest das Scoreboard, wer abgegeben hat.

---

## Aufgaben

In jedem Aufgaben-Node: **Add Field** → Name eintragen → Typ wählen → Wert als Expression. Den Wert müsst ihr nicht tippen: Feld links im Input-Panel suchen und ins Wert-Feld **ziehen**, n8n schreibt die Expression selbst.

> 💡 **Include Other Input Fields** ist in allen Aufgaben-Nodes schon eingeschaltet. Ohne diese Einstellung gibt ein Edit-Fields-Node **nur** die Felder aus, die ihr darin anlegt, alles andere aus dem Input fällt weg. Mit ihr bleiben die Felder der Bestellung und eurer vorigen Aufgaben erhalten und ihr könnt im nächsten Node darauf zugreifen. Ausprobieren: in einem Node ausschalten, *Execute step*, Output vergleichen, wieder einschalten.

### 00 · SET – Namen eintragen

Der erste Node nach dem Start. Hier steht euer Name fürs Scoreboard.

| Name | Typ | Wert |
|---|---|---|
| name | String | euer Vor- und Nachname, z. B. `Anna Müller` |

Kontrolle: Output zeigt `name` mit eurem Namen. Ist das Feld leer, meldet `Ergebnis prüfen` „AUFGABE 0: Euer Name fehlt“ und es landet nichts im Scoreboard.

### 01 · SET – Verschachtelte Felder

Holt Werte aus dem Objekt `customer`. Mit Punkten geht ihr eine Ebene tiefer.

| Name | Typ | Wert |
|---|---|---|
| `kunde` | String | `{{ $json.customer.name }}` |
| `stadt` | String | `{{ $json.customer.address.city }}` |

Kontrolle: `kunde` = `Miriam Koch`, `stadt` = `Mannheim`.

### 02 · SET – Arrays

Holt Werte aus der Liste `items`. Das erste Element hat den Index 0.

| Name | Typ | Wert |
|---|---|---|
| `erster_artikel` | String | `{{ $json.items[0].product }}` |
| `anzahl_positionen` | **Number** | `{{ $json.items.length }}` |

Kontrolle: `erster_artikel` = `Laptop-Ständer`, `anzahl_positionen` = `3`.

### 03 · SET – Groß-/Kleinschreibung

Probiert zuerst `{{ $json.status }}` (kleines s) und schaut, was im Output passiert. Dann korrigieren:

| Name | Typ | Wert |
|---|---|---|
| `status_text` | String | `{{ $json.Status }}` |

⚠️ Im Input heißt das Feld `Status` mit großem S. `$json.status` liefert einfach nichts, ohne Fehlermeldung.

Kontrolle: `status_text` = `offen`.

### 04 · SET – Anderen Node referenzieren

Holt die Bestellnummer nicht aus dem direkten Input, sondern direkt aus dem Node `Beispieldaten`.

| Name | Typ | Wert |
|---|---|---|
| `bestellnummer` | String | `{{ $('Beispieldaten').item.json.orderId }}` |

Der Name in `$('…')` muss exakt dem Node-Namen entsprechen.

Kontrolle: `bestellnummer` = `A-1042`.

### 05 · SET – Ja/Nein-Wert (Boolean)

Ist die Bestellung größer als 100 EUR? Ein Vergleich wie `>` ergibt `true` oder `false`.

| Name | Typ | Wert |
|---|---|---|
| `grosse_bestellung` | **Boolean** | `{{ $json.total > 100 }}` |

⚠️ Typ **Boolean** wählen. Mit Typ String steht im Output der Text `"true"` statt des Werts `true`.

Kontrolle: `grosse_bestellung` = `true`, im Output ohne Anführungszeichen.

### Kontrolle

**Execute workflow** klicken. `Ergebnis prüfen` muss `korrekt: ✅ Ja` zeigen, dann trägt der letzte Node euer Ergebnis ins Scoreboard ein.

### Pinnen ausprobieren

Output von `Beispieldaten` pinnen, dann **Execute workflow**: Der Node läuft nicht mehr neu.

---

## Erwartetes Ergebnis

| Feld | Wert | Typ |
|---|---|---|
| kunde | Miriam Koch | String |
| stadt | Mannheim | String |
| erster_artikel | Laptop-Ständer | String |
| anzahl_positionen | 3 | Number |
| status_text | offen | String |
| bestellnummer | A-1042 | String |
| grosse_bestellung | true | Boolean |

## 🏆 Wertung

Die schnellste **korrekte** Abgabe gewinnt. Korrekt heißt: alle sieben Felder mit dem richtigen Wert und dem richtigen Typ. Falsche Abgaben zählen nicht. Details: [Scoreboard](../scoreboard.md).

## 🔧 Wenn es nicht klappt

| Symptom | Ursache |
|---|---|
| Feld ist leer, aber kein Fehler | Pfad oder Schreibweise falsch, z. B. `status` statt `Status` |
| `[undefined]` oder `null` im Output | Index im Array falsch oder Klammern vergessen: `items[0].product` |
| Felder aus der Aufgabe davor fehlen | *Include Other Input Fields* wurde ausgeschaltet |
| `Ergebnis prüfen` meldet „ist aber Text" | Typ im Set-Node steht auf String statt Number bzw. Boolean |
| `$('Beispieldaten')` meldet einen Fehler | Node-Name falsch geschrieben, exakt `Beispieldaten` |
| Expression wird als Text ausgegeben | Feld steht auf *Fixed* statt *Expression*. Oder die `{{ }}` fehlen |

---

## 🚀 Schon fertig?

1. **Text und Expressions mischen:** Feld `gesamt_text` = `Bestellung A-1042 über 282.3 EUR`.
2. **Teuerster Artikel:** Feld `teuerster_artikel`. Tipp: `{{ $json.items.sort((a, b) => b.price - a.price)[0].product }}`
3. **Zweiter Boolean:** Feld `ist_offen` (Boolean) = `true`, wenn der Status `offen` ist.
4. **Ansichten:** Im Output zwischen **Schema**, **Table** und **JSON** wechseln und die Unterschiede ansehen.
5. [Tastenkürzel](https://docs.n8n.io/keyboard-shortcuts/) ausprobieren: `Tab` (Node suchen), `D` (deaktivieren), `P` (pinnen).
6. Helft dem Nachbarn beim Debuggen.
