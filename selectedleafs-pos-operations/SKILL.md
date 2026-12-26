---
name: selectedleafs-pos-operations
description: >-
  Mentales Modell und Betriebsmethoden der selectedleafs POS-Operations auf Make +
  Airtable (Kommissionsware an Kiosk-Partner-Stores). IMMER laden bei Arbeit an Base,
  Make-Szenarien, Feldern, Formeln, Konditionen, Kalkulationen, Auszahlungen oder Salden —
  auch bei reinen Fragen. Trigger: Umsätze, Lieferungen, Bestandsprüfungen, Vertriebler,
  Provision, Gutschriften, Leistungsdatum, Belegeingang, Lexware-Sync.
metadata:
  version: "1.73.1"
---

# selectedleafs · POS Operations

Das Betriebssystem hinter der **Kommissionsware an Kiosk-Partner-Stores**: Vertriebler beliefern Stores, selectedleafs rechnet ab, alles läuft über **Make + Airtable**. Diese Datei ist die **Landkarte** — sie reicht für die meisten Fragen allein. Tiefe steckt in `references/`, exakte Feld-/Szenario-Fakten in den generierten Assets.

> **Leitplanken (gelten überall):**
> 1. **Drift-Firewall.** Diese Datei und die references tragen **Muster + „wo live nachsehen"**, nie eine `fld…`-ID oder Formel **als Fakt**. Volatile Fakten leben in datierten, generierten Blöcken (`airtable/…`-Feld-Block) mit „verify-live"-Kopf; Szenario-Innereien tragen **kein** gespeichertes Zuhause — sie werden bei Bedarf **live** aus dem Szenario gelesen (Make-MCP `scenarios_get`). **Im Zweifel gewinnt die Base / das Live-Szenario.**
> 2. **Ein Fakt, ein Zuhause.** Rechenformel nur in der Tabellen-Datei, hier nur das Muster · Szenario-Innereien nur im Live-Szenario (per Make-MCP gelesen) · Meldetexte nur im Nachrichtenkatalog.
> 3. **Vertrag statt Innereien.** Szenarien über Aufgabe/Trigger/r-w-Felder/Notify-Keys, nicht Modul-für-Modul.
> 4. **Schlank bauen.** Vor neuem Feld, neuer Tabelle oder neuem Szenario die Leiter aus `global-workflow` „Schlank bauen": bestehendes Feld nutzen → per Formel/Lookup/Rollup ableiten → bestehendes erweitern → erst dann neu, im Plan begründet.

---

## Die sechs Layer — wer schreibt was

Ein Beleg wandert von der Post bis zum Saldo durch sechs Systeme. Jedes hat **eine** Rolle:

| Layer | Rolle | schreibt |
|---|---|---|
| **JTL** | Warenwirtschaft (Quelle der Ausgangsrechnung); Lager, Druckvorlagen, Formeln: `selectedleafs-jtl` | — (Quelle) |
| **Mail-Ingress** (Proton / JTL) | Belege kommen per Mail herein | — (Transport) |
| **Lexware** | Buchhaltung, Belege, Zahlstatus; Vertriebler = **Kreditor/Lieferant** | Belege, Zahlungen |
| **Shopify** | Store-/Produkt-Layer (`liftr_store`-Metaobjekt) | Store-/Produktstamm |
| **Airtable** `appiIkOaz1ID1FjfE` | **Single Source of Truth** | — (Formeln rechnen hier) |
| **Make** (Team 2174024) | **Orchestrierung** | **nur Rohdaten + Links**, nie berechnete Geldwerte |
| **Sales App** / **Telegram** | Ausgabe: Operations (Admin) und Vertriebler in der Sales App (seit 29./30.11.2026), Öffentlichkeit in den Telegram-Stadtkanälen | — (Ausgabe; was die App in Airtable schreibt: `references/airtable/<tabelle>.md`, „🟢 App-Zugriff“) |

Merksatz: **Airtable ist die Wahrheit, Make ist der Schreiber, die Formeln sind der Rechner.** Wer diese Trennung verletzt (Make schreibt einen Geldwert), bricht das Modell. → `references/model.md`

---

## Die drei Freeze-Invarianten

Der Grund, warum Historie verlässlich bleibt. **Strukturell nicht erzwungen** — getragen von Disziplin und Wächter-Views:

1. **Versionen sind append-only.** `Konditionen` und `Kalkulationen` werden nie editiert, nur neu versioniert (`Gültig ab`). Wer eine alte Version ändert, verschiebt rückwirkend Geld — spurlos.
2. **Ereigniszeilen sind INSERT-only.** Make fügt in `Lieferungen`/`Bestandsprüfungen`/`Umsätze`/`Gutschriften`/`Auszahlungen` nur ein, ändert nie. **Definierte Sonderfälle:** die `[Process] Lexware Voucher`-Worker setzen `Status` (und `Bruttobetrag`), bei einem Storno gibt `(Invoice · Store)` zusätzlich die Protokoll- und Lieferschein-Belege frei (`Umsätze.Belege`, seit 19.11.2026), und steht auf dem Rechnungs-PDF eine „Zahlung (Gutschrift)“, verknüpft es die Gutschrift einmal je Rechnung (`Umsätze.Verrechnete Gutschriften`, nur der Link, seit 13.12.2026); `[Process] Lexware Payment (Invoice · Store)` setzt `Status`, `Gezahlt brutto` und `Gezahlt am` (seit 10.12.2026), `(Invoice · Salesperson)` setzt `Auszahlungen.Bezahlt` und `Status` (Teilzahlung oder In Bearbeitung); `[Process] JTL Voucher (Reminder)` setzt `Umsätze.Status`; `[Process] Lexware Voucher (Refund · Store)` setzt `Gutschriften.Status`; die Korrektur einer Bestandsprüfung legt fehlende Positionen an und setzt `Status`, `Hinweis` und `Korrekturen buchen` (`[Process] Manual Action (Inventory Correction)`, seit 06.11.2026); scheitert dessen Aufruf, hängt `[Dispatch] Manual Action` eine Zeile an `Hinweis` und nimmt `Korrekturen buchen` zurück (seit 11.11.2026). **Lösch-Ausnahmen, nur diese:** (1) `[Process] Upload Voucher (Leftovers)` löscht unfertige Zeilen (Status In Bearbeitung) in `Lieferungen` und `Bestandsprüfungen` samt Positionen und Korrekturen, nur am selben Beleg und nur vor dessen Neulauf (seit 10.11.2026), und vor dem Buchen eines Bestandsprotokolls die unvollständige Prüfung desselben Stores (Teilgebucht oder Ungültig mit offenen Korrekturen) samt Positionen, Korrekturen und altem Beleg (seit 06.12.2026); `[Process] JTL Voucher (Leftovers)` tut dasselbe nur für `Lieferungen` und `Lieferpositionen` (seit 14.11.2026). (2) Die Sales App löscht bei „Beleg löschen“ den Beleg und bei „Beleg löschen“ und „Neu zuordnen“ dessen Lieferung (Fehlerhaft) oder Bestandsprüfung (Ungültig), nur ohne Positionen, ohne anderen Beleg, ohne Umsatz und Auszahlung (Bedingungen: `references/airtable/belege.md`, „🟢 App-Zugriff“).
3. **Make-/Formel-Felder sind unantastbar.** Was Make auflöst oder per Name matcht, gehört Make/den Formeln, nicht der Hand. **Umgekehrt gehört in `Bestandsprüfungskorrekturen` nur `IST` der Hand:** Make legt die Zeile mit `SOLL` und `Grund` an und lässt `IST` leer; `IST` setzt der Vertriebler der Prüfung oder die Verwaltung in der Sales App (oder Joscha in Airtable). `SOLL` ändert niemand, `Verworfen` setzt nur Make (seit 06.12.2026).

→ `references/operations.md` (Wächter-Views, ein Bearbeiter, keine Testbase)

---

## Wie Geld entsteht

Zwei Geldwerte, an **zwei verschiedenen** Tabellen — das ist die Stelle, an der man sich am leichtesten irrt:

- **Kostenanteil** sitzt auf **`Lieferungen`** und wird **bei der Lieferung** abgezogen (der Vertriebler trägt seinen fairen Anteil an den Warenkosten).
- **Provision** sitzt auf **`Umsätzen`** und wird **bei der Zahlung** gutgeschrieben (Provision auf den bezahlten Store-Umsatz).
- Daraus: **`Saldo = Realprovision − Gutschriften Realprovision − Kostenanteil`**, **`Offen = Saldo − Ausgezahlt`**. Der Saldo nutzt **Realprovision** (Provision auf den *bezahlten* Betrag), nicht die nominale Provision; `Ausgezahlt` = Σ `Auszahlungen.Bezahlt`.
- Alles **brutto gegen brutto** (0 % bei Kleinunternehmern, sonst latente Fehler).
- **250 € ist Betriebs-Policy, kein System-Gate.** Es gibt keine „Auszahlung möglich"-Meldung; die Schwelle steht nur in der Onboarding-Kommunikation.

Die konkreten Formeln stehen **nicht hier**, sondern in der jeweiligen Tabellen-Datei (`references/airtable/lieferungen.md`, `…/umsaetze.md`, `…/vertriebler.md`) — dort live geprüft.

---

## Ereignis → Positionen, und die Make-Kopplung

Jede Geschäftshandlung ist eine **Haupttabelle mit Positions-Kindtabelle**. Die Ereignis-Trias:

**`Lieferungen` · `Bestandsprüfungen` · `Umsätze`** (+ `Gutschriften` mit Positionszeilen, `Auszahlungen` ohne) — je mit Positionszeilen darunter. `Umsätze` enthält nur Rechnungen.

Manche Felder/Tabellen werden von Make aufgelöst oder per Name gematcht. Drei Bruchmodi, nach Sichtbarkeit:

| Änderung | Symptom |
|---|---|
| Feld/Tabelle **umbenannt** | **laut** — 422, `filterByFormula`/Token brechen sofort |
| **Wert/Option** einer Auswahl geändert | **still** — Match schlägt fehl, kein Fehler |
| **Bedeutung** eines Feldes gewandert | **unsichtbar** — rechnet falsch weiter |

→ `references/model.md` (Tabellenrollen, Kopplung im Detail) · `references/tools.md` (die Fallen der Werkzeuge)

---

## Datum ist money-critical

Versioniert wird **ereignisbasiert**: die jüngste Version mit `Gültig ab ≤ Leistungsdatum` gewinnt. Das **Leistungsdatum ≠ Run-Zeitpunkt** — bei rückdatierten Rechnungen fallen sie auseinander, und genau dann muss die richtige (alte) Kondition greifen. Datum-Fallstricke (ISO+Zeitzone = Vortag · EU-`D/M/JJJJ`-Lesefalle · `cellFormat=string`) → `references/model.md`.

---

## Die Szenario-Achse

Alle Make-Szenarien tragen ein **Rollen-Präfix** (nach der Aufgabe, nicht nach dem Auslöser):

`[Sync]` · `[Create]` · `[Process]` · `[Resolve]` · `[Archive]` · `[Dispatch]` · `[Notify]` · `[Maintain]` — `[Scheduled]` ist **bewusst keine** Achse (ein Zeitplan ist ein Trigger, keine Rolle).

`[Process]` orchestriert: Beleg lesen und Store, Vertriebler, Kondition und Positionen auflösen sind in native Subscenarios ausgezogen (`[Resolve]`), das PDF sichert `[Archive]`. Im Worker bleiben Dedup- und Gate-Suchen; mehr Lese- und Rechenlogik dort ist Altbestand, kein Vorbild. Was jede Rolle darf und nicht darf, das Namensschema und die Ausnahmeliste stehen in **[[scenarios]]**, ebenso die Verträge.

**Dispatch — welche reference wofür:**

| Wenn du … | lies |
|---|---|
| die Base liest/änderst, ein Feld/eine Formel anfasst | `references/model.md` + die passende `references/airtable/<tabelle>.md` |
| ein Feld/eine Option **umbenennst** | `references/model.md` §2 — trägt das Feld `🟣 make.com (KEY · …)`, bricht Umbenennen den Match still |
| ein Szenario baust/mappst/debuggst | `references/scenarios.md` (Vertrag) + Live-Szenario per Make-MCP (`scenarios_get(<id>)`) |
| eine Meldung (Sales App oder Stadtkanal) baust/prüfst | `references/notify.md` (Grammatik) + `assets/catalog.md` (Texte) + `references/messages.md` (ausgefüllte Übersicht) |
| an Airtable-/Make-MCP-Eigenheiten scheiterst | `references/tools.md` |
| eine Laufansicht oder unvollständige Ausführung von Make im Browser liest | `references/tools.md` (Abschnitt „Laufansichten im Browser lesen“) + `scripts/make-run-view.js` |
| Idempotenz, Fehlerpfad, Registry, Wächter brauchst | `references/operations.md` |
| Aussagen über Papier-Inhalte machst (was auf einem Beleg steht) | `assets/examples/` (echte Belege, `README.md` mit Tabelle je Belegtyp) |

---

## Annahmen (falsifizierbar — Signal, wann sie kippen)

- **Airtable = SSoT, Live gewinnt.** *Bricht, wenn* ein Szenario einen Geldwert schreibt, der nicht aus einer Airtable-Formel/einem Rollup kommt.
- **Der Nachrichtenkatalog ist die Text-SSoT.** *Bricht, wenn* ein Notify-Modul einen Inline-Text trägt, der nicht im Katalog steht.
- **Ein menschlicher Bearbeiter.** Die Freeze-Invarianten sind nur disziplin-getragen. *Bricht, wenn* ein zweiter Schreiber Zugriff auf Versions-/Ereignistabellen bekommt.

---

## Harte Verbote

- **Make schreibt nie einen berechneten Geldwert** — nur Rohdaten + Links.
- **Make-/Formel-Felder nie von Hand anfassen.**
- **Keine Testbase.** Es gibt nur die Produktivbase.
- **Altstand-Base `appAFFDgesKLltBtd` nie anfassen** (eingefroren).
- **Keine volatile `fld…`-ID/Formel als Fakt in Prosa** (Drift-Firewall).
- **Keine Beschreibungen in der Base außer den Markern** (🟣 Make, 🟢 App): keine Tabellenbeschreibungen, keine Zusatztexte, auch nicht hinter einem Marker. Erklärendes gehört in `references/airtable/<tabelle>.md` (→ `references/model.md` §2).
- **Laufansichten von Make nie als Seitentext oder Bild holen.** Fehlertexte tragen Zugangsdaten (Telegram: Adresse samt Bot-Token). Gelesen wird nur über `scripts/make-run-view.js` (→ `references/tools.md`, Abschnitt „Laufansichten im Browser lesen“).

---

## Verzeichnis

**`references/`** — `model.md` (Datenmodell, Geld, Versionierung, Datum, Steuer) · `scenarios.md` (Szenario-Verträge + Topologie) · `notify.md` (Hub, drei Register, Weg in die Sales App, Renderer-Kontrakt, City-Anker) · `messages.md` (ausgefüllte Nachrichten-Übersicht — Ansicht; Text-SSoT bleibt `assets/catalog.md`) · `tools.md` (Airtable-/Make-MCP-Fallen; Generisches → `global-make-conventions`) · `operations.md` (Idempotenz, Fehlerkonvention, Registry, Wächter-Views) · **`airtable/<tabelle>.md`** (je Tabelle: Zweck · Beziehungen · tragende Felder + datierter Feld-Block).

**`assets/`** — `catalog.md` (Nachrichtenkatalog) · `diagrams/` (`er.html`, `topology.html` — datierte Review-Artefakte) · `examples/` (echte Belege). Szenario-Innereien werden **live** per Make-MCP gelesen (`scenarios_get`) statt als Dump vorgehalten.

**`scripts/`** — `make-run-view.js` (liest Laufansichten und unvollständige Ausführungen von Make im Browser, ersetzt Adressen und Tokens vor der Ausgabe).

**Abgrenzung:** Shopify-Theme → `liftr-*` · City-Marketing/Brand → `selectedleafs-city-content`/`-brand` · generische Make-Mechanik → `global-make-conventions`.
