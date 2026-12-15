# Modul 08 – AI + Structured Data – Erklärungen

Was der Trainer per Bildschirmfreigabe in Teams erklärt. Die Aufgaben stehen in der [README.md](README.md).

![Ein langer, unordentlicher Papierstreifen „RSS“ wird vom Roboter abgebürstet und in eine KI-Maschine gesteckt, heraus kommen gleich aufgebaute Karten in einer Kiste „JSON“](bilder/news-feed.webp)

Bild zeigen: HTTP Request holt den Streifen, der Code-Node bürstet ihn sauber, die KI mit Structured Output Parser macht daraus Karten mit immer denselben Feldern.

---

## 🗺️ AI + Strukturierte Daten – Node-Übersicht

| 4 Nodes | Kategorie: AI Agents |

---

**Was passiert hier?**
Ein RSS-Feed wird abgerufen, bereinigt, von einem LLM analysiert –
und das Ergebnis landet als sauberes JSON in Google Sheets.

---

- **🌐 HTTP Request** – Ruft den RSS-Feed als XML-Rohtext ab. Ohne Custom `User-Agent`-Header blockiert der Server die Anfrage.
- **⚙️ Code** – Bereinigt den XML-Rohtext: entfernt Metadaten, normalisiert HTML-Entities, gibt lesbaren Plaintext zurück.
- **🔗 Basic LLM Chain** – Schickt den bereinigten Feed mit Prompt ans Modell. Der Output Parser ist direkt angebunden – kein Freitext, sondern valides JSON.
- **🤖 Azure AI Foundry Chat Model** – Das angebundene Sprachmodell. Austauschbar gegen andere Modelle ohne den Rest des Workflows zu ändern.
- **📐 Structured Output Parser** – Definiert das JSON-Schema für die LLM-Antwort. Garantiert eine einheitliche, weiterverarbeitbare Struktur.
