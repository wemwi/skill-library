# Benachrichtigungen (Sales App und Stadtkanäle)

> Quelle: `[Notify] Telegram Channels` (Szenario **6862968**), live gelesen **Stand 2026-08-14**; Eingänge, Router und Fehlerwege **Stand 2026-11-12**; Wege in die Sales App, Router und Landkarte **Stand 2026-11-30** (live gegen den Import „Aufräumen“ gelesen, alle Module gleich); Verlauf, Störungs-Felder im Body und Renderer **Stand 2026-12-15** (Landkarte live gelesen, letzte Änderung 15.12.2026 14:42 UTC, Bau make-library PR 16, `changes/2026-12-15-selectedleafs-mitteilungs-blaetter/src/hub.js`). Der Name des Szenarios ist geblieben, obwohl Operations und Vertriebler nichts mehr über Telegram bekommen. Die **Meldetexte** stehen ausschließlich im `assets/catalog.md` (Text-SSoT) — hier steht die **Mechanik**, nicht die Wortlaute.

## Zweck & Form

**Ein zentraler Hub**, alle Szenarien „klingeln" per **`StartSubscenario`** (on-demand child). Fünf Eingaben, nur `key` ist Pflicht:

- **`key`** — der Meldeschlüssel (z. B. `delivery.booked`). Pflicht.
- **`id`** — Record-ID des Fachdatensatzes (optional; leer ⇒ Meldung nur aus `ctx` und `tokens`).
- **`ctx`** — JSON-Text mit Zusatzwerten, die nicht in der Base stehen (optional).
- **`tokens`** — dieselben Zusatzwerte als Liste aus `name` und `value`, ohne JSON (optional, seit 12.11.2026).
- **`task_key`** — Schlüssel der Aufgabe, die zum Ereignis in `key` gehört: Ereignis und Aufgabe in einem Lauf (optional, seit 12.11.2026).

Der Hub liest selbst nach und rendert — der Aufrufer liefert nur Schlüssel, ID und Zusatzwerte. **Unbekannter `key`** wird nie verworfen, sondern geht roh als `key: "error.hub"` an Operations in der Sales App (Thema 🛑 Störungen, seit 29.11.2026; vom 12.11. bis 29.11.2026 in das Telegram-Thema 584): Ein falscher Schlüssel ist eine Störung. Aufrufe mit nur `key`, `id`, `ctx` laufen unverändert. *Stand 12.11.2026: `tokens` senden die Störungsmeldungen von acht Szenarien, `task_key` fünf Worker (Listen in den nächsten beiden Abschnitten).*

### `tokens` — Platzhalter ohne JSON

- Die Liste liegt **über** dem gelesenen `ctx`: Bei gleichem Namen gewinnt `tokens`. Ohne `tokens` bleibt `ctx`, wie er gelesen wurde.
- Gedacht für Störungsmeldungen: Ein Fehlertext mit Anführungszeichen oder Zeilenumbruch braucht keinen Code-Schritt mehr, der JSON baut. Der Aufrufer trägt Name und Wert im Aufruf-Modul ein.
- Werte kommen als **Text** an. Leer heißt nicht gesetzt (`{leer …}` / `{gesetzt …}`); ein Wahrheitswert gehört weiter in `ctx`.
- Ein Eintrag ohne Namen zählt nicht, der Lauf bricht daran nicht ab (`name` ist deshalb kein Pflichtfeld).
- Ein kaputter `ctx` bricht „Map event“ weiter ab (`JSON.parse` ohne Fang). Wer nur `tokens` schickt, ist davon frei.
- **Wer `tokens` sendet (seit 12.11.2026, mit `[Sync] Shopify to Airtable` seit 13.11.2026 39 Aufrufe, mit `[Dispatch] JTL Voucher` seit 14.11.2026 43, seit 15.11.2026 44):** `[Maintain] Store New Flag` (2), `[Sync] Google Places to Shopify` (seit 15.12.2026 abends 4; die Störung hinter dem Filter „Write rejected“ und `sync.stores` lesen weiter `ctx` aus „Build report“, live gezählt 15.12.2026), `[Sync] JTL to Airtable` (1), `[Create] Salesperson` (seit 15.12.2026 8: `error.sync_aborted` mit Verlauf `vertriebler`; `error.lexware_orphan` und `error.salesperson_failed` sind entfallen), `[Create] Store` (seit 15.12.2026 abends 27: 26 × `error.sync_aborted` mit Verlauf `store`, 1 × `error.store_failed`; `error.store_partial` ist entfallen; live gezählt 15.12.2026), `[Sync] Airtable to Shopify` (8), `[Dispatch] Upload Voucher` (6), `[Dispatch] JTL Voucher` (4), `[Dispatch] Lexware Voucher` (1), `[Sync] Shopify to Airtable` (8: je Lesemodul eine und seit 15.11.2026 die Störung am Ende des Laufs für Schreibfehler und Übersprungenes, Werte aus „Build report“; `sync.products` liest weiter `ctx` aus „Build report“), `[Create] City` (8, seit 27.11.2026: `error.sync_aborted` an jedem Fehlerweg und bei Ablehnung, ohne Warten, live gezählt 30.11.2026), `[Maintain] Critical Stock Check` (4, seit 20.11.2026: `inventory.critical` mit Sorte, Reichweite, Weitere und dreimal `error.sync_aborted`, live gezählt 30.11.2026). Seit 06.12.2026 senden beide Verteiler je zwei mehr (`error.sync_aborted` mit Stufe `[Archive] Voucher` und „Note page problem“), live gezählt 06.12.2026: `[Dispatch] Upload Voucher` 12, `[Dispatch] JTL Voucher` 10. Der Code-Schritt „Build error context“ vor diesen Aufrufen ist entfallen, die Meldetexte sind gleich geblieben. Mit Code-Schritt und `ctx` bleibt `[Dispatch] Manual Action` (1): „Build error context“ baut dort auch die Zeile für `Bestandsprüfungen.Hinweis`. Die Ausnahme ist entschieden (14.11.2026), kein Umbau. **Seit 15.12.2026** senden die Fehlerwege aller 15 Sender des Mitteilungs-Baus `error.sync_aborted` über `tokens` mit `Szenario`, `Szenario-ID`, `Stufe`, `Verlauf`, `Fehlerschritt` und `Daten` (dazu je Weg weitere Werte); welcher Sender welche Wege hat → [[scenarios]], Abschnitt „Fehlerwege der Sender“. Seit dem Abend des 15.12.2026 (make-library PR 19) dazu `[Process] Lexware Payment (Invoice · Salesperson)` (6, ohne Verlauf, `Daten` mit den drei Eingängen) und in `[Dispatch] Lexware Voucher` der Weg „Invoice with RK number“ (`Szenario`, `Stufe` „Belegart“, `Fehler`, ohne `Szenario-ID`: in der App nur „Erledigt“).
- **Werte am Aufruf-Modul:** fester Text, ein Ausdruck oder beides gemischt. Ersatzwert für einen leeren Fehlertext: `{{ifempty(<Modul>.error.message; "unbekannt")}}`. Text nur, wenn ein Wert da ist: `{{if(<Wert>; "<Text>"; "")}}` (so entsteht der Record-Link in `[Create] Store`). Beides am 12.11.2026 mit einer Prüfkopie gegen den Hub geprüft: leerer Wert, fehlender Wert, Anführungszeichen, Zeilenumbruch, Backslash.
- **Form am Aufruf-Modul (Blueprint):** `mapper.data.tokens` ist eine Liste aus `{ "name": …, "value": … }`; in `metadata.expect` steht der Eingang als `type: array` mit `spec: [name, value]`. Der Editor nimmt die Form beim Import an und zeigt die Einträge als „Item 1 …“ (geprüft 12.11.2026).
- Im Interface steht der Eingang als `type: array` mit `spec: [name, value]`. Diese Listenform führt Make selbst (wie `lines` an `[Resolve] Product Variants`); `validate_scenario_interface` der Make-Anbindung lehnt sie trotzdem ab. Das Interface deshalb nach einem Import am zurückgelesenen Stand prüfen (`scenarios_interface`), nicht an dieser Prüfung.

### `task_key` — Ereignis und Aufgabe in einem Lauf

- Der Hub liest den Datensatz **einmal** (über die Zeile des Ereignisses) und sendet die Aufgabe als **zweite Meldung**: nur Operations (Weg „Send second message to app“, Schlüssel der Aufgabe), Vorlage = `text` der Aufgabe, gerendert mit den Feldern und Lesungen des Ereignisses.
- Gültig ist ein `task_key`, wenn er in der Landkarte steht, mit `task.` beginnt, `key` bekannt ist und beide zur **selben Tabelle** gehören. Sonst geht der Rohtext „⁉️ Aufgabe nicht gesendet“ mit Grund, `key` und `id` als `error.hub` an Operations (Thema 🛑 Störungen), auch wenn der Fachdatensatz fehlt. Das Ereignis selbst bleibt davon unberührt.
- Leer heißt: keine zweite Meldung. Der Aufrufer setzt `task_key` fest oder über seine Zusatzbedingung (z. B. nur beim Übergabeprotokoll).
- Eine gültige Aufgabe ohne Fachdatensatz wird wie das Ereignis nicht gesendet.
- **Neue Aufgabe für `task_key`:** Sie braucht dieselbe Feldzuordnung (`felder`, `vfelder`, `sfelder`) und dieselben Link-Felder wie ihr Ereignis; die `geld`-Liste des Ereignisses gilt auch für die Aufgabe. Für alle 45 Verbindungen aus Schlüssel und Aufgabe gleicher Tabelle ist am 12.11.2026 per Test belegt: Die zweite Meldung ist wortgleich mit der Aufgabe allein.
- **Wer `task_key` sendet (seit 12.11.2026):** `[Process] Lexware Voucher (Refund · Store)` (Aufruf „refund.settled“ mit `task.jtl_refund`, seit 13.12.2026 nur ohne `Gutschriften.Verrechnet mit`) · `[Process] Upload Voucher (Delivery)` (Aufruf „delivery.*“ mit `task.jtl_stock`, auch bei reiner Ausstattung) · `[Process] Upload Voucher (Return)` (Aufruf „inventory.checked“ mit `task.jtl_inventory_date`, Aufruf „delivery.returned“ mit `task.jtl_return`, beide fest). · `[Process] Lexware Voucher (Invoice · Store)` (beide Aufrufe „invoice.*“ mit `task.jtl_payment`, nur bei echter Zahlung; der ctx trägt zusätzlich `Zahldatum` und seit 21.12.2026 `Zahlbetrag`, Ausgang `zahlbetrag` von „Set payment“) · `[Process] Lexware Payment (Invoice · Store)` (seit 21.12.2026 eigener Aufruf „task.jtl_payment“ nur als `key`, bei Teilzahlung mit mehr Geld als `Gezahlt brutto` vorher; ctx `Zahldatum`, `Zahlbetrag` = neues Geld) · `[Process] Upload Voucher (Inventory)` (Aufruf „inventory.checked“ mit `task.jtl_inventory_date`, fest). · `[Maintain] Partner Tier Check` (Aufruf „store.tier_reached“/„store.tier_adjusted“ mit `task.partner_tier`, fest; seit 18.11.2026). · `[Process] Lexware Voucher (Refund · Store)` (Aufruf „refund.created“ mit `task.jtl_inventory_count`, nur bei `Stores.Modell` = Kommission, gelesen aus „Read store (by ID)“; seit 18.11.2026). Der zweite Aufruf des Hubs samt „Skip notify error“ ist dort entfallen, die Meldetexte sind gleich geblieben. Damit sendet kein Worker mehr Ereignis und Aufgabe in zwei Aufrufen.
- **Zusatzbedingung als Ausdruck:** Trug die Aufgabe einen eigenen Filter, wird er zum Ausdruck am Eingang. In `(Delivery)` wurde aus dem Filter „Protocol only“ (`4.result.kind` ungleich „Lieferschein“) `{{if(4.result.kind = "Lieferschein"; ""; "task.jtl_stock")}}`; der leere Text kommt als leeres `task_key` an. Über alle Fälle (Lieferschein, Übergabeprotokoll, nur Ausstattung, Belegart leer) am 12.11.2026 per Test gegen den Filter belegt. Im Rechnungs-Worker wurde aus den Filtern „Real payment“ und „Payment changed“ `{{if(500.voucher_status = "voided"; ""; if(contains(map(100.body.paymentItems; "paymentItemType"); "irrecoverableReceivable"); ""; "task.jtl_payment"))}}`. Die Aufgabe trug dort einen eigenen ctx (`Zahldatum`); er steht jetzt im ctx des Ereignisses, dessen Text ihn nicht liest.
- **Form am Aufruf-Modul (Blueprint):** `mapper.data.task_key`. Trägt das Modul eine Eingabenform (`metadata.expect`), steht der Eingang dort als `{ "name": "task_key", "type": "text", "required": false }`; ohne Eingabenform liest der Editor sie aus dem Interface des Hubs. Beide Formen hat der Editor am 12.11.2026 beim Import angenommen.
- **Preis des einen Laufs:** Scheitert der Aufruf oder der Hub vor dem Senden, fehlen Ereignis und Aufgabe zusammen statt einzeln. Beide Sendeschritte parken und wiederholen.

## Drei Register / Channels

Welcher Text im Meldesatz **gesetzt** ist, entscheidet über den Empfänger:

| Register | Ziel | Weg | Verbindung |
|---|---|---|---|
| **`text`** | Operations (Admin in der Sales App) | `POST /hooks/notify` mit `an: "operations"` | „selectedleafs-app · Notify“ |
| **`vtext`** | Vertriebler (Sales App) | `POST /hooks/notify` mit `vertriebler` = Record-ID | „selectedleafs-app · Notify“ |
| **`ctext`** | City (öffentlich, Telegram) | Chat `Stores.Telegram ID` (aus der Stadt) | „Telegram Bot · Broadcast“ (9307335) |

**Historie:** Bis 29.11.2026 ging `text` an den Telegram-Chat „Operations“ (Forum mit vier Themen, Verbindung „Telegram Bot · Operations“), bis 30.11.2026 `vtext` zusätzlich an den Telegram-Kanal des Vertrieblers (Feld `Vertriebler.Telegram Channel ID`, Verbindung „Telegram Bot · Sales“; `vtext` geht seit 20.11.2026 auch in die App). Feld, Wege und beide Verbindungen sind gelöscht. Telegram bleibt nur für die Stadtkanäle.

**Themen in der App:** Das Thema wird nicht gesendet, die App leitet es aus dem Schlüssel ab: `task.*` 👉 Aufgaben · `error.*` 🛑 Störungen · `sync.*` ⚙️ System · alles andere 📥 Vorgänge. `topic` und `topic2` der Landkarte (586 Vorgänge · 585 Aufgaben · 584 Störungen · 583 System, die alten Telegram-Themen) sind nur noch Doku. Push je Thema stellt der Admin in der App ein (Startwerte: an für Aufgaben und Störungen, aus für Vorgänge und System). Aufgaben haben in der App „Erledigt“ und stehen offen unter „Zu erledigen“, bis sie erledigt sind.

**Router „Split by channel“ (5 Wege, `builtin:BasicRouter`, Stand 30.11.2026):** „Send ops to app“ (Filter „Ops message“, Body `ops_body`) · „Send photo to city channel“ (`SendPhoto`, wenn `foto` gesetzt) · „Send text to city channel“ · „Send second message to app“ (Filter „Second message“, Body `ops2_body`: die Aufgabe zu `task_key` oder ihr Rohtext) · „Send to app“ (Filter „App message“, Body `app_body`: Vertriebler). Die drei Wege in die App nutzen dasselbe HTTP-Modul (POST `https://sales.selectedleafs.com/hooks/notify`, JSON-Text als Body) mit der Verbindung „selectedleafs-app · Notify“. Geschaltet über explizite Flaggen (`ops`/`city_foto`/`city_text`/`ops2`/`app`), nicht über Leerstring-Vergleiche.

### Weg in die Sales App (`POST /hooks/notify`)

- **Bodies** baut «Build text» fertig als JSON-Text (der Text trägt Zeilenumbrüche und Anführungszeichen):
  - Vertriebler (`app_body`, seit 20.11.2026): `{ key, id, tabelle, vertriebler, store, text }`. Nur wenn `vtext` gesetzt, der Vertriebler gefunden und der Fachdatensatz da ist.
  - Operations (`ops_body`, seit 29.11.2026): `{ key, id, tabelle, store, an: "operations", text }`. `id` nur als Record-ID, sonst leer; `tabelle` nur mit `id`.
  - **Seit 15.12.2026** trägt `ops_body` bei bekanntem Schlüssel zusätzlich `szenario` (Zahl aus ctx `Szenario-ID`, nur wenn größer 0) und `daten` (ctx `Daten`: JSON-Objekt oder JSON-Text, höchstens 2 KB, sonst weggelassen; z. B. `{"wiederholung":60}` oder die Eingaben für einen Neustart). `tabelle` fällt ohne Tabelle der Landkarte auf ctx `Tabelle` zurück (Meldungen, deren Datensatz der Sender bestimmt). Die App zeigt eine Störung erst, wenn dieselbe Meldung öfter kam als `daten.wiederholung` oder die unvollständige Ausführung offen bleibt, und baut daraus ihre Knöpfe (Vertrag: Repo `selectedleafs-app`, `docs/api.md`). Bei `wiederholung` 0 (dauerhafter Fehler) verwirft der Knopf den geparkten Lauf und startet neu, wenn es einen Neustart gibt (Datensatz-Weg oder `daten` mit Eingaben), sonst setzt er fort (seit 15.12.2026 abends, `src/api/beheben.ts`, PR 339).
  - Zweite Meldung (`ops2_body`): dieselbe Form mit dem Schlüssel der Aufgabe.
- **Rohtexte** (unbekannter Schlüssel, nicht zuordenbares `task_key`) gehen als `key: "error.hub"` ohne `id`, `tabelle`, `store`. «Map event» escaped dafür die Werte aus dem Aufruf (HTML, sonst entfernt die App Folgen wie `<c>` als Tag) und liefert das Text-Flag `bekannt` (`'1'` Schlüssel in der Landkarte, `'0'` Rohtext; leer zählt als Rohtext, damit nie ein ungültiger Schlüssel an die App geht). «Build text» kürzt Rohtexte auf 3000 Zeichen, ohne angeschnittene Entity, angeschnittenes Tag oder halbes Emoji am Schnitt.
- **Ausgaben von «Build text»:** `text`, `vtext`, `ctext`, `cchat`, `foto`, `ops`, `city_foto`, `city_text`, `text2`, `ops2`, `app`, `vid`, `sid`, `app_body`, `ops_body`, `ops2_body`. `ctx['PDF-URL']` liest der Hub seit 30.11.2026 nicht mehr; ein Sender darf es weiter schicken.
- **Worker der App:** kürzt jeden Operations-Text auf 4096 Bytes (kein Fehler) und nimmt Operations-Anfragen bis 1 MB an. Für Vertriebler gelten Text höchstens 4096 Bytes, Anfrage höchstens 16 kB und nur die 24 Schlüssel der App (`MELDUNGEN` in `src/config/app.ts`, Repo `selectedleafs-app`); sonst 400, und der Lauf parkt („Retry + park“). Dieselbe Meldung (Schlüssel, `id`, Empfänger, Text) innerhalb von 24 Stunden speichert die App nur einmal. Vertrag: `docs/api.md` im Repo `selectedleafs-app`, Abschnitt `POST /hooks/notify`.
- **Beschreibung und Hilfetexte** im Interface des Hubs nennen die App (seit 30.11.2026).

## Die Ereignis-Landkarte (Modul 2 „Map event“)

Reine **Daten**, kein Code: eine Zeile je `key` mit `topic · tabelle · vertrieblerFeld · storeFeld · foto · saldo · felder/vfelder/sfelder · text/vtext/ctext`, seit 15.12.2026 bei Störungen dazu `verlauf` (→ „Verlauf eines Laufs“ unten). Navigation:

- **`vertrieblerFeld`** = Link-Feld auf Vertriebler · `'*'` = der Fachdatensatz **ist** der Vertriebler.
- **`storeFeld`** = Link-Feld auf Stores · `'*'` = der Fachdatensatz **ist** der Store.
- **`saldo`** = `created` | `settled` — Vergleichsart für `{Saldoabruf}`.
- **`verlauf`** = Name einer Variante aus der Konstante `VERLAUF` im selben Modul · `'*'` = der Name kommt aus ctx `Verlauf` (so bei `error.sync_aborted`, das jeder Sender mit seinem Verlauf schickt).

## Der Renderer (Modul 6 „Build text“)

Ein generischer Renderer für alle drei Register. **Geldwerte werden nur formatiert, nie gerechnet.**

- **Token-Auflösung in Reihenfolge:** `felder` (Fachdatensatz) → `vfelder` (Vertriebler) → `sfelder` (Store) → `ctx`.
- **Spezial-Token:** `{abs X}` (Betrag ohne Vorzeichen — Rückholungen buchen negativ) · `{Vorname}` (erstes Wort aus Vertriebler) · `{Maps-URL}` (aus Store-Name + `Google Place ID`) · `{Saldoabruf}` (Vergleich Betrag ggü. Offen: `created` → Betrag ≥ Offen; `settled` → Betrag ≥ Offen + Betrag → »Voller Saldo« / »Teilbetrag«) · `{Skonto}` (seit 20.11.2026: `Umsätze.Status` Bezahlt und `Gezahlt brutto` unter `Bruttobetrag` → gesetzt; nur für `{gesetzt Skonto}`, kein Feld, kein Geldwert) · `{Heute}` (seit 15.12.2026: heutiges Datum, Zeitzone Europe/Berlin, Eingang `heute` von „Build text“).
- **Zeilen-Modifier** (am Zeilenanfang): `{leer FELD}…` (Zeile nur wenn leer — Vorbehaltszeilen) · `{gesetzt FELD}…` (Zeile nur wenn gefüllt). Zeilen, deren Token alle leer bleiben, fallen weg; leere ` · `-Segmente lösen sich auf. **Klammer ohne Wert** (seit 15.12.2026): Eine Klammer „ (…)“, deren Token alle leer bleiben, fällt samt Leerzeichen davor weg („Stufe: Silber (vorher {Vorher})“ → „Stufe: Silber“); eine Klammer ohne Token bleibt.
- **Store-Feldsatz `S`** der Landkarte (für `sfelder`): seit 15.12.2026 auch `{Kundennummer}` = Feld `Stores.ID` (JTL-Nummer).
- **Formatierung:** Euro `1.234,56 €` · ISO-Datum → `TT.MM.JJJJ` · HTML-Escaping · **Betreffzeile (Zeile 1) generell fett** — kein Template trägt `<b>` in Zeile 1.

### Verlauf eines Laufs (Störungen, seit 15.12.2026)

Eine Störung zeigt unter ihrem Text, wie weit der Lauf kam (`error.sync_aborted`, `error.store_failed`, `error.return_failed`; dazu die Aufgabe `task.jtl_refund_fix`). Nur im Operations-Text, nie für Vertriebler oder Stadtkanal.

- **„Map event“** wählt die Variante (Zeile `verlauf`, bei `'*'` ctx `Verlauf`) und liefert `verlauf` (die Schritt-Vorlagen, eine je Zeile) und `fehlerschritt` (ctx `Fehlerschritt`, sonst der Standard `fehler` der Variante). Eine Variante kann den Datensatz der Zeile ersetzen (`datensatz`: `tabelle`, `storeFeld`, `sfelder`, `geld`), so zeigt `error.sync_aborted` am Store, am Beleg oder an der Rechnung dessen Felder, und Kacheln an den Text hängen (`kacheln`).
- **Schritt-Vorlage:** `Titel: in Dienst; Modul › Datensatz › Ziel (Datum) 📄`. Dienste: JTL, Lexware, Airtable, Shopify, Google, LocationIQ, Telegram, Sales App, nie Make. `!` vorn = Auslöser oder Vorlauf, immer ✓. `{gesetzt X}`/`{leer X}` vorn wie in Vorlagen. `📄` am Ende = der Schritt öffnet das PDF des Belegs.
- **„Build text“ setzt die Zustände:** Schritte vor dem Fehlerschritt ✓, er selbst ✗, danach ○. Ein Datum steht nur an ✓; ein ✓ ohne eigenes Datum (und ohne `!`) lief in diesem Lauf und bekommt die Uhrzeit des Laufs, „(11:00)“ (Eingang `jetzt` an „Build text“, `HH:mm` Europe/Berlin; seit 15.12.2026 abends, Joscha 17:45, die App liest sie seit selectedleafs-app PR 339; bis dahin „({Heute})“). Leere Pfadteile am Ende fallen weg. Kennt die Variante den Fehlerschritt nicht, folgen auf die `!`-Schritte nur „✗ <Fehlerschritt>“. **Ohne Fehlerschritt kein Verlauf.**
- **Text der Störung:** Kopf, Kacheln, Leerzeile, Verlauf. Grund, Folge und 👉 tragen Störungen mit Verlauf nicht mehr, die Knöpfe baut die App.
- Varianten, Schritte und Kacheln stehen im `assets/catalog.md` („Verläufe“), welcher Sender welche Variante schickt in [[scenarios]].

### Zwei-Lese-Mechanik (wichtiger Fallstrick)

Der Hub liest den Fachdatensatz **zweimal**:

- **JSON** (`returnFieldsByFieldId=true`) → Zahlen/Datum roh; **Link-Felder liefern Record-IDs** (`rec…`).
- **Klartext** (`cellFormat=string`, `timeZone=Europe/Berlin`) → Link-Felder als Klartext, aber Geld/Datum **formatiert** statt roh.

Deshalb: **Zahlen/Daten aus der JSON-Lesung, Links aus der Klartext-Lesung.** Und: **`Store` steht bewusst nicht im Fach-Feldsatz** — das Primärfeld von Stores ist die JTL-Nummer, ein Link-Feld druckt den Primärwert; `{Store}` würde „10009" zeigen. Der Token fällt auf `sfelder` durch, wo `Stores.Name` gelesen wird. Gleiches gilt für Lieferungen/Bestandsprüfungen.

## Fehlerbehandlung

- **Alle fünf Sendeschritte** (die drei Wege in die App, City-Foto, City-Text; seit 30.11.2026, vorher sechs mit Vertriebler und Vertriebler-PDF über Telegram): `builtin:Break` „Retry + park“, **3 Versuche im Abstand von 15 Minuten**, danach liegt der Lauf als unvollständige Ausführung im Hub. Lehnt die App eine Meldung ab oder ist sie nicht erreichbar, geht nichts verloren, der Lauf parkt. Die City-Wege parken seit 11.11.2026 wie die anderen; vorher verwarf ein `builtin:Ignore` den gescheiterten Post still.
- Alle Nachlese-Module haben `builtin:Resume` bei Lesefehler („Continue without …“: die Meldung geht mit Lücken hinaus statt gar nicht).

## City-Betriebs-Anker (fail-closed)

Die City-Auflösung läuft `Store.Stadt → Städte.Telegram ID`. **Ein neuer Stadtkanal ist ein manueller Schritt:** der City-Channel muss existieren und in `Städte.Telegram ID` hinterlegt sein (seit 27.11.2026 im Admin-Bereich der Sales App), **bevor** ein City-Post dorthin gehen kann. Die Stadt selbst legt die App an, `[Create] City` bringt sie nach Shopify (→ [[scenarios]]). Fehlt die ID, unterbleibt der Post (kein Fehler). Der öffentliche Kanal hängt an genau zwei Anlässen: **`delivery.booked`** (→ `city.restock`/`city.strain_new`) und **`store.created`**.
*Das Marketing-Runbook (Channel-Titel, Pinned-Copy, Launch-Post, Legal) liegt in `selectedleafs-city-content`, nicht hier.*

## Key-Katalog (Index — Texte im `catalog.md`)

Landkarte seit 18.12.2026: **55 Zeilen**, davon **50 mit Operations-Text** (`store.model_changed` entfallen, make-library PR 29), dazu 12 Verlauf-Varianten. Das Thema in der App folgt aus dem Präfix (geprüft an allen 53 Zeilen am 30.11.2026).

**📥 Vorgänge (22):** `store.created` · `store.tier_reached` · `store.tier_adjusted` · `store.probation_passed` · `salesperson.created` · `delivery.booked` · `delivery.note_booked` · `delivery.equipment` · `delivery.returned` · `inventory.checked` · `inventory.corrected` · `inventory.due` · `invoice.created` · `invoice.paid` · `invoice.reminder_filed` · `invoice.dunning_filed` · `invoice.voided` · `invoice.written_off` · `payout.created` · `payout.settled` · `refund.created` · `refund.settled`. *(18.12.2026: `store.model_changed` entfällt, der Wechsel steht nur noch in `task.jtl_lock_stock` (eigene Meldung). Runde 26: `invoice.overdue` gestrichen. 05.11.2026: `store.model_changed` und `delivery.note_booked` neu. 06.11.2026: `inventory.corrected` neu. 08.11.2026: `refund.created`, `refund.settled` neu. 30.11.2026: `delivery.equipment`, `refund.*` hier nachgetragen; `salesperson.onboarded`, `city.*` stehen unten, sie haben keinen Operations-Text.)*
**👉 Aufgaben (16):** `task.doctype_unclear` · `task.voucher_unclear` · `task.terms_missing` · `task.jtl_missing` · `task.jtl_stock` · `task.jtl_inventory_date` · `task.jtl_return` · `task.jtl_payment` · `task.jtl_refund` · `task.lexware_refund` · `task.jtl_lock_stock` · `task.jtl_inventory_count` · `task.partner_tier` · `task.bonus_redeem` · `task.probation_review` · `task.jtl_refund_fix`. *(15.12.2026: `task.jtl_refund_fix` neu, Sender `[Process] Lexware Voucher (Refund · Store)`, hängt am Store, mit Verlauf `gutschrift_fix`. 13.12.2026: `task.lexware_refund` neu, eigener Aufruf aus `[Process] Lexware Voucher (Invoice · Store)`, hängt an `Umsätze`. 19.11.2026: `store.probation_passed` und `task.probation_review` neu, Probezeit. 18.11.2026: `task.jtl_lock_stock` und `task.jtl_inventory_count` neu. 17.11.2026: `task.partner_tier` und `task.bonus_redeem` neu, Jahresbonus; 18.11.2026: `task.partner_tier` nur noch als zweite Meldung zu `store.tier_reached`/`store.tier_adjusted`. Runde 26: `task.digest` gestrichen, `task.telegram_missing` gestrichen. `task.jtl_payment` neu. 05.11.2026: `task.jtl_return` neu.)*
**⚙️ System (3):** `sync.products` · `sync.stores` · `sync.inventory`. *(15.12.2026: `sync.webhooks` ohne Text, steht unten. Runde 26: `system.heartbeat` gestrichen, `sync.inventory` wieder aktiv. Zähler-Token ctx. 30.11.2026: `sync.webhooks` nachgetragen, Sender `[Maintain] Airtable Webhooks`.)*
**🛑 Störungen (3):** `error.sync_aborted` · `error.store_failed` · `error.return_failed`. Dazu die Rohtexte des Hubs als `error.hub` (kein Eintrag in der Landkarte). *(15.12.2026 abends: auch `error.payment_unmatched` und `error.refund_blocked` entfallen, ihre Sender melden `error.sync_aborted`; die sechs entfallenen Zeilen sind aus der Landkarte gelöscht (make-library PR 19, live gelesen 15.12.2026), ein solcher Schlüssel käme als Rohtext. 15.12.2026: `error.reminder_unmatched`, `error.lexware_orphan`, `error.store_partial`, `error.salesperson_failed` entfallen, ihre Sender melden `error.sync_aborted` oder heilen selbst. Runde 26: `error.reminder_unreadable` gestrichen, `error.payment_unmatched` neu. 05.11.2026: `error.return_failed` neu. 08.11.2026: `error.refund_blocked` neu, hier nachgetragen 30.11.2026.)*
**Ohne Operations-Text (5):** `city.restock` · `city.strain_new` (nur Stadtkanal) · `inventory.critical` (Sender `[Maintain] Critical Stock Check`) · `salesperson.onboarded` (nur Vertriebler in der App) · `sync.webhooks` (seit 15.12.2026, Sender `[Maintain] Airtable Webhooks`: geht an niemanden).

## Fallstricke

- **Texte nie hier pflegen** — der Hub ist die Mechanik, `catalog.md` die Text-SSoT. Bei Änderung: Modul 2 im Szenario **und** `catalog.md`.
- **`geld`-Liste je key** bestimmt, welche Token als Euro formatiert werden — fehlt ein Feld dort, kommt die rohe Zahl.
- **Store-Klartext-Lesung** (Modul 11) nicht auf JSON umstellen — sonst bricht `{Store}` auf die JTL-Nummer.
- **Neuer Schlüssel mit `vtext`** braucht zuerst einen Eintrag in `MELDUNGEN` der App (Repo `selectedleafs-app`), sonst lehnt sie ab und jeder Lauf mit diesem Schlüssel parkt. Für Operations nimmt die App jeden Schlüssel der Form `bereich.name`.
