# Modul 05 – Error Handling

**Was der Workflow macht:** Keine Aufgabe, sondern Demo-Blöcke: Ihr löst absichtlich Fehler aus und seht, wie n8n reagiert (nochmal versuchen, weiterlaufen, anhalten, jemanden benachrichtigen).

> 💡 Handout im **zweiten Browser-Tab** offen lassen.

**Workflow-Dateien:**

| Datei | Was |
|---|---|
| [`modul-05-error-handling.json`](modul-05-error-handling.json) | Demo-Blöcke: On Error, Retry, Stop and Error, AI Agent, Debug Helper, **Stille Fehler** |
| [`modul-05-error-workflow.json`](modul-05-error-workflow.json) | Eigener Error Workflow (Error Trigger → Fehler aufbereiten → Gmail) |

**Erklärungen zum Modul** (was der Trainer per Bildschirmfreigabe in Teams zeigt, zum Nachlesen): [TRAINER.md](TRAINER.md)

![Ein Roboter klopft dreimal an die Tür „API“, danach führt ein roter Weg in den Korb „Error Output“, im Glasraum „Error Workflow“ klingelt eine Glocke. Vorne leuchtet ein grünes Häkchen über einem Brief ohne Adresse](bilder/technische-fehler.webp)

---

# Error Workflow einrichten

1. `modul-05-error-workflow.json` importieren, speichern und **aktivieren** (Schalter oben rechts). Nicht aktiv startet er nicht.
2. Im Node `Gmail – Admin benachrichtigen` die eigene Adresse eintragen.
3. Im Workflow, der überwacht werden soll: ⋯ (oben rechts) → **Settings** → **Error Workflow** → `VORLAGE – Modul 05 – Error Workflow` → **Save**.

| Einstellung | Wert |
|---|---|
| Error Workflow (im überwachten Workflow) | `VORLAGE – Modul 05 – Error Workflow` |
| To (`Gmail – Admin benachrichtigen`) | `vorname.nachname@bridging-it.de` |

**Wichtig:** Der Error Workflow startet nur bei **produktiven** Läufen (aktiver Workflow mit Webhook, Schedule, Formular …), nicht bei *Execute workflow* im Editor. Zum Ausprobieren ohne echten Fehler: Im Error Workflow hat der `Error Trigger` Beispieldaten, also einfach *Execute workflow*.

# Stille Fehler: grün, aber falsch

Ein Mapping auf ein Feld, das es nicht gibt (`$json.emial` statt `$json.email`), oder ein Filter ohne Treffer ist für n8n **kein Fehler**. Der Workflow läuft grün durch, und niemand merkt etwas. Der Error Workflow startet nur bei echten Fehlern.

**Deshalb:** Vor dem wichtigen Schritt (Mail senden, CRM schreiben) selbst prüfen und daraus einen echten Fehler machen.

| Muster | Nodes im Workflow |
|---|---|
| Feld leer → Fehler | `IF – Empfänger leer?` → `Stop and Error – Mapping unvollständig` |
| Mehrere Felder auf einmal prüfen | `Code – Pflichtfelder prüfen` |
| 0 Items abfangen | Filter mit **Settings → Always Output Data** → `IF – Treffer vorhanden?` → `Stop and Error – Keine Daten` |

> **Grün heißt nur „technisch gelaufen“, nicht „fachlich richtig“.**
