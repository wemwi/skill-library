# Vertriebler

`tbl0ijvzkD7LH2XMM` · Kategorie **Stammdaten** (Geld-Sicht)

> Feld-Block: **Stand 2026-08-15**, aus `list_tables_for_base`. Verify-live — im Zweifel gewinnt die Base.

## Zweck

Der Vertriebler (in Lexware = **Kreditor**). Trägt den **laufenden Saldo** — die Summe, die selectedleafs ihm schuldet.

## Beziehungen

- **→ `Umsätze`** (Provision) · **→ `Gutschriften`** (mindern die Provision) · **→ `Lieferungen`** (Kostenanteil) · **→ `Auszahlungen`** (Ausgezahlt) · **→ `Bestandsprüfungen`**.
- **→ `Stores`** — die von ihm akquirierten Stores (`Stores.Akquise durch`, → [[stores]]).

## Tragende Felder — die Geldkette

- **`Nettoumsatz`** (Rollup ← Umsätze, nur Rechnungen) · **`Kostenanteil`** (Rollup ← `Lieferungen.Kostenanteil`).
- **`Provision`** (Rollup ← `Umsätze.Provision`) — **nominal**, auf den vollen Nettoumsatz. Anzeige.
- **`Realprovision`** (Rollup ← `Umsätze.Realprovision`) — Provision auf den **tatsächlich Bezahlten** Betrag. **Das ist die saldo-relevante Größe.**
- **`Gutschriften Realprovision`** (Rollup ← `Gutschriften.Realprovision`, ohne Storniert, seit 09.11.2026) — mindert den Saldo, sobald eine Gutschrift verrechnet ist.
- **`Ausgezahlt`** (Rollup ← `Auszahlungen.Bezahlt`) — Σ der real überwiesenen Beträge (ohne stornierte Auszahlungen, live 11.11.2026; `Bezahlt` ist bis zur Zahlung 0).
- **`Saldo`** (Formel, €) — **`Realprovision − Gutschriften Realprovision − Kostenanteil`**. ⚠️ nutzt **Realprovision**, nicht die nominale Provision.
- **`Offen`** (Formel, €) — `Saldo − Ausgezahlt`. Der Betrag, der noch aussteht.

## Weitere tragende Felder

- **`Regelbesteuerung ab`** (Datum) — **bestimmt die [[konditionen]]-Version je Beleg:** `[Resolve] Condition` rechnet leer als durchgehend Kleinunternehmer, ein Leistungsdatum am oder nach dem Datum als Regelbesteuerung, und wählt damit `Gültig für`. Kleinunternehmer ⇒ 0 % MwSt. Ein späteres Datum oder ein geleertes Feld rechnet noch nicht verarbeitete Belege der Zwischenzeit wieder mit 0 %.
- **`Besteuerung`** (Select: Kleinunternehmer / Regelbesteuerung) — liest `[Resolve] Condition` **nicht** (live 30.11.2026). Nur `[Create] Salesperson` nutzt es: Pflichtfeld, setzt bei Regelbesteuerung ein leeres `Regelbesteuerung ab` auf das Anlagedatum, wählt die Kondition für die Begrüßung, schreibt die Lexware-Notiz. Die App schreibt beide Felder immer zusammen (→ 🟢 App-Zugriff).
- **`Formularlink`** (Formel) — personalisierter Link auf das „Store anlegen"-Formular; belegt `Stores.Akquise durch` mit `RECORD_ID()` vor und blendet das Feld aus. Wird als `{Formularlink}` im Onboarding-Post ausgegeben. Bricht still, wenn Feld-ID von `Akquise durch` oder die Formular-Page-ID sich ändert.
- `Lexware ID` (Kreditor) · PLZ / Ort / Straße · `E-Mail` (Anmeldung in der Sales App) · `Mobil` · `Hinweis`. *`Telegram Channel ID` (Sales-Channel) am 30.11.2026 gelöscht: Vertriebler bekommen Meldungen nur noch in der Sales App.*
- **`Belege (eingereicht)`** (Link, Rückfeld von `Belege.Upload durch`) — Belege, die dieser Vertriebler über die Sales App hochgeladen hat.

## Fallstricke

- **`Saldo` = Realprovision − Gutschriften Realprovision − Kostenanteil**, nicht `Provision − Kostenanteil`. Die nominale `Provision` ist nur Anzeige; wer damit rechnet, überschätzt den Saldo bei offenen/teilbezahlten Umsätzen.
- `Ausgezahlt` rollt `Auszahlungen.Bezahlt` (real), nicht `Betrag` (beantragt) — Teilzahlungen zählen anteilig.

## Feld-Block (Stand 2026-08-15 · `list_tables_for_base`)

| Feld | Typ | fld-ID |
|---|---|---|
| Name | singleLineText | `fldhDp2HHI6BxjlZq` |
| Nettoumsatz | rollup € | `fldlpCAdVPTGNe5Nw` |
| Provision | rollup € (nominal) | `fldZYmnv1dlLiPpob` |
| Kostenanteil | rollup € | `fldHX32QucLsfDTr0` |
| Saldo | formula € | `fldZO8vJbgbwc5Udj` |
| Ausgezahlt | rollup € (← Ausz.Bezahlt) | `fldI2anszbyAWnqKa` |
| Offen | formula € | `fld3XtirjKm3VUBlw` |
| Realprovision | rollup € | `fldxv77iZbz3QxLJJ` |
| Hinweis | multilineText | `fldr6qhoPrJBK1enZ` |
| Umsätze | link → Umsätze | `fldxfb41lMhPDfWLi` |
| Auszahlungen | link → Auszahlungen | `fldD62ahzQlCCgwem` |
| Lieferungen | link → Lieferungen | `fldKQgIZ3NBsG1Xrx` |
| Bestandsprüfungen | link → Bestandsprüfungen | `fldZKAy9qPLA15BPl` |
| Besteuerung | singleSelect | `fldBcufVGhXAdxJHS` |
| Postleitzahl | number | `fldvsm8IZnzVQWJae` |
| Ort | singleLineText | `fldTfEX0YglBq8alh` |
| Straße / Nr. | singleLineText | `fldnwZ7yZ8A8B5yGt` |
| Lexware ID | singleLineText | `fldIP42qOvkdnnzHH` |
| Regelbesteuerung ab | date | `fldF4idsFUiCgAX1A` |
| Stores | link → Stores (Akquise durch) | `fldkydrhcYuCqb4lq` |
| Formularlink | formula | `flddGkcgwdmCvBEXF` |
| Realprovision (Rollup) | rollup € | `fldxv77iZbz3QxLJJ` |
| Stores 2 | link (Nachtrag 2026-11-02) | `fldYhWQgzt1WTTnCn` |
| Gutschriften | link → Gutschriften (Nachtrag 2026-11-09) | `fldvABXCWaAHAJrcR` |
| Gutschriften Realprovision | rollup € (Nachtrag 2026-11-09) | `fldzGvvhhMa9Zece4` |
| E-Mail | email (Nachtrag 2026-11-30) | `fldtGhO8cOB72yKdG` |
| Mobil | phoneNumber (Nachtrag 2026-11-30) | `fldnI0TSqjFZtcqca` |

*Neu ziehen: `list_tables_for_base` → Vertriebler; Formeln via `get_table_schema`.*

## 🟣 Make-Zugriff (Stand 2026-08-21 · Live-Scan aller 17 Szenarien)

Make schreibt **3** Felder und liest **12** (Nachtrag 2026-11-02: `Stores`, `Stores 2` über „Load salespeople“, seit 12.11.2026 in 8329417 (vorher 6729541); `Name` liest dieselbe Stelle). 2 davon matcht Make über den Klartext-Namen — sie tragen den 🟣-Marker in der Feldbeschreibung der Base und dürfen nicht umbenannt werden.

### Namens-gekoppelt — trägt den 🟣-Marker am Feld

- **`Lexware ID`** — 🟣 `make.com (KEY · Name)` · singleLineText · `fldIP42qOvkdnnzHH`  
  Kontakt → Vertriebler. Szenarien: 6872775.  
  ⚠ Umbenennen bricht den Match still (kein Fehler, kein Log).
- **`Name`** — 🟣 `make.com (KEY · Name)` · singleLineText · `fldhDp2HHI6BxjlZq`  
  LOWER(TRIM({Name})) Match. Szenarien: 6633991, 8473461 (`[Resolve] Salesperson`; 6729541 liest `Vertriebler` seit 12.11.2026 nicht mehr selbst, geprüft 15.11.2026). Seit 28.11.2026 auch 6821121 („Read all salespeople“, Namensprüfung mit `norm` aus 8473461, → [[scenarios]]).  
  ⚠ Umbenennen bricht den Match still (kein Fehler, kein Log).

### fld-ID-fest — ohne Marker, umbenennungssicher

**Make schreibt:** `Hinweis` · `Regelbesteuerung ab`  
**Make liest:** `Besteuerung` (nur 6821121) · `Formularlink` · `Offen` · `Ort` · `Postleitzahl` · `Regelbesteuerung ab` (8473461, als `regular_from` an `[Resolve] Condition`; Nachtrag 2026-11-30) · `Stores` · `Stores 2` · `Straße / Nr.`

*`Telegram Channel ID` las nur der Notify-Hub 6862968; Feld am 30.11.2026 gelöscht, der Hub liest es seit dem Import „Aufräumen“ (30.11.2026) nicht mehr.*

Diese Felder tragen bewusst **keinen** Feld-Marker: Make adressiert sie über die Feld-ID, Umbenennen ist folgenlos. **Löschen oder Umtypisieren bricht Make dagegen sehr wohl.**

### Webhook-Scope (`[Maintain] Airtable Webhooks`, 6830404)

Der Airtable-Webhook lauscht per `watchDataInFieldIds` auf: `Name` · `Straße / Nr.` · `Postleitzahl` · `Ort` · `Besteuerung` · `Regelbesteuerung ab`.

Feld-IDs, kein Namensbezug — Umbenennen unkritisch. Wird eines gelöscht, fällt der Trigger für dieses Feld still aus.

*Ohne jeden Make-Zugriff: 10 von 23 Feldern.*

## 🟢 App-Zugriff (Stand 2026-11-30 · Marker live gelesen)

Marker gesetzt am 28.11.2026. Die App spricht Airtable über Feld-IDs an; Feldliste: `src/config/airtable.ts` (Repo `selectedleafs-app`).

- **`Name`** — 🟣 `make.com (KEY · Name)` und 🟢 `App (KEY · Name)` · singleLineText · `fldhDp2HHI6BxjlZq`
- **`Besteuerung`** — 🟢 `App (KEY · Options)` · singleSelect · `fldBcufVGhXAdxJHS` (die App schreibt und vergleicht Kleinunternehmer und Regelbesteuerung über den Optionsnamen)
- **`Straße / Nr.`** · **`Postleitzahl`** · **`Ort`** · **`Regelbesteuerung ab`** · **`E-Mail`** · **`Mobil`** — 🟢 `App (KEY · Name)`

**App schreibt** (nur Admin-Bereich, seit 28.11.2026): „Vertriebler anlegen“ legt den Datensatz mit `Name`, `Straße / Nr.`, `Postleitzahl`, `Ort`, `Besteuerung`, `Regelbesteuerung ab`, `E-Mail`, `Mobil` an (den Rest macht `[Create] Salesperson`; doppelte E-Mail oder doppelter Name nach `norm` → nichts angelegt) · „Kontakt ändern“ schreibt `E-Mail` und `Mobil` · „Besteuerung ändern“ schreibt `Besteuerung` und `Regelbesteuerung ab` immer zusammen, nur Kleinunternehmer → Regelbesteuerung und das Datum auf denselben oder einen früheren Tag. Der Rückweg zu Kleinunternehmer und ein späteres Datum gehen nur in Airtable.  
**App liest:** dazu `Hinweis` (nur lesend), `Lexware ID` (nur ja/nein vor einer Rechnung), die Geldfelder und Links für Konto und Übersicht.

Löschen oder Umtypisieren bricht die App.
