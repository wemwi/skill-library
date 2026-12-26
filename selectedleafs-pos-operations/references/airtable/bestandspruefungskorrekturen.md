# Bestandsprüfungskorrekturen

`tblXzn31tsDItmQUO` · Kategorie **Antrag** (Kind von [[bestandspruefungen]]; Make und Hand schreiben, keine Geldwerte)

> Feld-Block: **Stand 2026-11-07**, per Airtable-MCP gelesen (Gelesen, Produkt, Buchung am 07.11. entfernt). Verify-live — im Zweifel gewinnt die Base.

## Zweck

Eine Zeile = eine **offene Kratom-Zählzeile** einer Bestandsprüfung, die noch nicht gebucht ist. Der Prüflauf legt sie an, der Vertriebler der Prüfung oder die Verwaltung trägt in der Sales App die Menge ein, `[Process] Manual Action (Inventory Correction)` bucht sie als Position. Ersetzt seit 06.11.2026 das Textfeld `Bestandsprüfungen.Nachtrag`.

## Beziehungen

- **→ `Bestandsprüfung`** (ein Link) — Elternzeile → [[bestandspruefungen]]; dort Rückfeld `Bestandsprüfungskorrekturen`, Anzahl `Offene Korrekturen`, Formel `Unklar`.

## Tragende Felder

- **`ID`** (Formel, Primär) — `{Bestandsprüfung} & " #" & {Position}`. Make schreibt sie nie.
- **`Position`** · **`Artikelnummer`** · **`SOLL`** — schreibt Make. `SOLL` = erwartete Menge laut Rechnungen am Prüftag, nie von Hand geändert. Make löst über die Artikelnummer auf.
- **`IST`** — nie vorbelegt (seit 06.12.2026), setzt die Hand (App oder Airtable). Make leert es nur bei einer Ablehnung.
- **`Grund`** (Langtext) — Zeile 1 im festen Format `<Fall> · gelesen <Zahl oder –> · höchstens <Zahl>`, ab Zeile 2 freier Text. Fall ist eines von sechs Wörtern, die die App **wörtlich** vergleicht: `mehr gezählt` · `keine erwartet` · `schwer lesbar` · `nicht lesbar` · `leer` · `nie geliefert`. `höchstens` = `SOLL` + `Bestände.Verkauft` − `Gutgeschrieben` (nie unter `SOLL`; „nie geliefert“: 0) und ist die Obergrenze für `IST`.
- **`Status`** (Select) — Offen · Gebucht · Abgelehnt · Verworfen. Setzt nur Make; Verworfen, wenn `SOLL` 0 und `IST` 0 ist (nichts zu buchen).

## Ablauf

1. Prüflauf (`[Process] Upload Voucher (Inventory)`, „Decide lines“ decide-1.2.0; die Fakten liefert `[Resolve] Inventory Protocol`): jede unklare Kratom-Zeile → Status Offen mit `SOLL` und `Grund`. Nur bei sauberem Verdikt, nie bei Beleg-Problem.
2. Die Hand setzt an jeder Zeile `IST` und schließt die Prüfung ab (`Korrekturen buchen`) — in der Sales App („Bestandsprüfung klären“, → 🟢 App-Zugriff) oder in Airtable.
3. `[Process] Manual Action (Inventory Correction)` bucht **alles oder nichts** (corrections-2.0.0). Fehlt ein `IST`, bucht er nichts und nennt es im Hinweis der Prüfung. Liegt ein `IST` über der Obergrenze, bucht er nichts, leert dieses `IST`, setzt Abgelehnt und schreibt `Grund` neu. Sonst jede Zeile → Gebucht (oder Verworfen), Prüfung → Abgeschlossen. **Mehrbestand** (IST > SOLL) ergibt eine negative Differenz, der Hinweis an der Prüfung nennt die Gutschrift: „Gutschrift in JTL über: <Sorte> <N> Stück, …“. Regeln im Vertrag → [[scenarios]].

## Fallstricke

- **Doppelte Werte gewollt:** SOLL/IST stehen nach der Buchung in Korrektur und Position. Die Korrektur ist der Antrag, die Position die Buchung (gleiche Prüfung und Sorte). Doppelschutz: Status Gebucht wird nie neu gebucht, je Prüfung und Sorte höchstens eine Position.
- **Mehrbestand nie über SOLL „passend machen“:** SOLL ist die Buchhaltung (geliefert − berechnet). Mehr gezählt heißt zu viel berechnet (→ Gutschrift) oder Lieferung fehlt (→ Lieferung buchen, dann das Protokoll neu hochladen: es ersetzt die unvollständige Prüfung, das SOLL wird neu gerechnet). Die freie Gutschrift legt die Hand in JTL an, eine je Prüfung (→ [[bestaende]]); „Abrechnung offen“ zeigt sie seit 07.11.2026 als negative `Bestände.Differenz` (→ [[bestaende]]).
- Hat die Sorte in der Prüfung schon eine Position: gleiche Zahlen → die Zeile wird nur auf Gebucht gesetzt (heilt einen Abbruch), andere Zahlen → Fehler, nichts gebucht. Eine Position korrigiert man nicht über diese Tabelle.
- **Fall-Wörter und Format der ersten Grund-Zeile nicht ändern**, ohne App (`src/rechnen/korrekturen.ts`), „Decide lines“ und „Parse corrections“ mitzuziehen: Die App zeigt sonst den Rohtext und prüft keine Obergrenze.
- **Status-Optionen nicht umbenennen** (🟣 Options) — Make schreibt und liest die Namen.

## Feld-Block (Stand 2026-11-07)

| Feld | Typ | fld-ID |
|---|---|---|
| ID | formula (Primär; bis zur Umwandlung in der UI Text) | `fldvwF9I9wpXLOLhL` |
| Bestandsprüfung | link → Bestandsprüfungen | `fldcbslFLOvcvXcvR` |
| Position | number | `fldefXAK65EupOXPK` |
| Artikelnummer | singleLineText | `fld3xzVelPCGUyPaZ` |
| SOLL | number | `fldBzSAcIj9XJZjIE` |
| IST | number | `fldX5BxPgpGrHK0Bf` |
| Grund | multilineText | `fld3K6x4LvM9mufmk` |
| Status | singleSelect | `fldTBI0hFpwJyIBQf` |

*Neu ziehen: `list_tables_for_base` → Bestandsprüfungskorrekturen; Formeln via `get_table_schema`.*

## 🟣 Make-Zugriff (Stand 2026-12-26 · 6729541 und 8413130 live gelesen)

Make schreibt **7** Felder und liest **6**. Eines davon matcht Make über den Optionsnamen — es trägt den 🟣-Marker in der Feldbeschreibung der Base.

### Namens-gekoppelt — trägt den 🟣-Marker am Feld

- **`Status`** — 🟣 `make.com (KEY · Options)` · singleSelect · `fldTBI0hFpwJyIBQf`  
  Schreibt Offen (6729541 „Create corrections“) sowie Gebucht, Abgelehnt und Verworfen (8413130); liest alle vier Namen im Code „Parse corrections“.  
  ⚠ Optionsnamen sind eingefroren — Umbenennen bricht den Match still.

### fld-ID-fest — ohne Marker, umbenennungssicher

**Make schreibt:** `Artikelnummer` · `Bestandsprüfung` · `Grund` · `Position` · `SOLL` (6729541 „Create corrections“, REST POST) · `Grund` und `IST` (nur leeren) bei einer Ablehnung (8413130 „Write rejections“, REST PATCH)  
**Make liest:** `Artikelnummer` · `Grund` · `IST` · `Position` · `SOLL` (8413130 „Load corrections“, cellFormat json)

Diese Felder tragen bewusst **keinen** Feld-Marker: Make adressiert sie über die Feld-ID, Umbenennen ist folgenlos. **Löschen oder Umtypisieren bricht Make dagegen sehr wohl.**

## 🟢 App-Zugriff (Stand 2026-12-26 · Code v0.1.365, Marker live gelesen)

- **`SOLL`** · **`IST`** — 🟢 `App (KEY · Name)` · number (Marker seit 28.11.2026; 🟣 tragen sie nicht, Make nutzt die Feld-ID)
- **`Status`** — 🟣 `make.com (KEY · Options)` und 🟢 `App (KEY · Options)` · singleSelect · `fldTBI0hFpwJyIBQf`

**App schreibt** (Vertriebler der Prüfung und Verwaltung): nur `IST`, ganze Zahl 0 bis 9999 oder leer, höchstens die Obergrenze aus `Grund`; nur an Zeilen mit Status Offen, Abgelehnt oder leer und nicht, solange der Haken steht. `SOLL` und Verworfen schreibt sie seit der Klärung vom 06.12.2026 nicht mehr.  
**App liest:** alle acht Felder.

Löschen oder Umtypisieren bricht die App.
