# Belege

`tbld7UQwDBbq9A8Xk` · Kategorie **Stammdaten** (Dokument-Drehscheibe)

> Feld-Block: **Stand 2026-11-05**, aus `list_tables_for_base`. Verify-live — im Zweifel gewinnt die Base.

## Zweck

Die **Drehscheibe für jedes eingehende PDF.** Jeder Beleg trägt seinen Typ, das PDF und je **einen** Fach-Link in die passende Ereignis-Tabelle. Das `Datum` eines Belegs ist das **Leistungsdatum** des daraus entstehenden Ereignisses.

## Beziehungen (fünf Fach-Links)

- **→ `Umsatz`** (→ [[umsaetze]]) · **→ `Gutschrift`** (→ [[gutschriften]], seit 09.11.2026) · **→ `Lieferung`** (→ [[lieferungen]]) · **→ `Bestandsprüfung`** (→ [[bestandspruefungen]]) · **→ `Auszahlung`** (→ [[auszahlungen]]).

## Klassifikator-Vertrag: `Belegtyp` → Zieltabelle

| Belegtyp | Ziel |
|---|---|
| Übergabeprotokoll | Lieferung (`delivery.booked`) |
| Lieferschein | Lieferung (Eigenbestand, `delivery.note_booked`; erster Lieferschein eines Kommission-Stores stellt `Stores.Modell` um) · seit 05.11.2026 |
| Gutschrift | Gutschrift (`refund.created`), Nummernkreis `RK-` · seit 08.11.2026, ab 09.11. in [[gutschriften]]; legt `[Process] Lexware Voucher (Refund · Store)` an, sobald der Gutschrift ein Beleg fehlt (seit 12.11.2026 auch nach einem Abbruch, vorher nur bei neuer Gutschrift), läuft nicht durch die Inbox |
| Rückholprotokoll | Lieferung (Rückholung, `delivery.returned`) **und** Bestandsprüfung (Rückhol-Prüfung) |
| Bestandsprotokoll | Bestandsprüfung |
| Ausgangsrechnung | Umsatz |
| Eingangsrechnung | Auszahlung (Provisionsrechnung des Vertrieblers) |
| Zahlungserinnerung | Umsatz (Beleg-Link, Mahnstufe) |
| Mahnung | Umsatz (Beleg-Link, Mahnstufe) |
| **Unbekannt** | — → 👉 `task.doctype_unclear` (Belegtyp von Hand setzen) |

## Tragende Felder

- **`ID`** (Formel) — `"BLG-" & RIGHT("00000" & Belegnummer, 5)` (z. B. `BLG-00044`).
- **`Belegtyp`** (Select) — die zehn Typen oben; **`Unbekannt`** löst die Korrektur-Aufgabe aus (Make-String, nicht umbenennen).
- **`Datum`** (EU) — **Quelle des Leistungsdatums**; die Ereignis-Tabellen spiegeln es per Lookup.
- **`Anhang`** (Attachments) — das PDF.
- **`Zuordnung bestätigt`** (Checkbox, 🟢 `App (KEY · Name)`) — der Vertriebler hat den Store in der App bestätigt oder neu zugeordnet. Schreibt nur der Worker (Weg „zuordnen“), liest nur `[Dispatch] Upload Voucher`.
- `Hinweis` (Freitext) · `Belegnummer` (autoNumber) · `Upload durch` (→ Vertriebler) / `Upload zu` (→ Stores) — Herkunft eines Uploads aus der Sales App, keine Fach-Links.
- **`Code`** (langer Text, Marker 🟢 `App (KEY · Name)` und 🟣 `make.com (KEY · Name)`: die App schreibt, Make liest; seit 17.12.2026): je PDF-Seite eine Zeile, der SLP1-Code roh wie gelesen, in Seitenreihenfolge. Der Worker schreibt ihn beim Anlegen nur, wenn **jede** Seite einen Code trägt, sonst bleibt das Feld leer (PDF-Uploads, alte App-Stände). `[Dispatch] Upload Voucher` überspringt bei gefülltem Feld die Seitenlage, `[Resolve] Voucher Header` nimmt Kopfdaten aus dem Code statt aus der KI (→ [[scenarios]]).
- **`Hinweis` = „Wartet auf Kundennummer“** (seit 07.11.2026, Spec `claude/spec-beleg-ohne-kundennummer.md`): fester Wert, den die **Sales App** beim Anlegen setzt, wenn der gewählte Store (`Upload zu`) keine `Stores.ID` hat. Der Beleg ist damit **geparkt** — außerhalb der View „Inbox (make.com)“ (Filter u. a. `Hinweis` leer). Sobald `Stores.ID` gesetzt ist, leert die **Sales App** den Hinweis selbst (seit 01.01.2027, v0.1.366, `geparkteBelegeWeiterleiten`), ältester Beleg zuerst: beim Öffnen der App und täglich um 8 Uhr mit `GET /jobs/stock-check`. Der Beleg rutscht per Feldänderung in die Inbox und läuft wie gewohnt durch `[Dispatch] Upload Voucher`. Von Hand ist nichts zu tun. Die in der Spec geplante Airtable-Automation und die View „Wartet auf Kundennummer“ gibt es nicht und sind nicht mehr vorgesehen. In der App gilt dieser Hinweis nicht als Problem („In Bearbeitung“, löschbar).

## Fallstricke

- **`Datum` ist das Leistungsdatum** — ein falsches Belegdatum wählt die falsche Konditionen-/Preis-Version.
- **„Wartet auf Kundennummer“ ist zeichengenau gekoppelt:** Die Sales App vergleicht den Wert wörtlich (Konstante `BELEG_HINWEIS.wartetAufKundennummer`). Einen geparkten Beleg nicht von Hand freigeben, solange `Stores.ID` leer ist — Make findet sonst keinen Store.
- **Anhang von Hand ersetzt → `Code` leeren** (z. B. zusammengeführtes PDF beim Neuanstoß). Sonst gilt der Code des alten Scans: Seitenlage wird übersprungen und der Kopf aus dem alten Code gelesen.
- Der Belegtyp bestimmt den Fach-Link beim Anlegen — einer je Beleg, nur das **Rückholprotokoll** trägt zwei (Lieferung + Bestandsprüfung).
- **Protokoll-Belege bekommen später den `Umsatz`.** Bestands- und Rückholprotokoll sind die **Vergabeliste** der Rechnungszuordnung: `[Process] Lexware Voucher (Invoice · Store)` hängt die Rechnung an den Protokoll-Beleg der passenden Prüfung; ein Beleg mit `Umsatz` gilt als vergeben (→ [[scenarios]], „Bestandsprüfung zuordnen"). Ein Rückholprotokoll ohne Differenz bleibt ohne Umsatz — es gibt nichts abzurechnen.

## Feld-Block (Stand 2026-11-05 · `list_tables_for_base`)

| Feld | Typ | fld-ID |
|---|---|---|
| ID | formula | `fld7DgKiRjGPJitvf` |
| Datum | date (EU) | `fldPoeEx87w0wF8w9` |
| Belegtyp | singleSelect | `fldKSqryQHeRzUCMd` |
| Anhang | attachments | `fldd3wi6dceGmnppx` |
| Umsatz | link → Umsätze | `fldI5lU4NQ7ymG4d0` |
| Lieferung | link → Lieferungen | `fld3Ca5ejPbG2DVYb` |
| Bestandsprüfung | link → Bestandsprüfungen | `fldbzOIOSaNcwdNAL` |
| Hinweis | multilineText | `fldW8Gk8tDwDoJoJ8` |
| Auszahlung | link → Auszahlungen | `fld0o0yQ9AS4iFYKN` |
| Belegnummer | autoNumber | `fldn5KrXi5x4werVB` |
| Upload durch | link → Vertriebler | `fldS5BmsfqPi5TOdv` |
| Upload zu | link → Stores | `fldPuVFi2iKbf9aeh` |
| Gutschrift | link → Gutschriften (Nachtrag 2026-11-09) | `fldVonEfpTqDOQbM5` |
| Code | multilineText (Nachtrag 2026-12-17) | `fldNOU8mv21uIBNPv` |
| Zuordnung bestätigt | checkbox (Nachtrag 2026-12-26) | `fldSSg5dfKRujzXHP` |
| Kundennummer laut Beleg | singleLineText (Nachtrag 2026-12-26) | `fldmCAxxnKvPTpBnb` |
| Zuordnung | multilineText, 🟣 und 🟢 `KEY · Name` (Nachtrag 2026-12-26) | `fldQvIWLNmQ6Cqfzj` |

*Neu ziehen: `list_tables_for_base` → Belege; Formeln via `get_table_schema`.*

## 🟣 Make-Zugriff (Stand 2026-08-21 · Live-Scan aller 17 Szenarien)

Make schreibt **7** Felder und liest **10** (Nachtrag 2026-11-11: `Anhang`, `Hinweis`; 2026-12-17: `Code`). 4 davon matcht Make über den Klartext-Namen (Nachtrag 2026-11-06: `Bestandsprüfung`) — sie tragen den 🟣-Marker in der Feldbeschreibung der Base und dürfen nicht umbenannt werden.

### Namens-gekoppelt — trägt den 🟣-Marker am Feld

- **`Belegtyp`** — 🟣 `make.com (KEY · Options)` · singleSelect · `fldKSqryQHeRzUCMd`  
  Option als String. Szenarien: 6633991, 6844567, 8392806 (schreibt „Unbekannt", seit 05.11.2026), 8651392 („Find delivery notes (with invoice)“: `{Belegtyp}="Lieferschein"`, seit 19.11.2026).  
  ⚠ Feldname **und** Optionsnamen sind eingefroren — beides bricht den Match still.
- **`Datum`** — 🟣 `make.com (KEY · Name)` · date · `fldPoeEx87w0wF8w9`  
  Dubletten-Match + Vergabeliste-sort. Szenarien: 6633991, 6844567.  
  ⚠ Umbenennen bricht den Match still (kein Fehler, kein Log).
- **`Umsatz`** — 🟣 `make.com (KEY · Name)` · link · `fldI5lU4NQ7ymG4d0`  
  Dubletten-Match. Szenarien: 6844567, 8651392 („Find delivery notes (with invoice)“: `{Umsatz}!=""`, liest die verknüpften Umsätze; nur diese gelten als Eigenbestand-Rechnung, seit 19.11.2026).  
  ⚠ Umbenennen bricht den Match still (kein Fehler, kein Log).
- **`Bestandsprüfung`** — 🟣 `make.com (KEY · Name)` · link · `fldbzOIOSaNcwdNAL` (gesetzt 2026-11-06)  
  Vergabeliste je Store: `FIND("BSP-<Kundennr>-", {Bestandsprüfung}) = 1`, zusammen mit `Belegtyp` (Bestands- oder Rückholprotokoll). Szenarien: 6633991.  
  ⚠ Umbenennen bricht den Match still — die Vergabeliste käme leer zurück, jede Rechnung bliebe unverknüpft.

### fld-ID-fest — ohne Marker, umbenennungssicher

**Make schreibt:** `Anhang` (auch `[Sync] JTL to Airtable`, Upload-Endpunkt; scheitert dieser Upload, löscht 8392806 „Delete document“ den eben angelegten leeren Datensatz wieder, seit 11.11.2026) · `Auszahlung` · `Gutschrift` (8450345 „Create document“, seit 09.11.2026) · `Hinweis`  
**Make liest:** `ID` · `Anhang` · `Hinweis` (6872651 „Read document (by ID)“, Filter „PDF missing“ und „PDF attached“, seit 11.11.2026) · `Code` (6836167 „Code present?“ und „Read header“, seit 17.12.2026)

Diese Felder tragen bewusst **keinen** Feld-Marker: Make adressiert sie über die Feld-ID, Umbenennen ist folgenlos. **Löschen oder Umtypisieren bricht Make dagegen sehr wohl.**

### Webhook-Scope (`[Maintain] Airtable Webhooks`, 6830404)

Der Airtable-Webhook lauscht per `watchDataInFieldIds` auf: `Anhang`.

Feld-IDs, kein Namensbezug — Umbenennen unkritisch. Wird eines gelöscht, fällt der Trigger für dieses Feld still aus.

*Ohne jeden Make-Zugriff: 2 von 10 Feldern (Scan 21.08.; `Upload durch` / `Upload zu` sind jünger und nicht gescannt).*

## 🟢 App-Zugriff: Löschen und Zuordnen (Stand 2026-12-26 · Code v0.1.365)

„Beleg löschen“ löscht den Beleg, „Neu zuordnen“ behält ihn (setzt `Upload zu` und `Zuordnung bestätigt`, `Belegtyp` = Unbekannt, leert den Hinweis bzw. parkt den Beleg bei einem Store ohne Kundennummer; Make läuft neu). Beide löschen zuvor die am Beleg hängende Lieferung (Status Fehlerhaft) oder Bestandsprüfung (Ungültig). Erlaubt für den Vertriebler des Uploads und die Verwaltung, frisch geprüft, nur wenn alles gilt:

- kein Link auf `Umsatz` oder `Auszahlung`,
- der Fach-Datensatz ist Fehlerhaft oder Ungültig, ohne Positionen und ohne anderen Beleg,
- der Beleg ist ein Problem und höchstens 30 Tage alt, oder er wartet auf die Kundennummer.
