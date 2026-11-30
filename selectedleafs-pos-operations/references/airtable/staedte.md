# Städte

`tbleuI57pG71mP6xg` · Kategorie **Stammdaten**

> Feld-Block: **Stand 2026-08-15**, aus `list_tables_for_base`. Verify-live — im Zweifel gewinnt die Base.

## Zweck

Die Stadt — **Träger des öffentlichen City-Telegram-Channels.** Die City-Auflösung läuft `Store.Stadt → Städte.Telegram ID`. Seit 27.11.2026 legt der Admin Städte in der Sales App an (nur `Name`); `[Create] City` bringt sie nach Shopify (→ [[scenarios]]).

## Beziehungen

- **→ `Stadtteile`** (→ [[stadtteile]]) · **→ `Stores`** (→ [[stores]]).

## Tragende Felder

- **`Telegram ID`** (Text) — **die Chat-ID des öffentlichen City-Channels** (`-100…`). Muss gesetzt sein, **bevor** ein Restock-/Store-Post dorthin gehen kann (neuer Kanal = manueller, fail-closed Schritt, siehe [[notify]]). Seit 27.11.2026 im Admin-Bereich der Sales App einzutragen; geht nicht nach Shopify.
- `Name` (Text) — Google-Ortsname, zeichengenau; `[Create] Store` findet die Stadt darüber in Airtable und in Shopify.
- **`Shopify GID`** (Text, seit 27.11.2026) — Kennung des Shopify-Eintrags „City“ (`liftr_city`). Schreibt nur `[Create] City`. Gesetzt = „in Shopify vorhanden“: Filter der View, Anzeige in der App, Sperre in „Store anlegen“ (die App bietet eine Stadt erst mit Kennung an).
- **`Hinweis`** (Langtext, seit 27.11.2026) — Grund einer Ablehnung oder eines Fehlers von `[Create] City`. Leeren = Neuanstoß („Erneut versuchen“ in der App).
- **View „Inbox (make.com)“** (seit 27.11.2026) — `Shopify GID` leer und `Hinweis` leer; Trigger-Scope des Webhooks „Städte Inbox“ → `[Create] City`. Nicht umfiltern oder umbenennen ([[operations]]).

## Fallstricke

- **Kein `Telegram ID` ⇒ kein City-Post** (fail-closed). Den Kanal legt Joscha von Hand an.
- **Keine `Shopify GID` ⇒ keine Stores in dieser Stadt** über die App. Bleibt eine Stadt mit `Hinweis` stehen, lehnt `[Create] City` sie ab oder ist gescheitert: Hinweis lesen, Ursache beheben, „Erneut versuchen“.

## Feld-Block (Stand 2026-08-15 · `list_tables_for_base`)

| Feld | Typ | fld-ID |
|---|---|---|
| Name | singleLineText | `fldD5NSzJjupX7waM` |
| Stadtteile | link → Stadtteile | `fldMW44bgSYNm95uR` |
| Telegram ID | singleLineText (City-Channel) | `fldl5GAsDGTHl8iHL` |
| Stores | link → Stores | `fldeTZ5tmD9bSc1hb` |
| Shopify GID | singleLineText (Nachtrag 2026-11-27) | `fldnTSrpCOqQm9LEW` |
| Hinweis | multilineText (Nachtrag 2026-11-27) | `fldPJSAKWrZHkLUst` |

View „Inbox (make.com)“: `viwVEBHXvVWbOt2uA` (Nachtrag 2026-11-27).

*Neu ziehen: `list_tables_for_base` → Städte.*

## 🟣 Make-Zugriff (Stand 2026-08-21 · Live-Scan aller 17 Szenarien; Nachtrag 2026-11-30)

Make **liest** hier 2 Felder und schreibt bis 27.11.2026 nie in diese Tabelle. Eines davon matcht Make über den Klartext-Namen — es trägt den 🟣-Marker in der Feldbeschreibung der Base und darf nicht umbenannt werden. **Seit 27.11.2026 schreibt `[Create] City` (8848533)** `Shopify GID` und `Hinweis` und liest `Name` und `Shopify GID` (über die Feld-ID, live 30.11.2026).

### Namens-gekoppelt — trägt den 🟣-Marker am Feld

- **`Name`** — 🟣 `make.com (KEY · Name)` · singleLineText · `fldD5NSzJjupX7waM`  
  formulaCity aus M10. Szenarien: 6820980.  
  ⚠ Umbenennen bricht den Match still (kein Fehler, kein Log).

### fld-ID-fest — ohne Marker, umbenennungssicher

**Make schreibt:** `Shopify GID` · `Hinweis` (8848533, seit 27.11.2026)  
**Make liest:** `Telegram ID` · `Name` · `Shopify GID` (8848533)

Diese Felder tragen bewusst **keinen** Feld-Marker: Make adressiert sie über die Feld-ID, Umbenennen ist folgenlos. **Löschen oder Umtypisieren bricht Make dagegen sehr wohl.**

### Webhook-Scope (`[Maintain] Airtable Webhooks`, 6830404, seit 27.11.2026)

Der Webhook „Städte Inbox“ lauscht per `watchDataInFieldIds` auf `Name`, Scope View „Inbox (make.com)“, nur `add`. `Shopify GID` und `Hinweis` stehen bewusst nicht darin (Write-Back von `[Create] City`).

*Ohne jeden Make-Zugriff: 2 von 6 Feldern (`Stadtteile`, `Stores`).*

## 🟢 App-Zugriff (Stand 2026-11-30 · Marker live gelesen)

- **`Name`** — 🟣 `make.com (KEY · Name)` und 🟢 `App (KEY · Name)` · `fldD5NSzJjupX7waM`
- **`Telegram ID`** — 🟢 `App (KEY · Name)` · `fldl5GAsDGTHl8iHL`
- **`Hinweis`** — 🟢 `App (KEY · Name)` · `fldPJSAKWrZHkLUst`

**App schreibt** (Admin-Bereich): „Stadt anlegen“ legt den Datensatz nur mit `Name` an (Name von Google, frisch auf Doppelte geprüft) · Abschnitt „Telegram“ › „Ändern“ schreibt `Telegram ID` · „Erneut versuchen“ leert `Hinweis` (ist er schon leer, setzt die App ihn kurz und leert ihn wieder).  
**App liest:** `Name`, `Shopify GID` (Sperre in „Store anlegen“, ohne Marker), `Hinweis`, `Stores`, `Stadtteile`.

Löschen oder Umtypisieren bricht die App.
