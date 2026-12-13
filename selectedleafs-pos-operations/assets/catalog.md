# Nachrichtenkatalog

> **Stand 2026-11-30** · angeglichen an die Landkarte live (`[Notify] Telegram Channels` 6862968, Modul 2 „Map event“, Code-Konstante `MAP`): Jeder Schlüssel der Landkarte steht hier mit demselben Wortlaut. Grundlage war Runde 26 (2026-08-18). **Q1: Infozeile (Zeile 2) durchgängig kursiv `<i>…</i>`.**
> **Quelle des Wortlauts ist die Landkarte live.** Neue oder geänderte Texte gehen per Import-JSON in „Map event“ und im selben Zug hierher. Weichen beide ab, gewinnt die Landkarte, und diese Datei wird nachgezogen.
> Mechanik (Renderer, Token, Channels, Empfänger-Logik) steht in [[notify]] — hier nur die Wortlaute.

**Register je Meldung:** `text` → Operations (Admin in der Sales App, seit 29.11.2026; vorher Telegram-Chat „Operations“) · `vtext` → Vertriebler (Sales App; bis 30.11.2026 zusätzlich Telegram) · `ctext` → City (Telegram-Stadtkanal). Fehlt ein Register, gibt es dorthin keine Meldung. Die Topic-Nummern in den Überschriften sind nur noch Doku: Das Thema in der App folgt aus dem Schlüssel (→ [[notify]]). Token-Regeln (`{abs}`, `{Vorname}`, `{Maps-URL}`, `{Saldoabruf}`, `{leer …}`/`{gesetzt …}`) siehe [[notify]].
**Runde-26-Änderungen:** Q1 (Infozeile durchgängig kursiv) · Mahnleiter-Verben `{Mahnstufe}` erstellt/versendet (reminder_filed + dunning_filed) · store.created „Akquiriert **von**" · inventory.checked „**Gesamtdifferenz**" · invoice.created-vtext „🧾 Neuer Umsatz / … **Ansprechpartner vor Ort**" · invoice.paid ohne `({Zahlungsverlauf})` + Ops-⚠️ „Zahlung nach Mahnung" (`{gesetzt Gemahnt}`) · JTL-Tasks tragen den Identifikator in der Infozeile · neuer Key `task.jtl_payment` · System kompakt (Richtung als Infozeile), `sync.stores`+`sync.inventory` reaktiviert · Störungen neu geschnitten, `error.reminder_unreadable` raus, `error.payment_unmatched` neu · `task.digest`/`task.telegram_missing` raus.

**Grammatik dieser Runde (fest):** Betreff = reines Ereignis (Emoji + Ereignis) — **kein Store-Name, keine Beleg-ID, kein Zustandswort**; Referenzen (Store, RG-Nr.) in die Infozeile. **Ops- und Sales-Label getrennt** (Ops = Ereignis-Substantiv, Sales = „… erfasst"). **RG-Nr. in die Infozeile**, Datum in die Belegzeile. **⚠️ auf jeder Vorbehaltszeile**, in Ops und Sales gleich, konditional. Reine Floskeln raus (Ausnahme: warmer Halbsatz an Meilensteinen — Onboarding, Auszahlung). Sales-Body trägt **einen** fetten Anker-Wert, Ops bleibt mager.

---

## 📥 Vorgänge · Topic 586

### `store.created`
**Operations**
```
🎉 Neuer Store
<i>{Store} · {Stadtteil}</i>

Akquiriert von {Vertriebler}
```
**Vertriebler**
```
🎉 Neuer Store erfasst
<i>{Store} · {Postleitzahl} {Stadt}</i>
```
**City** (mit Foto)
```
🎉 Neuer Partner
<i>{Store} · {Straße / Nr.}</i>

🕒 <b>Öffnungszeiten</b>
{Öffnungszeiten}

<a href="{Maps-URL}">Google Maps öffnen</a>
```

### `store.tier_reached` · NEU 18.11.2026
*`[Maintain] Partner Tier Check`, Stores.Stufe gestiegen und schon gesetzt. id = Store, Vertriebler aus `Stores.Betreut von`, `tokens`: Stufe, Vorher, Bonus (geld, brutto: Bonus der neuen Stufe, keine Differenz). Aufgabe: `task.partner_tier`.*
**Operations**
```
🏅 Partnerstufe erreicht
<i>{Store} · {Stufe}</i>

{gesetzt Bonus}Jahresbonus: {Bonus}
```
**Vertriebler**
```
🏅 Partnerstufe erreicht
<i>{Store} · {Stufe}</i>

{gesetzt Bonus}Jahresbonus: <b>{Bonus}</b>
```

### `store.tier_adjusted` · NEU 18.11.2026
*Wie `store.tier_reached`, Stores.Stufe gesunken (01.01. oder Storno). Bonus leer bei „Keine Stufe“, dann entfällt die Zeile. „angepasst“ statt „gesunken“: neutral, auch für den Vertriebler.*
**Operations**
```
🏅 Partnerstufe angepasst
<i>{Store} · {Stufe}</i>

Vorher: {Vorher}
{gesetzt Bonus}Jahresbonus: {Bonus}
```
**Vertriebler**
```
🏅 Partnerstufe angepasst
<i>{Store} · {Stufe}</i>

Vorher: {Vorher}
{gesetzt Bonus}Jahresbonus: <b>{Bonus}</b>
```

### `store.probation_passed` · NEU 19.11.2026
*`[Maintain] Store Probation Check`, Stores.Status von Probezeit auf Aktiv gesetzt (2. bezahlte Rechnung). id = Store, Vertriebler aus `Stores.Betreut von`, Felder `Bezahlte Rechnungen` und `Erste Warenlieferung` aus Stores.*
**Operations**
```
✅ Probezeit bestanden
<i>{Store} · {Stadtteil}</i>

Bezahlte Rechnungen: {Bezahlte Rechnungen}

<i>Erste Lieferung am {Erste Warenlieferung}</i>
```
**Vertriebler**
```
✅ Probezeit bestanden
<i>{Store} · {Stadtteil}</i>

Der Store ist jetzt <b>aktiver Partner</b>.
```

### `store.model_changed` · NEU 05.11.2026
*Hängt am Store (`id` = Store); `{Modell}`, `{Vorher}`, `{Lieferschein}` kommen als ctx von `[Process] JTL Voucher (Delivery)` (erster Lieferschein eines Kommission-Stores; bis zum Ausbau des Lieferschein-Teils trägt auch `[Process] Upload Voucher (Delivery)` den Aufruf).*
**Operations**
```
🔁 Modell umgestellt
<i>{Store} · {Modell}</i>

Vorher: {Vorher}
Auslöser: Lieferschein {Lieferschein}

ℹ️ Keine Bestandsprüfungen mehr für diesen Store.
```
*Begleitend (seit 18.11.2026): `task.jtl_lock_stock` als zweite Meldung (`task_key`).*

### `salesperson.created`
**Operations**
```
🤝 Neuer Vertriebler
<i>{Vertriebler} · {Ort}</i>
```

### `salesperson.onboarded`
*Nur Vertriebler, nur in der Sales App (kein Operations-Text). Wortlaut an die Landkarte angeglichen 30.11.2026: Begrüßung in der App statt im Telegram-Chat, Rechnung und neue Stores über „+“ in der App, kein Formularlink mehr.*
**Vertriebler**
```
👋 Willkommen bei selectedleafs, {Vorname}
<i>Hier siehst du ab sofort alles zu deinen Stores.</i>

Deine Konditionen
• {Provision} % Provision auf jeden bezahlten Store-Umsatz
• fairer {Kostenanteil} %-Kostensplit, abgezogen bei Lieferung

Deine Auszahlung
• jederzeit ab min. {Schwelle} offenem Saldo
• Rechnung in der App über „+“ einreichen oder per Mail an invoice@selectedleafs.com

Deine einzige Pflicht
• mindestens eine Bestandsprüfung alle {Intervall} Tage

Neue Stores legst du in der App über „+“ an.

Schön, dass du dabei bist. Bei Fragen melde dich direkt bei Joscha.
```

### `delivery.booked`
*Wortlaut an die Landkarte angeglichen 30.11.2026: Zeile „ℹ️ Inklusive Inventar.“ (`{gesetzt Inventar}`) wie bei `delivery.note_booked`.*
**Operations**
```
📦 Kommissionsware übergeben
<i>{Vertriebler} bei {Store}</i>

Nettoverkaufswert: {Nettoverkaufswert}
Gesamtkosten: {Kosten}

{leer Unterschrieben}⚠️ Protokoll ohne Unterschrift.
{gesetzt Inventar}ℹ️ Inklusive Inventar.

<i>Geliefert am {Datum}</i>
```
**Vertriebler**
```
📦 Lieferung erfasst
<i>{Store} · {Menge (Stück)} Einheiten</i>

Nettoverkaufswert: {Nettoverkaufswert}
Dein Kostenanteil: <b>{Kostenanteil}</b>

<i>Geliefert am {Datum}</i>
```

### `delivery.note_booked` · NEU 05.11.2026
*Lieferung per Lieferschein (Eigenbestand). Ohne Unterschrifts-Vorbehalt, kein `task.jtl_stock`; Vertriebler-Text wie `delivery.booked`.*
**Operations**
```
📦 Ware geliefert
<i>{Vertriebler} bei {Store}</i>

Nettoverkaufswert: {Nettoverkaufswert}
Gesamtkosten: {Kosten}

{gesetzt Inventar}ℹ️ Inklusive Inventar.

<i>Geliefert am {Datum}</i>
```
**Vertriebler**
```
📦 Lieferung erfasst
<i>{Store} · {Menge (Stück)} Einheiten</i>

Nettoverkaufswert: {Nettoverkaufswert}
Dein Kostenanteil: <b>{Kostenanteil}</b>

<i>Geliefert am {Datum}</i>
```

### `delivery.equipment` · im Katalog nachgetragen 30.11.2026
*Reine Inventar-Lieferung (nur POS Display, Vitrine). `{Inventar}` kommt als ctx vom Emitter, eine Zeile je Artikel („1x Vitrine“). Wortlaut aus der Landkarte („Map event“), live 30.11.2026.*
**Operations**
```
🪧 Inventar übergeben
<i>{Vertriebler} bei {Store}</i>

{Inventar}
Gesamtkosten: {Kosten}

{leer Unterschrieben}⚠️ Protokoll ohne Unterschrift.

<i>Geliefert am {Datum}</i>
```
**Vertriebler**
```
📦 Lieferung erfasst
<i>{Store} · Inventar</i>

Dein Kostenanteil: <b>{Kostenanteil}</b>

<i>Geliefert am {Datum}</i>
```

### `delivery.returned`
**Operations**
```
📥 Kommissionsware abgeholt
<i>{Vertriebler} bei {Store}</i>

Nettoverkaufswert: {abs Nettoverkaufswert}
Gesamtkosten: {abs Kosten}

{leer Unterschrieben}⚠️ Protokoll ohne Unterschrift.

<i>Zurückgeholt am {Datum}</i>
```
**Vertriebler**
```
📥 Rückholung erfasst
<i>{Store} · {Menge (Stück)} Einheiten</i>

Nettoverkaufswert: {abs Nettoverkaufswert}
Dein Kostenanteil: <b>{abs Kostenanteil}</b>

Die Kosten wurden deinem Saldo gutgeschrieben.

<i>Zurückgeholt am {Datum}</i>
```

### `inventory.checked`
**Operations**
```
📋 Bestand geprüft
<i>{Vertriebler} bei {Store}</i>

Gesamtdifferenz: {⚙ Differenz (Gesamt)} Einheiten
Nettoverkaufswert: {⚙ Nettoverkaufswert}

{leer Inventar geprüft}⚠️ Inventar nicht geprüft.
{leer Unterschrieben}⚠️ Protokoll ohne Unterschrift.
{gesetzt Unklar}⚠️ {Unklar}

<i>Geprüft am {Datum}</i>
```
**Vertriebler**
```
📋 Bestandsprüfung erfasst
<i>{Store} · {Stadtteil}</i>

Gesamtdifferenz: {⚙ Differenz (Gesamt)} Einheiten
Nettoverkaufswert: <b>{⚙ Nettoverkaufswert}</b>

{leer Inventar geprüft}⚠️ Inventar nicht geprüft.
{leer Unterschrieben}⚠️ Protokoll ohne Unterschrift.
{gesetzt Unklar}⚠️ {Unklar}

<i>Geprüft am {Datum}</i>
```

### `inventory.corrected`
*Nach `[Process] Manual Action (Inventory Correction)`, wenn der Lauf gebucht oder den Status der Prüfung geändert hat (seit 06.11.2026). Zeigt den Endstand der Prüfung.*
**Operations**
```
📋 Bestand nachgetragen
<i>{Vertriebler} bei {Store}</i>

Gesamtdifferenz: {⚙ Differenz (Gesamt)} Einheiten
Nettoverkaufswert: {⚙ Nettoverkaufswert}

{gesetzt Unklar}⚠️ {Unklar}

<i>Geprüft am {Datum}</i>
```
**Vertriebler**
```
📋 Bestandsprüfung nachgetragen
<i>{Store} · {Stadtteil}</i>

Gesamtdifferenz: {⚙ Differenz (Gesamt)} Einheiten
Nettoverkaufswert: <b>{⚙ Nettoverkaufswert}</b>

{gesetzt Unklar}⚠️ {Unklar}

<i>Geprüft am {Datum}</i>
```

### `inventory.due`
**Operations**
```
⏳ Bestandsprüfung fällig
<i>{Vertriebler} bei {Store}</i>

Zuletzt geprüft am {Datum}
```
**Vertriebler**
```
⏳ Bestandsprüfung fällig
<i>{Store} · {Stadtteil}</i>

👉 Zeit für einen Besuch
<a href="{Maps-URL}">Routenplanung öffnen</a>

<i>Letzte Prüfung: {Datum}</i>
```

### `inventory.critical` · im Katalog nachgetragen 30.11.2026
*`[Maintain] Critical Stock Check`, täglich: Die Sales App nennt Stores, deren engste Sorte neu unter 2 Wochen reicht. id = Store, Empfänger `Stores.Betreut von`, nur Vertriebler-Text (kein Operations-Text). `tokens`: Sorte, Reichweite („unter 1 Woche“ oder „ca. 1 Woche“, wie in der App), Weitere (leer = keine weitere Sorte unter 2 Wochen). Wortlaut aus der Landkarte, live 30.11.2026.*
**Vertriebler**
```
⚠️ Bestand kritisch
<i>{Store} · {Stadtteil}</i>

Engster Bestand: {Sorte}, reicht noch {Reichweite}.
{gesetzt Weitere}Dazu {Weitere} weitere unter 2 Wochen.

👉 Zeit zum Auffüllen
<a href="{Maps-URL}">Routenplanung öffnen</a>
```

### `invoice.created`
**Operations**
```
🧾 Rechnung erstellt
<i>{Store} · {ID}</i>

Nettoumsatz: {Nettoumsatz}
Ertrag nach Provision: {Nettoertrag}

{gesetzt Hinweis}⚠️ Umsatz ohne Bestandsprüfung.

<i>Fällig am {⚙ Fällig am}</i>
```
**Vertriebler**
```
🧾 Neuer Umsatz
<i>{Store} · {ID}</i>

Nettoumsatz: {Nettoumsatz}
Deine Provision: <b>{Provision}</b>

👉 Bitte leite die Rechnung an deinen Ansprechpartner vor Ort weiter.

<i>Fällig am {⚙ Fällig am}</i>
```

### `invoice.paid`
*Seit 20.11.2026: Provision aus `Umsätze.Realprovision` (auf den gezahlten Betrag), Zeile „Mit Skonto bezahlt“ über `{Skonto}` ([[notify]]). `{Gemahnt}` kommt vom Emitter (z. B. „nach Mahnung“).*
**Operations**
```
✅ Zahlungseingang
<i>{Store} · {ID}</i>

Saldo {Vorname} (offen): {Offen}

{gesetzt Gemahnt}⚠️ Zahlung {Gemahnt}.
{gesetzt Skonto}ℹ️ Mit Skonto bezahlt.
```
**Vertriebler**
```
✅ Zahlungseingang
<i>{Store} · {ID}</i>

Deine Provision: +{Realprovision}
Dein Saldo (offen): <b>{Offen}</b>

{gesetzt Skonto}ℹ️ Mit Skonto bezahlt.
```

### `refund.created` · NEU 08.11.2026
*Felder seit 09.11.2026 aus `Gutschriften`, Beträge dort positiv.*
**Operations**
```
↩️ Gutschrift erstellt
<i>{Store} · {ID}</i>

Gutschrift netto: {Nettobetrag}
Provision: −{Provision}

👉 Mit der nächsten Rechnung verrechnen
```
*Begleitend (seit 18.11.2026): `task.jtl_inventory_count` als zweite Meldung (`task_key`), nur bei `Stores.Modell` = Kommission.*
**Vertriebler**
```
↩️ Gutschrift erfasst
<i>{Store} · {ID}</i>

Gutschrift netto: {Nettobetrag}
Provision bei Verrechnung: <b>−{Provision}</b>
```

### `refund.settled` · NEU 08.11.2026
*Felder seit 09.11.2026 aus `Gutschriften`, Beträge dort positiv.*
**Operations**
```
✅ Gutschrift verrechnet
<i>{Store} · {ID}</i>

Gutschrift netto: {Nettobetrag}
Saldo {Vorname} (offen): {Offen}
```
**Vertriebler**
```
✅ Gutschrift verrechnet
<i>{Store} · {ID}</i>

Deine Provision: −{Provision}
Dein Saldo (offen): <b>{Offen}</b>
```

### `invoice.reminder_filed`
**Operations**
```
⏰ {Mahnstufe} erstellt
<i>{Store} · {ID}</i>

Fällig seit {⚙ Fällig am}
```
**Vertriebler**
```
⏰ {Mahnstufe} versendet
<i>{Store} · {ID}</i>

Fällig seit {⚙ Fällig am}
```

### `invoice.dunning_filed`
**Operations**
```
📮 {Mahnstufe} erstellt
<i>{Store} · {ID}</i>

Fällig seit {⚙ Fällig am}
```
**Vertriebler**
```
📮 {Mahnstufe} versendet
<i>{Store} · {ID}</i>

Fällig seit {⚙ Fällig am}
```

### `invoice.voided`
**Operations**
```
↩️ Rechnung storniert
<i>{Store} · {ID}</i>

Nettoumsatz: {Nettoumsatz}
Entgangener Ertrag: −{Nettoertrag}

<i>Erstellt am {Datum}</i>
```
**Vertriebler**
```
↩️ Rechnung storniert
<i>{Store} · {ID}</i>

Nettoumsatz: {Nettoumsatz}
Entfallene Provision: <b>−{Provision}</b>

<i>Erstellt am {Datum}</i>
```

### `invoice.written_off`
**Operations**
```
❌ Rechnung ausgebucht
<i>{Store} · {ID}</i>

Nettoumsatz: {Nettoumsatz}
Entgangener Ertrag: −{Nettoertrag}

<i>Fällig seit {⚙ Fällig am}</i>
```
**Vertriebler**
```
❌ Rechnung ausgebucht
<i>{Store} · {ID}</i>

Entfallene Provision: <b>−{Provision}</b>

Der Betrag konnte leider nicht eingetrieben werden.

<i>Fällig seit {⚙ Fällig am}</i>
```

### `payout.created` · `saldo: created`
**Operations**
```
💶 Auszahlung beantragt
<i>{Vertriebler} · {Rechnungsnummer}</i>

Betrag: {Betrag}

<i>Erstellt am {Datum}</i>
```
**Vertriebler**
```
🧾 Rechnung erfasst
<i>{Rechnungsnummer} · {Saldoabruf}</i>

Betrag: <b>{Betrag}</b>

Auszahlung erfolgt in Kürze.
```

### `payout.settled` · `saldo: settled`
**Operations**
```
💶 Auszahlung abgeschlossen
<i>{Vertriebler} · {Rechnungsnummer}</i>

Betrag: {Betrag}
Neuer Saldo: {Offen}

<i>Rechnung vom {Datum}</i>
```
**Vertriebler**
```
💶 Auszahlung unterwegs
<i>{Rechnungsnummer} vom {Datum}</i>

Betrag: {Betrag}
Neuer Saldo: <b>{Offen}</b>

Danke für deine Arbeit! :)
```

### `city.restock` · City
```
📦 Frisch aufgefüllt
<i>{Store} · {Stadtteil}</i>

{Sorten}

<a href="{Maps-URL}">Google Maps öffnen</a>
```

### `city.strain_new` · City (ein Post je Lieferung mit neuen Sorten)
*Wortlaut an die Landkarte angeglichen 30.11.2026. Ein Sammelpost je Lieferung (Entscheidung 18.09.2026, live gelesen 30.11.2026): `{Titel}` („Neue Sorte verfügbar“ bei einer, sonst „Neue Sorten verfügbar“) und `{Sorten}` (eine Zeile „• Name (Vein)“ je Sorte) kommen als ctx aus der Rückgabe von `[Sync] Airtable to Shopify` (`new_strains_ctx`), der Delivery-Worker ruft einmal (Filter „New strains“).*
```
🌿 {Titel}
<i>{Store} · {Stadtteil}</i>

{Sorten}

Ab sofort vor Ort erhältlich.

<a href="{Maps-URL}">Google Maps öffnen</a>
```

---

## 👉 Aufgaben · Topic 585
*Runde 26: Identifikator wandert in die (kursive) Infozeile. `task.telegram_missing` bleibt **gestrichen** (18.08.: ⚙ Telegram ID kommt aus dem Formular) — in Format-A noch gelistet, hier bewusst nicht.*

### `task.jtl_missing`
**Operations**
```
👉 JTL Datensatz anlegen
<i>Kunde & Lager für {Store}</i>

• Kunden anlegen, Erstkontakt: {Vertriebler}
• Lager anlegen, Namen und Adresse wie Kunde
• Kundennummer in Airtable unter »ID« eintragen
```

### `task.jtl_stock`
**Operations**
```
👉 Lager buchen (JTL)
<i>{Store} · {ID}</i>

• Lager Modul öffnen
• Wareneingang buchen

<i>Geliefert am {Datum}</i>
```

### `task.jtl_inventory_date`
**Operations**
```
👉 Prüfdatum setzen (JTL)
<i>{Store} · {⚙ Store ID}</i>

• Kunde öffnen
• Letzte Bestandsprüfung setzen

<i>Geprüft am {Datum}</i>
```

### `task.jtl_return` · NEU 05.11.2026
**Operations**
```
👉 Rückholung buchen (JTL)
<i>{Store} · {ID}</i>

• Lager Modul öffnen
• Warenausgang buchen

<i>Zurückgeholt am {Datum}</i>
```

### `task.jtl_payment`
**Operations**
```
👉 Zahlung setzen (JTL)
<i>{Store} · {ID}</i>

• Kunde in JTL öffnen
• Zahlung als bezahlt buchen

<i>Bezahlt am {Zahldatum}</i>
```
*Wortlaut an die Landkarte angeglichen 30.11.2026: `{Zahldatum}` statt `{Datum}`, kommt im ctx von `invoice.paid` (`task_key`, → [[notify]]).*

### `task.jtl_refund` · NEU 08.11.2026
**Operations**
```
👉 Gutschrift verrechnen (JTL)
<i>{Store} · {ID}</i>

• Zahlung „Verrechnung Gutschrift“ an der Rechnung eintragen (Anmerkung {ID})
• In der Gutschrift Status „verrechnet mit RG-…“ setzen
```
*Zweite Meldung zu `refund.settled` (`task_key`), seit 13.12.2026 nur ohne `Gutschriften.Verrechnet mit`.*

### `task.lexware_refund` · NEU 13.12.2026
*Eigener Aufruf aus `[Process] Lexware Voucher (Invoice · Store)` (Route „Credit payment“), hängt an `Umsätze`. `{Gutschriften}` = `Verrechnete Gutschriften` im Klartext.*
**Operations**
```
👉 Gutschrift zuordnen (Lexware)
<i>{Store} · {ID}</i>

• Zahlungseingang zu {ID} in Lexware zuordnen
• Gutschrift {Gutschriften} dabei mit auswählen

<i>Fällig am {⚙ Fällig am}</i>
```

### `task.jtl_lock_stock` · NEU 18.11.2026
*Zweite Meldung zu `store.model_changed` (`task_key`), hängt am Store.*
**Operations**
```
👉 Lager sperren (JTL)
<i>{Store} · Eigenbestand</i>

• Lager des Stores öffnen
• Für die Auslieferung sperren
```

### `task.jtl_inventory_count` · NEU 18.11.2026
*Zweite Meldung zu `refund.created` (`task_key`), hängt an `Gutschriften`. Nur bei `Stores.Modell` = Kommission; das entscheidet der Worker.*
**Operations**
```
👉 Bestand korrigieren (JTL)
<i>{Store} · {ID}</i>

• Inventur im Lager des Stores buchen
• Mengen laut Gutschrift {ID} nachbuchen
```

### `task.partner_tier` · NEU 17.11.2026 · Wortlaut 18.11.2026
*Zweite Meldung zu `store.tier_reached` / `store.tier_adjusted` (`task_key`), gleiche Felder und Token.*
**Operations**
```
👉 Partnerstufe setzen (JTL)
<i>{Store} · {Stufe}</i>

• Kunde öffnen
• Label setzen
```

### `task.probation_review` · NEU 19.11.2026
*`[Maintain] Store Probation Check`, weniger als 2 bezahlte Rechnungen und 90 Tage oder mehr seit der ersten Warenlieferung, danach alle 7 Tage. Eigene Meldung (key), nicht `task_key`. id = Store, Vertriebler aus `Stores.Betreut von`, `tokens`: Tage.*
**Operations**
```
👉 Probezeit entscheiden
<i>{Store} · seit {Tage} Tagen</i>

• Bezahlte Rechnungen: {Bezahlte Rechnungen} von 2
• Status auf Aktiv setzen oder Rückholung planen

<i>Erste Lieferung am {Erste Warenlieferung}</i>
```
**Vertriebler**
```
👉 Probezeit läuft ab
<i>{Store} · seit {Tage} Tagen</i>

Erst {Bezahlte Rechnungen} von 2 Rechnungen bezahlt. Bitte stimm mit Joscha ab, wie es weitergeht.

<i>Erste Lieferung am {Erste Warenlieferung}</i>
```

### `task.bonus_redeem` · NEU 17.11.2026
*`[Process] JTL Voucher (Delivery)`, id = Lieferung, `tokens`: Guthaben (geld, brutto, Stores.Bonusguthaben).*
**Operations**
```
👉 Jahresbonus einlösen (JTL)
<i>{Store} · {ID}</i>

• Restguthaben {Guthaben} brutto als Bonuszeile auf die Rechnung
• Nur wenn alle Vorjahresrechnungen bezahlt sind
• Höchstens das Restguthaben und weniger als der Warenwert

<i>Geliefert am {Datum}</i>
```

### `task.terms_missing`
**Operations**
```
👉 Konditionen prüfen
<i>{Store} · {ID}</i>

• Leistungsdatum {Leistungsdatum} an der Rechnung prüfen
• Konditionen-Version mit »Gültig ab« ≤ Leistungsdatum anlegen

<i>Rechnung vom {Rechnungsdatum}</i>
```

### `task.doctype_unclear`
**Operations**
```
👉 Belegtyp korrigieren
<i>{ID} · Unbekannt</i>

• Grund prüfen: Belegtyp nicht eindeutig erkannt
• Belegtyp in Airtable setzen — danach läuft der Prozess weiter

<i>Beleg vom {Datum}</i>
```

### `task.voucher_unclear` · seit 06.12.2026
*Kopf-Leser lehnt einen Beleg ab, dessen Belegart er erkannt hat (Datum, Store, Notiz); ohne Belegart bleibt es `task.doctype_unclear`. `{Hinweis}` = Belege.Hinweis, den „Note on document“ vorher schreibt; `{Belegart}`, `{Datum}` aus ctx. Die Handlungszeile hängt an Belege.Upload zu: aus der App über die Verwaltung, aus JTL über den Hinweis. Zweiter Sender seit 06.12.2026: „Page issue task“ in beiden Verteilern, wenn die Seitenlage nicht sicher erkannt ist; ctx leer (Belegart und Datum fallen weg), `{Hinweis}` = „Seitenlage nicht geprüft: …“.*
**Operations**
```
👉 Beleg prüfen
<i>{ID} · {Belegart}</i>

• Grund: {Hinweis}
{gesetzt Upload zu}• In der Verwaltung prüfen; »Neu zuordnen« liest den Beleg neu
{leer Upload zu}• Hinweis in Airtable leeren, dann wird der Beleg neu gelesen

<i>Beleg vom {Datum}</i>
```

## ⚙️ System · Topic 583
*Titel „X aktualisiert" · kursive Infozeile = Richtung (ein Fakt) · **kein Datum** (die App führt die Eingangszeit, vorher stempelte Telegram die Sendezeit). Zähler-Token ctx.*

### `sync.products` · feuert nur bei materieller Änderung
*15.11.2026: an die Vorlage im Hub angeglichen, Anlegen und Ändern getrennt (`a` bis `f` aus „Build report“).*
**Operations**
```
⚙️ Produkte aktualisiert
<i>Shopify → Airtable</i>

Neu: Produkte +{a} · Varianten +{c} · Preise +{f}
Geändert: Produkte {b} · Varianten {d} · Preise {e}
```

### `sync.stores` · Runde 26: R24-Streichung zurückgenommen
*12.11.2026: Richtung berichtigt, `[Sync] Google Places to Shopify` schreibt nach Shopify.*
**Operations**
```
⚙️ Stores aktualisiert
<i>Google Places → Shopify</i>

{Stores} Stores · {Öffnungszeiten} Öffnungszeiten geändert
```

### `sync.inventory` · Runde 26: 10.08.-Streichung zurückgenommen
*Wortlaut an die Landkarte angeglichen 30.11.2026: je Store ein Aufruf mit `{Store}` (wie der Emitter `[Sync] Airtable to Shopify` sendet), nicht das Aggregat `{Stores}` aus R26-final.*
**Operations**
```
⚙️ Bestand aktualisiert
<i>Airtable → Shopify</i>

{Store} · {Varianten} Varianten geändert
```

### `sync.webhooks` · im Katalog nachgetragen 30.11.2026
*`[Maintain] Airtable Webhooks`, nur wenn ein Hook neu registriert oder erstmalig angelegt wurde (reine Verlängerung bleibt still). Zähler-Token ctx: Geprüft, Neu, Angelegt. Wortlaut aus der Landkarte, live 30.11.2026.*
**Operations**
```
⚙️ Webhooks geprüft
<i>Make → Airtable</i>

{Geprüft} Hooks · {Neu} neu registriert · {Angelegt} erstmalig
```

*`system.heartbeat` bleibt gestrichen. Abbrüche laufen über `error.sync_aborted`.*

---

## 🛑 Störungen · Topic 584
*Skelett: 2–3-Wort-Betreff (der Fehler-Zustand IST das Ereignis) · kursive Infozeile mit 2 label-freien Fakten (Fachbezug · `{Stufe}`/Unterscheider) · Body `Grund:` (Wert), `Folge:` nur wo nicht impliziert · **👉-Aktionszeile als eigener Absatz**. Familie = 7 Keys (`error.reminder_unreadable` gestrichen). `{Fehler}` trägt den menschlichen Grund (Feld/Stufe), nie den rohen HTTP-Status.*

### `error.reminder_unmatched`
```
🛑 Mahnschreiben ohne Treffer
<i>{Rechnungsnummer} · {Belegtyp}</i>

Grund: keine Rechnung mit dieser Nummer in Airtable

👉 Nummer prüfen — Tippfehler im Betreff oder Umsatz fehlt
```

### `error.lexware_orphan`
```
🛑 Lexware-ID nicht gespeichert
<i>{Vertriebler} · {Ort}</i>

Grund: {Fehler}
Folge: der nächste Lauf legt eine Dublette an

👉 {Lexware ID} von Hand in »⚙ Lexware ID« eintragen
```

### `error.sync_aborted`
```
🛑 Sync abgebrochen
<i>{Szenario} · {Stufe}</i>

Grund: {Fehler}
Folge: {Folge}

👉 {Szenario} prüfen, wenn der Fehler bleibt
```

### `error.store_failed`
```
🛑 Store nicht angelegt
<i>{Store} · {Stufe}</i>

Grund: {Fehler}
Folge: kein Metaobjekt, kein Lexware-Kontakt, kein Broadcast

👉 Hinweis im Datensatz prüfen: {Record-Link}
```

### `error.store_partial`
```
🛑 Store unvollständig
<i>{Store} · {Stufe}</i>

Grund: {Fehler}

👉 Datensatz öffnen, Onboarding erneut auslösen: {Record-Link}
```

### `error.salesperson_failed` · ein Key, neutraler Titel
```
🛑 Vertriebler-Anlage gestoppt
<i>{Vertriebler} · Eingangsprüfung</i>

Grund: {Fehler}

👉 Grund prüfen und Anlage erneut anstoßen
```

### `error.payment_unmatched` · NEU (Key wurde geklingelt, Template fehlte)
*Wortlaut an die Landkarte angeglichen 30.11.2026.*
```
🛑 Zahlung ohne Treffer
<i>{Rechnungsnummer}</i>

Grund: keine Rechnung mit dieser Nummer in Airtable
Folge: Zahlungsstatus nicht gesetzt

👉 Prüfen, ob {Rechnungsnummer} in Airtable existiert
```

### `error.return_failed` · NEU 05.11.2026
*Hängt an `Belege` (`{ID}` = BLG-Nummer); `{Grund}`, `{Positionen}`, `{Folge}` kommen als ctx vom Return-Gate.*
```
🛑 Rückholung nicht gebucht
<i>{ID} · Buchungsprüfung</i>

Grund: {Grund}
Positionen: {Positionen}
Folge: {Folge}

👉 Hinweis im Beleg prüfen
```

### `error.refund_blocked` · NEU 08.11.2026
*Nur ctx: `{Beleg}` = RK-Nummer, `{Grund}` kommt vom Verdikt. Der Schutz über `Bestände.Differenz` und falsche Kopfdaten laufen hier auf.*
```
🛑 Gutschrift nicht gebucht
<i>{Beleg} · Buchungsprüfung</i>

Grund: {Grund}

👉 Beleg prüfen
```

### Rohtexte des Hubs bei einem Fehler im Aufruf · im Thema Störungen seit 12.11.2026
*Keine Vorlagen der Landkarte: Sie stehen im Code von „Map event“. Nichts wird verworfen, ein falscher Schlüssel ist eine Störung. Der Wortlaut ist unverändert. Seit 29.11.2026 gehen beide als `key: "error.hub"` an Operations in der Sales App; die Werte aus dem Aufruf sind HTML-escaped, der Text ist auf 3000 Zeichen gekürzt (→ [[notify]]).*

#### Unbekannter `key`
*Die Zeile `tokens:` erscheint nur, wenn der Aufruf `tokens` mitbringt.*
```
⁉️ Unbekannter Schlüssel
{key}

id: {id}
ctx: {ctx als JSON}
tokens: {tokens als JSON}
```

#### `task_key` nicht zuordenbar · NEU 12.11.2026
*`{Grund}`: unbekannter Schlüssel · keine Aufgabe (Schlüssel beginnt nicht mit task.) · Ereignis unbekannt · andere Tabelle als das Ereignis. Das Ereignis selbst wird gesendet wie ohne `task_key`.*
```
⁉️ Aufgabe nicht gesendet
{task_key}

Grund: {Grund}
key: {key}
id: {id}
```

*Nach der Hub-Angleichung neu ziehen: `scenarios_get(6862968)` → Modul 2.*
