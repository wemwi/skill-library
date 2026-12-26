# Nachrichtenkatalog

> **Stand 2026-12-15** · angeglichen an die Landkarte live (`[Notify] Telegram Channels` 6862968, Modul 2 „Map event“, Code-Konstanten `MAP` und `VERLAUF`, `lastEdit` 2026-12-15T14:42 nach dem Import der Mitteilungs-Blätter, Repo `wemwi/make-library` PR 16, `src/hub.js`; nachgezogen auf `lastEdit` 2026-12-15T17:15 nach PR 19 und 17, live gelesen 15.12.2026): Jeder Schlüssel der Landkarte mit Sender steht hier mit demselben Wortlaut. Grundlage: Spec Mitteilungs-Blätter 7.2 (Projekt „selectedleafs.com · Technik“, `claude/spec-mitteilungs-blaetter.md`, freigegeben 15.12.2026), davor Runde 26 (2026-08-18). **Q1: Infozeile (Zeile 2) durchgängig kursiv `<i>…</i>`.** Die sechs entfallenen Störungen (`error.reminder_unmatched`, `error.lexware_orphan`, `error.store_partial`, `error.salesperson_failed`, `error.payment_unmatched`, `error.refund_blocked`) sind seit 15.12.2026 abends auch aus der Landkarte gelöscht (50 Schlüssel). **Seit 18.12.2026 (Verwaltungs-Blätter W34–W72, make-library PR 29):** `store.model_changed` entfällt (49 Schlüssel), der Wechsel auf Eigenbestand steht nur noch in `task.jtl_lock_stock`; Texte von `store.tier_*`, `store.probation_passed`, `task.jtl_lock_stock`, `task.bonus_redeem`, `task.jtl_refund_fix`, `sync.products` und `error.return_failed` nachgezogen. **Live gelesen 26.12.2026:** `salesperson.onboarded` (make-library PR 47), `inventory.critical` (Schwelle 1 Woche), Titel von `payout.settled` und `error.return_failed` (PR 48) nachgezogen.
> **Quelle des Wortlauts ist die Landkarte live.** Neue oder geänderte Texte gehen per Import-JSON in „Map event“ und im selben Zug hierher. Weichen beide ab, gewinnt die Landkarte, und diese Datei wird nachgezogen.
> Mechanik (Renderer, Token, Channels, Empfänger-Logik) steht in [[notify]] — hier nur die Wortlaute.

**Register je Meldung:** `text` → Operations (Admin in der Sales App, seit 29.11.2026; vorher Telegram-Chat „Operations“) · `vtext` → Vertriebler (Sales App; bis 30.11.2026 zusätzlich Telegram) · `ctext` → City (Telegram-Stadtkanal). Fehlt ein Register, gibt es dorthin keine Meldung. Die Topic-Nummern in den Überschriften sind nur noch Doku: Das Thema in der App folgt aus dem Schlüssel (→ [[notify]]). Token-Regeln (`{abs}`, `{Vorname}`, `{Maps-URL}`, `{Saldoabruf}`, `{leer …}`/`{gesetzt …}`) siehe [[notify]].
**Runde-26-Änderungen:** Q1 (Infozeile durchgängig kursiv) · Mahnleiter-Verben `{Mahnstufe}` erstellt/versendet (reminder_filed + dunning_filed) · store.created „Akquiriert **von**" · inventory.checked „**Gesamtdifferenz**" · invoice.created-vtext „🧾 Neuer Umsatz / … **Ansprechpartner vor Ort**" · invoice.paid ohne `({Zahlungsverlauf})` + Ops-⚠️ „Zahlung nach Mahnung" (`{gesetzt Gemahnt}`) · JTL-Tasks tragen den Identifikator in der Infozeile · neuer Key `task.jtl_payment` · System kompakt (Richtung als Infozeile), `sync.stores`+`sync.inventory` reaktiviert · Störungen neu geschnitten, `error.reminder_unreadable` raus, `error.payment_unmatched` neu · `task.digest`/`task.telegram_missing` raus.

**Grammatik dieser Runde (fest):** Betreff = reines Ereignis (Emoji + Ereignis) — **kein Store-Name, keine Beleg-ID, kein Zustandswort**; Referenzen (Store, RG-Nr.) in die Infozeile. **Ops- und Sales-Label getrennt** (Ops = Ereignis-Substantiv, Sales = „… erfasst"). **RG-Nr. in die Infozeile**, Datum in die Belegzeile. **⚠️ auf jeder Vorbehaltszeile**, in Ops und Sales gleich, konditional. Reine Floskeln raus (Ausnahme: warmer Halbsatz an Meilensteinen — Onboarding, Auszahlung). Sales-Body trägt **einen** fetten Anker-Wert, Ops bleibt mager.

**Grammatik der Operations-Texte seit 15.12.2026 (Mitteilungs-Blätter, Spec Teil 1 und 7.2; geht der Runde 26 vor, wo beide sich widersprechen):** Die App baut aus dem Text ein Blatt (`meldungsteile.ts` im Repo `selectedleafs-app`). **Kachel** = `Label: Wert (Detail)`; eine Klammer, deren Token alle leer bleiben, fällt weg. **Schritt** (Aufgaben, Abgleich) = `• Titel: in Dienst; Modul › Datensatz › Ziel`; bei Aufgaben mit „(JTL)“ im Titel steht der Schritt ohne `in Dienst;`, mehrere Ziele im selben Datensatz bilden einen Schritt (Pfade mit `; ` getrennt). Titel = Objekt + Verb, in Aufgaben im Infinitiv („Kunde aktualisieren“), im Verlauf im Partizip („Inhalt aktualisiert“); Verben: neuer JTL-Beleg erstellen, sonst neuer Datensatz anlegen, Zustand setzen, Felder eines Stammsatzes aktualisieren, Warenbewegung buchen, Verknüpfung zuordnen, Quelle lesen, Nachricht senden (Joscha 14./15.12.2026). **Gruppe** = Zwischenzeile `Schritte · <Weg>`, **Abschnitt** = `Abschnitt · <Titel>` mit einer Zeile je Position darunter (`<Sorte oder Art.-Nr.>: <Art.-Nr.> (<Detail>)`). **Verlauf** (Störungen, `task.jtl_refund_fix`) hängt der Hub selbst als letzten Block an: je Schritt `✓`/`✗`/`○` + Schritt, Vorlagen unten unter „Verläufe“, Mechanik in [[notify]]. Dienste: JTL, Lexware, Airtable, Shopify, Google, LocationIQ, Telegram, Sales App, nie Make. Störungen mit Verlauf tragen kein `Grund:`/`Folge:`/👉 mehr (die alten Wortlaute von `error.payment_unmatched` und `error.refund_blocked` noch), Vorgänge keine 👉-Zeile.

---

## 📥 Vorgänge · Topic 586

### `store.created`
**Operations**
```
🎉 Neuer Store
<i>{Store} · {Stadtteil}</i>

Akquiriert von: {Vertriebler}
Stadtteil: {Stadtteil} ({Stadt})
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
*`[Maintain] Partner Tier Check`, Stores.Stufe gestiegen und schon gesetzt. id = Store, Vertriebler aus `Stores.Betreut von`, `tokens`: Stufe, Vorher, Bonus (geld, brutto: Bonus der neuen Stufe, keine Differenz), seit 15.12.2026 Folgejahr (Jahr, ab dem der Bonus einlösbar ist; ohne Folgejahr fällt die Klammer weg). Aufgabe: `task.partner_tier`. Titel für Operations seit 18.12.2026 „Stufe aufgestiegen“, „einlösbar ab“.*
**Operations**
```
🏅 Stufe aufgestiegen
<i>{Store} · {Stufe}</i>

Stufe: {Stufe} (vorher {Vorher})
{gesetzt Bonus}Jahresbonus: {Bonus} (einlösbar ab {Folgejahr})
```
**Vertriebler**
```
🏅 Partnerstufe erreicht
<i>{Store} · {Stufe}</i>

{gesetzt Bonus}Jahresbonus: <b>{Bonus}</b>
```

### `store.tier_adjusted` · NEU 18.11.2026
*Wie `store.tier_reached`, Stores.Stufe gesunken (01.01. oder Storno). Bonus leer bei „Keine Stufe“, dann entfällt die Zeile. Für den Vertriebler „angepasst“ statt „gesunken“ (neutral); Operations seit 18.12.2026 „Stufe abgestiegen“.*
**Operations**
```
🏅 Stufe abgestiegen
<i>{Store} · {Stufe}</i>

Stufe: {Stufe} (vorher {Vorher})
{gesetzt Bonus}Jahresbonus: {Bonus} (einlösbar ab {Folgejahr})
```
**Vertriebler**
```
🏅 Partnerstufe angepasst
<i>{Store} · {Stufe}</i>

Vorher: {Vorher}
{gesetzt Bonus}Jahresbonus: <b>{Bonus}</b>
```

### `store.probation_passed` · NEU 19.11.2026
*`[Maintain] Store Probation Check`, Stores.Status von Probezeit auf Aktiv gesetzt (2. bezahlte Rechnung). id = Store, Vertriebler aus `Stores.Betreut von`, Felder `Bezahlte Rechnungen` und `Erste Warenlieferung` aus Stores. Seit 18.12.2026 ohne Zeile „Erste Lieferung“: Nettoumsatz und Volumen seit der ersten Lieferung zeigt die App als Kacheln.*
**Operations**
```
✅ Probezeit bestanden
<i>{Store} · {Stadtteil}</i>
```
**Vertriebler**
```
✅ Probezeit bestanden
<i>{Store} · {Stadtteil}</i>

Der Store ist jetzt <b>aktiver Partner</b>.
```

### `salesperson.created`
**Operations**
```
🤝 Neuer Vertriebler
<i>{Vertriebler} · {Ort}</i>
```

### `salesperson.onboarded`
*Nur Vertriebler, nur in der Sales App (kein Operations-Text). Seit 21.12.2026 Wortlaut wie das Blatt „Willkommen“ der App (make-library PR 47); das Blatt zeigt eigene Kacheln und Zeilen, der Make-Text trägt Titel und Push.*
**Vertriebler**
```
👋 Willkommen, {Vorname}
<i>Konditionen und Aufgaben im Überblick.</i>

Deine Konditionen
• Provision: {Provision} % auf bezahlten Umsatz
• Kostensplit: {Kostenanteil} %, bei Lieferung abgezogen

Deine Auszahlung
• Ab {Schwelle} offenem Saldo
• Rechnung in der App einreichen

Deine Aufgaben
• Storeakquise: mindestens 1 neuer Store pro Monat
• Bestandsprüfungen: alle {Intervall} Tage für Kommissionsware

Bei Fragen melde dich bei Joscha.
```

### `delivery.booked`
*Wortlaut an die Landkarte angeglichen 30.11.2026: Zeile „ℹ️ Inklusive Inventar.“ (`{gesetzt Inventar}`) wie bei `delivery.note_booked`.*
**Operations**
```
📦 Kommission geliefert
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
📥 Kommission abgeholt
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
*Vertriebler-Text an die Landkarte angeglichen 15.12.2026 (stand live schon vorher so): Mit `{Unklar}` heißt er „Nachzählen“ und nennt das Unklare in der Infozeile.*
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
{leer Unklar}📋 Bestandsprüfung erfasst
{gesetzt Unklar}📋 Nachzählen
{leer Unklar}<i>{Store} · {Stadtteil}</i>
{gesetzt Unklar}<i>{Store} · {Unklar}</i>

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
📋 Bestand korrigiert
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
*`[Maintain] Inventory Check Reminder`, id = Store. Seit 15.12.2026 Token `{Prüfer}` (Vertriebler der letzten Prüfung, aus „Read last check“; scheitert das Lesen, geht die Meldung ohne Prüfer raus und die Klammer fällt weg).*
**Operations**
```
⏳ Bestandsprüfung fällig
<i>{Vertriebler} bei {Store}</i>

Zuletzt geprüft: {Datum} (von {Prüfer})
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
*`[Maintain] Critical Stock Check`, täglich: Die Sales App nennt Stores, deren engste Sorte neu unter 1 Woche reicht (seit 20.12.2026, vorher 2 Wochen). id = Store, Empfänger `Stores.Betreut von`, nur Vertriebler-Text (kein Operations-Text). `tokens`: Sorte, Reichweite („unter 1 Woche“ oder „ca. 1 Woche“, wie in der App), Weitere (leer = keine weitere Sorte unter 2 Wochen). Wortlaut aus der Landkarte, live 30.11.2026.*
**Vertriebler**
```
⚠️ Bestand kritisch
<i>{Store} · {Stadtteil}</i>

Engster Bestand: {Sorte}, reicht noch {Reichweite}.
{gesetzt Weitere}Dazu {Weitere} weitere unter 1 Woche.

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
⏰ Erinnerung erstellt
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
📮 Mahnung erstellt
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
*`({Saldoabruf})` statt eines eigenen Umfang-Tokens (Spec 7.2 nannte `{Umfang}`): Voller Saldo / Teilbetrag leitet der Renderer aus Betrag und Offen ab.*
**Operations**
```
💶 Auszahlung beantragt
<i>{Vertriebler} · {Rechnungsnummer}</i>

Provisionsrechnung: {Rechnungsnummer} (eingereicht {Datum})
Betrag: {Betrag} ({Saldoabruf})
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
💶 Provision ausgezahlt
<i>{Vertriebler} · {Rechnungsnummer}</i>

Provisionsrechnung: {Rechnungsnummer} (vom {Datum})
Betrag: {Betrag} (neuer Saldo {Offen})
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
*Seit 15.12.2026 Schritte nach der Benennungsregel (Grammatik oben), Kacheln statt Fließtext. Runde 26: Identifikator wandert in die (kursive) Infozeile. `task.telegram_missing` bleibt **gestrichen** (18.08.: ⚙ Telegram ID kommt aus dem Formular) — in Format-A noch gelistet, hier bewusst nicht.*

### `task.jtl_missing`
**Operations**
```
👉 JTL Datensatz anlegen
<i>Kunde & Lager für {Store}</i>

Erstkontakt: {Vertriebler} (angelegt am {Heute})
• Kunde anlegen: Kunden › {Straße / Nr.}, {Postleitzahl} {Stadt}
• Lager anlegen: Lager › {Store}
• Store aktualisieren: in Airtable; Stores › {Store} › ID
```

### `task.jtl_stock`
**Operations**
```
👉 Lager buchen (JTL)
<i>{Store} · {ID}</i>

• Umlagerung buchen: Lager › {ID} › Wareneingang

<i>Geliefert am {Datum}</i>
```

### `task.jtl_inventory_date`
**Operations**
```
👉 Prüfdatum setzen (JTL)
<i>{Store} · {⚙ Store ID}</i>

• Kunde aktualisieren: Kunden › {Kundennummer} › Letzte Bestandsprüfung

<i>Geprüft am {Datum}</i>
```

### `task.jtl_return` · NEU 05.11.2026
**Operations**
```
👉 Rückholung buchen (JTL)
<i>{Store} · {ID}</i>

• Umlagerung buchen: Lager › {Store} › Neue Umlagerung

<i>Zurückgeholt am {Datum}</i>
```

### `task.jtl_payment`
**Operations**
```
👉 Zahlung setzen (JTL)
<i>{Store} · {ID}</i>

Zahlbetrag: {Zahlbetrag}
• Zahlung setzen: Verkauf › {ID}

<i>Bezahlt am {Zahldatum}</i>
```
*Wortlaut an die Landkarte angeglichen 30.11.2026: `{Zahldatum}` statt `{Datum}`, kommt im ctx von `invoice.paid` (`task_key`, → [[notify]]). Seit 21.12.2026 auch bei Teilzahlung (Sender `[Process] Lexware Payment (Invoice · Store)`) und mit `{Zahlbetrag}` (Geld, Betrag dieser Zahlung): Die App zeigt ihn als zweite Kachel „Zahlbetrag“ statt des Rechnungsbetrags.*

### `task.jtl_refund` · NEU 08.11.2026
**Operations**
```
👉 Gutschrift verrechnen (JTL)
<i>{Store} · {ID}</i>

• Zahlung setzen: Verkauf › offene Rechnung
• Status setzen: Verkauf › {ID} › Verrechnet
```
*Zweite Meldung zu `refund.settled` (`task_key`), seit 13.12.2026 nur ohne `Gutschriften.Verrechnet mit`.*

### `task.lexware_refund` · NEU 13.12.2026
*Eigener Aufruf aus `[Process] Lexware Voucher (Invoice · Store)` (Route „Credit payment“), hängt an `Umsätze`. `{Gutschriften}` = `Verrechnete Gutschriften` im Klartext.*
**Operations**
```
👉 Gutschrift zuordnen (Lexware)
<i>{Store} · {ID}</i>

Schritte · Überweisung
• Umsatz zuordnen: in Lexware; Finanzen › Umsätze › {ID}
• Differenz erfassen: in Lexware; Finanzen › Umsätze › {Gutschriften}
Schritte · Barzahlung
• Zahlung erfassen: in Lexware; Belege › {ID}
• Buchung erfassen: in Lexware; Finanzen › Kassenbuch › {Gutschriften}

<i>Fällig am {⚙ Fällig am}</i>
```

### `task.jtl_lock_stock` · NEU 18.11.2026 · eigene Meldung seit 18.12.2026
*`[Process] JTL Voucher (Delivery)`, erster Lieferschein eines Kommission-Stores (Wechsel auf Eigenbestand). Seit 18.12.2026 eigene Meldung (`key`), `store.model_changed` entfällt. Hängt am Store, ctx: Modell, Vorher, Lieferschein, Datum.*
**Operations**
```
👉 Abrechnung wechseln (JTL)
<i>{Store}</i>

Modell: {Modell} (vorher {Vorher})
Eigenbestand seit: {Datum} (Lieferschein {Lieferschein})
• Kunde aktualisieren: Kunden › {Kundennummer} › Kundengruppe; Kunden › {Kundennummer} › Eigenbestand seit
• Lager aktualisieren: Lager › {Store} › Auslieferung sperren
```

### `task.jtl_inventory_count` · NEU 18.11.2026
*Zweite Meldung zu `refund.created` (`task_key`), hängt an `Gutschriften`. Nur bei `Stores.Modell` = Kommission; das entscheidet der Worker.*
**Operations**
```
👉 Bestand korrigieren (JTL)
<i>{Store} · {ID}</i>

• Inventur durchführen: Lager › Inventur › {Store}
```

### `task.partner_tier` · NEU 17.11.2026 · Wortlaut 18.11.2026
*Zweite Meldung zu `store.tier_reached` / `store.tier_adjusted` (`task_key`), gleiche Felder und Token.*
**Operations**
```
👉 Partnerstufe setzen (JTL)
<i>{Store} · {Stufe}</i>

• Kunde aktualisieren: Kunden › {Kundennummer} › Label Partnerstufe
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

Jahresbonus: {Guthaben} (Restguthaben, brutto)
• Auftrag erstellen: Kunden › {Kundennummer} › Auftrag
• Rechnung erstellen: Kunden › {Kundennummer} › Rechnung

<i>Geliefert am {Datum}</i>
```

### `task.terms_missing`
*Nur ctx, aus „Build ctx“ in `[Process] Lexware Voucher (Invoice · Store)`: Vertriebler, Store, Leistungsdatum, ID, Rechnungsdatum (live gelesen 15.12.2026). `{Gültig für}` schickt der Sender noch nicht; bis dahin fällt die Zeile „Kondition anlegen“ weg (alle Token leer).*
**Operations**
```
👉 Konditionen prüfen
<i>{Store} · {ID}</i>

• Rechnung prüfen: in Lexware; Belege › {ID} › Leistungsdatum
• Kondition anlegen: in Airtable; Konditionen › {Gültig für} › Gültig ab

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

### `task.jtl_refund_fix` · NEU 15.12.2026
*`[Process] Lexware Voucher (Refund · Store)`, die JTL-Gutschrift ist falsch: Menge über dem Offenen (`{Positionen}`, Abschnitt mit einer Zeile je Sorte, dazu `{Prüfnummer}`, `{Prüfdatum}` der letzten Prüfung) oder Kundennummer ist kein Store bzw. Vertriebler fehlt (`{Grund}` statt Positionen). id = Store, `tokens`: ID (RK-…), Datum, Betrag, MwSt (geld). Verlauf fest `gutschrift_fix`. `{Kundennummer}` = `Stores.ID`.*
**Operations**
```
👉 Gutschrift korrigieren (JTL)
<i>{Store}</i>

Gutschrift: {ID} (vom {Datum})
Betrag: {Betrag} (inkl. {MwSt} MwSt.)
{gesetzt Grund}Grund: {Grund}
• Gutschrift stornieren: Verkauf › {ID}
• Gutschrift erstellen: Kunden › {Kundennummer} › Gutschrift

{gesetzt Positionen}Abschnitt · Abweichende Positionen
{Positionen}
```

## ⚙️ System · Topic 583
*Titel „X aktualisiert" · seit 15.12.2026 keine Infozeile, Kachelpaar + Schritte (alle gelaufen, Spec Mitteilungs-Blätter Teil 4) · **kein Datum** (die App führt die Eingangszeit, vorher stempelte Telegram die Sendezeit). Zähler-Token ctx.*

### `sync.products` · feuert nur bei materieller Änderung
*15.11.2026: an die Vorlage im Hub angeglichen, Anlegen und Ändern getrennt (`a` bis `f` aus „Build report“).*
**Operations**
```
⚙️ Produkte aktualisiert

Neu: {a} Produkte ({c} Varianten · {f} Preise)
Geändert: {b} Produkte ({d} Varianten · {e} Preise)

• Produkte gelesen: in Shopify; Produkte
• Produkte übernommen: in Airtable; Produkte · Varianten · Preise
```

### `sync.stores` · Runde 26: R24-Streichung zurückgenommen
*12.11.2026: Richtung berichtigt, `[Sync] Google Places to Shopify` schreibt nach Shopify. Bricht der Lauf ab, kommt `error.sync_aborted` mit Verlauf `sync_stores`. Seit 15.12.2026 abends `{Was}` aus „Build report“: „N übersprungen“, wenn Shopify Felder abgelehnt hat, sonst „Öffnungszeiten“.*
**Operations**
```
⚙️ Stores aktualisiert

Geprüft: {Stores} Stores (im Store-Finder)
Geändert: {Öffnungszeiten} Stores ({Was})

• Place Details gelesen: in Google; Places API › {Stores} Stores
• Inhalt aktualisiert: in Shopify; Metaobjekte › Store
```

### `sync.inventory` · Runde 26: 10.08.-Streichung zurückgenommen
*Je Store ein Aufruf mit `{Store}` (wie der Emitter `[Sync] Airtable to Shopify` sendet). Seit 15.12.2026 trägt „Compare stock“ `Gelistet`, `Geändert`, `Neu`, `Entfernt` (Sorten) statt `Varianten`.*
**Operations**
```
⚙️ Bestand aktualisiert

Sortiment: {Gelistet} Sorten (im Store verfügbar)
Geändert: {Geändert} Sorten ({Neu} neu · {Entfernt} entfernt)

• Bestand gelesen: in Airtable; Bestände › {Store}
• Inhalt aktualisiert: in Shopify; Metaobjekte › {Store}
```

### `sync.webhooks` · ohne Text seit 15.12.2026
*`[Maintain] Airtable Webhooks` sendet weiter, die Zeile hat keinen `text` mehr: keine Meldung an die App (Spec Mitteilungs-Blätter 7.1, Webhooks sind Wartung, kein Abgleich).*

*`system.heartbeat` bleibt gestrichen. Abbrüche laufen über `error.sync_aborted`.*

---

## 🛑 Störungen · Topic 584
*Seit 15.12.2026 (Spec Mitteilungs-Blätter Teil 5, Selbstheilung): Betreff + kursive Infozeile, Kacheln nur, wo der Fall sie trägt, darunter der **Verlauf** des Laufs (unten). `Grund:`, `Folge:` und die 👉-Zeile entfallen; den Knopf im Blatt leitet die App aus Schlüssel und Fehlerschritt ab. Eigene Blätter nur, wo ein Mensch entscheidet oder liefert; alles andere ist das Auffangblatt `error.sync_aborted`. Entfallen samt Sendern und Zeile der Landkarte: `error.reminder_unmatched`, `error.lexware_orphan`, `error.store_partial`, `error.salesperson_failed`, seit 15.12.2026 abends auch `error.payment_unmatched` und `error.refund_blocked` (Sender melden `error.sync_aborted`, make-library PR 19).*

### `error.sync_aborted`
*Auffangblatt jedes Laufs. `verlauf: '*'`: Der Sender wählt die Vorlage über `tokens` `Verlauf` und nennt `Fehlerschritt`; dazu `Szenario`, `Szenario-ID`, `Stufe`, die Kachel-Token der Vorlage und `Daten` (→ [[notify]]). `{Fehler}` nur noch von Sendern ohne Verlauf (z. B. `[Sync] Shopify to Airtable`, `[Process] Lexware Payment (Invoice · Store)` Weg „No match“, `[Process] Lexware Payment (Invoice · Salesperson)`, `[Dispatch] Lexware Voucher` Weg „Invoice with RK number“).*
```
🛑 Lauf abgebrochen
<i>{Szenario} · {Stufe}</i>

{gesetzt Fehler}Fehler: {Fehler}
```

### `error.store_failed`
*Nur noch „kein Stadtteil“ (`[Create] Store`, Weg „No district“, `Stores.Stadt` steht für die Auswahl in der App). Verlauf fest `store`, id = Store.*
```
🛑 Store unvollständig
<i>{Store} · {Stufe}</i>
```

### `error.return_failed` · NEU 05.11.2026 · Wortlaut 15.12.2026
*Hängt an `Belege` (`{ID}` = BLG-Nummer), Verlauf fest `rueckholung_gate`. Nur noch unklare Positionen (Gate von `[Process] Upload Voucher (Return)`); Resolver, Store, Vertriebler und Kondition melden `error.sync_aborted`. `tokens`: Rückholdatum, Rückholnummer, Stück, Anzahl, seit 18.12.2026 Gewicht (kg, Σ Menge × Grammatur der zugeordneten Positionen, leer, wenn einer die Grammatur fehlt), Prüfnummer, Positionen (eine Zeile je unklare Position: Menge, Gelesenes, Grund, Vorschlag).*
```
🛑 Rückholung fehlt
<i>{ID} · Buchungsprüfung</i>

Rückholung: {Rückholdatum} ({Rückholnummer})
{gesetzt Gewicht}Volumen: {Stück} Stück (entspricht {Gewicht} kg)
{leer Gewicht}Volumen: {Stück} Stück ({Anzahl} Positionen)

Abschnitt · Unklare Positionen
{Positionen}
```

### Verläufe · NEU 15.12.2026
*Code-Konstante `VERLAUF` in „Map event“. Eine Zeile je Schritt; `!` vorn = Auslöser oder Vorlauf (immer ✓), `{gesetzt X}`/`{leer X}` vorn wie in Vorlagen, `📄` am Ende = Schritt öffnet das PDF des Belegs. Der Fehlerschritt kommt als Token `Fehlerschritt`, sonst gilt der genannte. Zustände, Datum und Uhrzeit setzt „Build text“ (→ [[notify]]). Eine Variante kann den Datensatz der Zeile ersetzen (id = …) und Kacheln vor den Verlauf hängen.*

#### `store` · `[Create] Store`, `error.store_failed`
*id = Stores · Fehlerschritt ohne Angabe: Adresse gelesen*
```
!Store angelegt: in Sales App; Stores › {Store}
Place Details gelesen: in Google; Places API › {Store}
Adresse gelesen: in LocationIQ; Reverse Geocoding › {Store}
Inhalt aktualisiert: in Shopify; Metaobjekte › {Store}
Stadtteil zugeordnet: in Airtable; Stores › {Store} › Stadtteil
Kontakt angelegt: in Lexware; Kontakte › {Store}
Store aktualisiert: in Airtable; Stores › {Store} › Lexware ID
Post gesendet: in Telegram; Kanäle › {Stadt}
```

#### `vertriebler` · `[Create] Salesperson`
*id = Vertriebler · Fehlerschritt ohne Angabe: Kontakt angelegt*
```
!Vertriebler angelegt: in Sales App; Vertrieb › {Vertriebler}
Kontakt angelegt: in Lexware; Kontakte › {Vertriebler}
Vertriebler aktualisiert: in Airtable; Vertriebler › {Vertriebler} › Lexware ID
Begrüßung gesendet: in Sales App; Mitteilungen › {Vertriebler}
```

#### `lieferung` · `[Dispatch] Upload Voucher` (Buchungsweg Lieferung)
*id = Belege · Fehlerschritt ohne Angabe: Lieferung angelegt*
```
!Beleg hochgeladen: in Sales App; Vorgänge › {Store} 📄
Lieferung angelegt: in Airtable; Lieferungen › {Store}
Inhalt aktualisiert: in Shopify; Metaobjekte › {Store}
Post gesendet: in Telegram; Kanäle › {Stadt}
```

#### `pruefung` · `[Dispatch] Upload Voucher` (Buchungsweg Bestandsprüfung)
*id = Belege · Fehlerschritt ohne Angabe: Bestandsprüfung angelegt*
```
!Beleg hochgeladen: in Sales App; Vorgänge › {Store} 📄
Bestandsprüfung angelegt: in Airtable; Bestandsprüfungen › {Store}
Inhalt aktualisiert: in Shopify; Metaobjekte › {Store}
```

#### `rueckholung` · `[Dispatch] Upload Voucher` (Buchungsweg Rückholung)
*id = Belege · Fehlerschritt ohne Angabe: Bestandsprüfung angelegt*
```
!Beleg hochgeladen: in Sales App; Vorgänge › {Store} 📄
Bestandsprüfung angelegt: in Airtable; Bestandsprüfungen › {Store}
Rückholung angelegt: in Airtable; Lieferungen › {Store}
```

#### `rueckholung_gate` · `error.return_failed`
*id = Belege · Fehlerschritt ohne Angabe: Bestandsprüfung angelegt*
```
!Beleg hochgeladen: in Sales App; Vorgänge › {Store} 📄
Bestandsprüfung angelegt: in Airtable; Bestandsprüfungen › {Prüfnummer}
Rückholung angelegt: in Airtable; Lieferungen › {Rückholnummer}
```

#### `gutschrift` · `[Process] Lexware Voucher (Refund · Store)`
*id = Stores · Fehlerschritt ohne Angabe: Gutschrift angelegt · Kacheln vor dem Verlauf: `Gutschrift: {Gutschrift} (vom {Datum})`, `Betrag: {Betrag} (inkl. {MwSt} MwSt.)`*
```
!Gutschrift erstellt: in JTL; Verkauf › {Gutschrift} ({Datum})
!Gutschrift gebucht: in Lexware; Belege › {Gutschrift} ({Datum})
{gesetzt Kontakt}Kontakt zugeordnet: in Lexware; Belege › {Gutschrift} › Kontakt
Gutschrift angelegt: in Airtable; Gutschriften › {Gutschrift}
{gesetzt Status}Status gesetzt: in Airtable; Gutschriften › {Gutschrift} › {Status}
{gesetzt Beleg}Beleg angelegt: in Airtable; Belege › {Gutschrift}
```

#### `gutschrift_fix` · `task.jtl_refund_fix`
*ohne eigenen Datensatz · Fehlerschritt ohne Angabe: Gutschrift angelegt*
```
{gesetzt Prüfnummer}!Bestandsprüfung angelegt: in Airtable; Bestandsprüfungen › {Prüfnummer} ({Prüfdatum})
!Gutschrift erstellt: in JTL; Verkauf › {ID} ({Datum})
!Gutschrift gebucht: in Lexware; Belege › {ID} ({Datum})
Gutschrift angelegt: in Airtable; Gutschriften › {ID}
```

#### `rechnung` · `[Process] JTL Voucher (Reminder)`
*id = Belege · Fehlerschritt ohne Angabe: Umsatz angelegt · Kacheln vor dem Verlauf: `Rechnung: {Rechnung} (vom {Rechnungsdatum})`, `Betrag: {Betrag} (inkl. {MwSt} MwSt.)`*
```
!Rechnung erstellt: in JTL; Verkauf › {Rechnung} ({Rechnungsdatum})
Rechnung gebucht: in Lexware; Belege › {Rechnung} ({Rechnungsdatum})
Umsatz angelegt: in Airtable; Umsätze › {Rechnung}
{gesetzt Erinnerung}!Zahlungserinnerung erstellt: in JTL; Verkauf › {Rechnung} ({Erinnerung}) 📄
{gesetzt Erinnerung}Status gesetzt: in Airtable; Umsätze › {Rechnung} › Überfällig
```

#### `umsatz` · `[Process] Lexware Voucher (Invoice · Store)`
*id = Umsätze · Fehlerschritt ohne Angabe: Umsatz angelegt · Kacheln vor dem Verlauf: `Rechnung: {Rechnung} (vom {Rechnungsdatum})`, `Betrag: {Betrag} (inkl. {MwSt} MwSt.)`*
```
!Rechnung erstellt: in JTL; Verkauf › {Rechnung} ({Rechnungsdatum})
!Rechnung gebucht: in Lexware; Belege › {Rechnung} ({Rechnungsdatum})
Umsatz angelegt: in Airtable; Umsätze › {Rechnung}
{gesetzt Status}Status gesetzt: in Airtable; Umsätze › {Rechnung} › {Status}
Beleg angelegt: in Airtable; Belege › {Rechnung}
Positionen angelegt: in Airtable; Umsätze › {Rechnung} › Umsatzpositionen
Beleg zugeordnet: in Airtable; Umsätze › {Rechnung} › Belege
```

#### `zahlung` · `[Process] Lexware Voucher (Invoice · Store)` („Set payment“), `[Process] Lexware Payment (Invoice · Store)`, `[Dispatch] Lexware Payment`
*id = Umsätze · Fehlerschritt ohne Angabe: Status gesetzt · Kacheln vor dem Verlauf: `Rechnung: {Rechnung} (vom {Rechnungsdatum})`*
```
!Rechnung erstellt: in JTL; Verkauf › {Rechnung}
!Rechnung gebucht: in Lexware; Belege › {Rechnung}
Umsatz angelegt: in Airtable; Umsätze › {Rechnung}
!Zahlung erfasst: in Lexware; Belege › {Rechnung}
Status gesetzt: in Airtable; Umsätze › {Rechnung} › {Status}
```

#### `sync_stores` · `[Sync] Google Places to Shopify`
*ohne eigenen Datensatz · Fehlerschritt ohne Angabe: Inhalt aktualisiert · Kacheln vor dem Verlauf: `Geprüft: {Geprüft} Stores (von {Stores} im Store-Finder)`, `Geändert: {Geändert} Stores ({Was})`*
```
Place Details gelesen: in Google; Places API › {Store}
Inhalt aktualisiert: in Shopify; Metaobjekte › {Store}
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
