# Nachrichten-Übersicht

> Zeigt pro Anlass, **was in welchen Channel gepostet wird** — mit **ausgefüllten Beispielwerten** statt Token. Alle Familien auf **Runde 26 (Stand 2026-08-18)**; die Operations-Texte der Mitteilungs-Blätter (Kacheln, Schritte, Verlauf) **Stand 2026-12-15**, mit dem Code des Hubs („Map event“ und „Build text“, live gelesen 15.12.2026) und den Beispieldaten unten gerendert. Infozeilen sind in den Live-Templates durchgängig kursiv (Q1), die Betreffzeile fett; hier plain gerendert, Fettes im Text als `**…**`.
>
> Die **Wortlaut-Templates** (mit Token) sind die Text-SSoT in [[catalog]]; die **Mechanik** (Renderer, Token-Regeln, Channels) steht in [[notify]]. Hier steht keine Wahrheit, sondern die *Ansicht*. Katalog und Landkarte des Hubs sind seit 30.11.2026 angeglichen; die Statusangaben unten (`gebaut · … ausstehend`) stammen teils aus der Bauzeit und sind nicht alle nachgezogen, im Zweifel gilt das Live-Szenario.

**Beispieldaten:** Vertriebler `Max Berger` · Store `Kiosk Nordstern` (JTL-Kundennummer `10132`) · Stadtteil `Linden` · `30449 Hannover` · `Limmerstraße 12` · Lieferung `UL-10042-1` · Rechnung `RG-10128-1` (12.08.2026, fällig 26.08.2026) · Nettoverkaufswert `248,50 €` · Gesamtkosten `96,00 €` · Kostenanteil `28,80 €` · `60 Einheiten` · Bestandsdifferenz `12 Einheiten` / `41,00 €` · Nettoumsatz `312,40 €` · Provision `46,86 €` · Ertrag `78,10 €` · offener Saldo `134,20 €` · Auszahlung `150,00 €`.

**Register:** **Operations** (Admin in der Sales App, Thema aus dem Schlüssel; bis 29.11.2026 Telegram-Forum mit Topic) · **Vertriebler** (Sales App; bis 30.11.2026 auch persönlicher Telegram-Kanal) · **City** (öffentlicher Telegram-Stadtkanal). Die Topic-Nummern unten sind nur noch Doku.

**Status:** `live` = Emitter postet · `gebaut · … ausstehend` = Emitter/Klingel gebaut, Reimport in Make (bzw. Import des neuen Szenarios) noch offen · `geplant` = hängt an einem noch zu bauenden Trigger · `offen` = Meldung definiert, Emitter/Trigger fehlt · `gestrichen` = nicht aktiv.

---

## 📥 Vorgänge — ein Anlass, alle Register

### 🎉 `store.created` — Neuer Store · `live`
**Operations** — 📥 Vorgänge · 586
```
🎉 Neuer Store
Kiosk Nordstern · Linden

Akquiriert von: Max Berger
Stadtteil: Linden (Hannover)
```
**Vertriebler**
```
🎉 Neuer Store erfasst
Kiosk Nordstern · 30449 Hannover
```
**City** (mit Foto)
```
🎉 Neuer Partner
Kiosk Nordstern · Limmerstraße 12

🕒 Öffnungszeiten
Mo–Do    08:30–23:30
Fr–Sa    durchgehend
So       09:00–23:30

Google Maps öffnen → https://maps.google.com/…
```
**Begleitend** → 👉 `task.jtl_missing` · 🛑 `error.store_failed` (kein Stadtteil) · 🛑 `error.sync_aborted` (Verlauf `store`)

### 🏅 `store.tier_reached` — Partnerstufe erreicht · `live 18.11.2026` · NEU
**Operations** — 📥 Vorgänge · 586
```
🏅 Partnerstufe erreicht
Kiosk Nordstern · Silber

Stufe: Silber (vorher Bronze)
Jahresbonus: 400,00 € (einlösbar 2027)
```
**Vertriebler** (Stores.Betreut von)
```
🏅 Partnerstufe erreicht
Kiosk Nordstern · Silber

Jahresbonus: **400,00 €**
```
**Begleitend** → 👉 `task.partner_tier` (zweite Meldung)
*Emitter: `[Maintain] Partner Tier Check`.*

### 🏅 `store.tier_adjusted` — Partnerstufe angepasst · `live 18.11.2026` · NEU
**Operations** — 📥 Vorgänge · 586
```
🏅 Partnerstufe angepasst
Kiosk Nordstern · Bronze

Stufe: Bronze (vorher Gold)
Jahresbonus: 150,00 € (einlösbar 2027)
```
**Vertriebler** (Stores.Betreut von): Kopf wie Operations, darunter „Vorher: Gold“ und „Jahresbonus: **150,00 €**“. Bei „Keine Stufe“ ohne Bonuszeile.
**Begleitend** → 👉 `task.partner_tier` (zweite Meldung)
*Emitter: `[Maintain] Partner Tier Check`, am 01.01. oder nach einem Storno.*

### ✅ `store.probation_passed` — Probezeit bestanden · `live 19.11.2026` · NEU
**Operations** — 📥 Vorgänge · 586
```
✅ Probezeit bestanden
Kiosk Nordstern · Linden-Nord

Erste Lieferung: 17.09.2026
```
**Vertriebler** (Stores.Betreut von)
```
✅ Probezeit bestanden
Kiosk Nordstern · Linden-Nord

Der Store ist jetzt **aktiver Partner**.
```
*Emitter: `[Maintain] Store Probation Check`.*

### 🔁 `store.model_changed` — Modell umgestellt · `live` · NEU
**Operations** — 📥 Vorgänge · 586
```
🔁 Modell umgestellt
Kiosk Nordstern · Eigenbestand

Abrechnung: Eigenbestand (vorher Kommission)
Eigenbestand seit: 19.10.2026 (Lieferschein AF-10163-1-001)
```
**Vertriebler** — — · **City** — —
**Begleitend** → 👉 `task.jtl_lock_stock` (zweite Meldung, seit 18.11.2026)
*Emitter: `[Process] JTL Voucher (Delivery)`, nur beim ersten Lieferschein eines Kommission-Stores; kommt zusammen mit `delivery.note_booked`.*

### 🤝 `salesperson.created` — Neuer Vertriebler · `live`
**Operations** — 📥 Vorgänge · 586
```
🤝 Neuer Vertriebler
Max Berger · Hannover
```
**Vertriebler** — kein Kanal (existiert bei Anlage noch nicht) · **City** — —
**Begleitend** → 🛑 `error.sync_aborted` (Verlauf `vertriebler`)

### 👋 `salesperson.onboarded` — Onboarding · `gebaut · eingesetzt · Produktivlauf ausstehend`
**Vertriebler**
```
👋 Willkommen bei selectedleafs, Max
Hier siehst du ab sofort alles zu deinen Stores.

Deine Konditionen
• 15 % Provision auf jeden bezahlten Store-Umsatz
• fairer 30 %-Kostensplit, abgezogen bei Lieferung

Deine Auszahlung
• jederzeit ab min. 250 € offenem Saldo
• Rechnung in der App über „+“ einreichen oder per Mail an invoice@selectedleafs.com

Deine einzige Pflicht
• mindestens eine Bestandsprüfung alle 30 Tage

Neue Stores legst du in der App über „+“ an.

Schön, dass du dabei bist. Bei Fragen melde dich direkt bei Joscha.
```

### 📦 `delivery.booked` — Lieferung · `live`
**Operations** — 📥 Vorgänge · 586
```
📦 Kommission geliefert
Max Berger bei Kiosk Nordstern

Nettoverkaufswert: 248,50 €
Gesamtkosten: 96,00 €

⚠️ Protokoll ohne Unterschrift.

Geliefert am 12.08.2026
```
**Vertriebler**
```
📦 Lieferung erfasst
Kiosk Nordstern · 60 Einheiten

Nettoverkaufswert: 248,50 €
Dein Kostenanteil: 28,80 €

Geliefert am 12.08.2026
```
**City** — Restock (`city.restock`)
```
📦 Frisch aufgefüllt
Kiosk Nordstern · Linden

Indo Fusion (White), Suma Rush (White), Borneo Lift (Green)

Google Maps öffnen → https://maps.google.com/…
```
**City** — neue Sorten (`city.strain_new`, ein Sammelpost je Lieferung)
```
🌿 Neue Sorten verfügbar
Kiosk Nordstern · Linden

• Java Spark (White)
• Bali Oasis (Green)

Ab sofort vor Ort erhältlich.

Google Maps öffnen → https://maps.google.com/…
```
**Begleitend** → 👉 `task.jtl_stock`

### 📦 `delivery.note_booked` — Lieferung per Lieferschein · `live` · NEU
**Operations** — 📥 Vorgänge · 586
```
📦 Ware geliefert
Max Berger bei Kiosk Nordstern

Nettoverkaufswert: 248,50 €
Gesamtkosten: 96,00 €

Geliefert am 12.08.2026
```
**Vertriebler** — wie `delivery.booked` („📦 Lieferung erfasst")
**City** — wie `delivery.booked` (über `[Sync] Airtable to Shopify`, restock)
**Begleitend** → beim ersten Lieferschein 🔁 `store.model_changed` · **kein** 👉 `task.jtl_stock` (JTL liefert aus dem eigenen Lager)

### 🪧 `delivery.equipment` — Inventar-Lieferung · `live`
*Reine Ausstattung (Display, Vitrine). `{Inventar}` kommt als ctx vom Liefer-Worker, eine Zeile je Artikel.*
**Operations** — 📥 Vorgänge
```
🪧 Inventar übergeben
Max Berger bei Kiosk Nordstern

1x Vitrine
Gesamtkosten: 96,00 €

Geliefert am 12.08.2026
```
**Vertriebler**
```
📦 Lieferung erfasst
Kiosk Nordstern · Inventar

Dein Kostenanteil: 28,80 €

Geliefert am 12.08.2026
```

### 📥 `delivery.returned` — Rückholung · `live`
**Operations** — 📥 Vorgänge · 586
```
📥 Kommission abgeholt
Max Berger bei Kiosk Nordstern

Nettoverkaufswert: 248,50 €
Gesamtkosten: 96,00 €

⚠️ Protokoll ohne Unterschrift.

Zurückgeholt am 12.08.2026
```
**Vertriebler**
```
📥 Rückholung erfasst
Kiosk Nordstern · 60 Einheiten

Nettoverkaufswert: 248,50 €
Dein Kostenanteil: 28,80 €

Die Kosten wurden deinem Saldo gutgeschrieben.

Zurückgeholt am 12.08.2026
```
**City** — — (Leerbestand nie im Feed)
**Begleitend** → 👉 `task.jtl_return` · 👉 `task.jtl_inventory_date` (die Rückholung bucht auch eine Bestandsprüfung) · bei Gate-Blockade 🛑 `error.return_failed`
*Beträge ohne Vorzeichen; Rückholungen buchen intern negativ (`{abs …}`).*

### 📋 `inventory.checked` — Bestandsprüfung · `live`
**Operations** — 📥 Vorgänge · 586
```
📋 Bestand geprüft
Max Berger bei Kiosk Nordstern

Gesamtdifferenz: 12 Einheiten
Nettoverkaufswert: 41,00 €

⚠️ Inventar nicht geprüft.
⚠️ Protokoll ohne Unterschrift.
⚠️ 1 Zeile unklar

Geprüft am 12.08.2026
```
**Vertriebler**
```
📋 Nachzählen
Kiosk Nordstern · 1 Zeile unklar

Gesamtdifferenz: 12 Einheiten
Nettoverkaufswert: **41,00 €**

⚠️ Inventar nicht geprüft.
⚠️ Protokoll ohne Unterschrift.
⚠️ 1 Zeile unklar

Geprüft am 12.08.2026
```
**City** — —
**Begleitend** → 👉 `task.jtl_inventory_date`

### 📋 `inventory.corrected` — Bestand nachgetragen · `gebaut · Import ausstehend`
*Auslöser `[Process] Manual Action (Inventory Correction)` nach Buchung oder Statuswechsel (06.11.2026).*
**Operations** — 📥 Vorgänge · 586
```
📋 Bestand korrigiert
Max Berger bei Kiosk Nordstern

Gesamtdifferenz: 14 Einheiten
Nettoverkaufswert: 48,50 €

⚠️ 1 Zeile unklar

Geprüft am 12.08.2026
```
**Vertriebler**
```
📋 Bestandsprüfung nachgetragen
Kiosk Nordstern · Linden

Gesamtdifferenz: 14 Einheiten
Nettoverkaufswert: 48,50 €

⚠️ 1 Zeile unklar

Geprüft am 12.08.2026
```
**City** — —

### ⏳ `inventory.due` — Prüfung fällig · `gebaut · Import ausstehend`
*Auslöser ist das eigene Szenario `[Maintain] Inventory Check Reminder` (Schedule tgl. ~07:00, gebaut 18.08.2026 — Import + Schedule-Aktivierung noch offen). Vertrag siehe [[scenarios]].*
**Operations** — 📥 Vorgänge · 586
```
⏳ Bestandsprüfung fällig
Max Berger bei Kiosk Nordstern

Zuletzt geprüft: 12.08.2026 (von Max Berger)
```
**Vertriebler**
```
⏳ Bestandsprüfung fällig
Kiosk Nordstern · Linden

👉 Zeit für einen Besuch
Routenplanung öffnen → https://maps.google.com/…

Letzte Prüfung: 12.08.2026
```
**City** — —

### ⚠️ `inventory.critical` — Bestand kritisch · `live`
*Auslöser `[Maintain] Critical Stock Check` (tägl. 08:00): Die Sales App nennt Stores, deren engste Sorte neu unter 2 Wochen reicht. Nur Vertriebler, kein Operations-Text. Vertrag siehe [[scenarios]].*
**Operations** — —
**Vertriebler**
```
⚠️ Bestand kritisch
Kiosk Nordstern · Linden

Engster Bestand: Indo Fusion 25 g, reicht noch unter 1 Woche.
Dazu 2 weitere unter 2 Wochen.

👉 Zeit zum Auffüllen
Routenplanung öffnen → https://maps.google.com/…
```
**City** — —

### 🧾 `invoice.created` — Rechnung erstellt · `live`
**Operations** — 📥 Vorgänge · 586
```
🧾 Rechnung erstellt
Kiosk Nordstern · RG-10128-1

Nettoumsatz: 312,40 €
Ertrag nach Provision: 78,10 €

⚠️ Umsatz ohne Bestandsprüfung.

Fällig am 26.08.2026
```
**Vertriebler**
```
🧾 Neuer Umsatz
Kiosk Nordstern · RG-10128-1

Nettoumsatz: 312,40 €
Deine Provision: 46,86 €

👉 Bitte leite die Rechnung an deinen Ansprechpartner vor Ort weiter.

Fällig am 26.08.2026
```
**Begleitend** → 👉 `task.terms_missing`

### ✅ `invoice.paid` — Rechnung bezahlt · `live`
**Operations** — 📥 Vorgänge · 586
```
✅ Zahlungseingang
Kiosk Nordstern · RG-10128-1

Saldo Max (offen): 134,20 €

ℹ️ Mit Skonto bezahlt.
```
**Vertriebler**
```
✅ Zahlungseingang
Kiosk Nordstern · RG-10128-1

Deine Provision: +44,52 €
Dein Saldo (offen): 134,20 €

ℹ️ Mit Skonto bezahlt.
```
*Ops-⚠️ „Zahlung nach Mahnung.“ nur konditional (`{gesetzt Gemahnt}`): fällt weg, wenn pünktlich gezahlt (wie hier). ℹ️ nur bei Skonto (`{gesetzt Skonto}`, seit 20.11.2026). Provision = `Umsätze.Realprovision`, bei Skonto also weniger als bei `invoice.created`.*
**Begleitend** → 👉 `task.jtl_payment`

### ⏰ `invoice.reminder_filed` — Zahlungserinnerung · `live`
**Operations** — 📥 Vorgänge · 586
```
⏰ Erinnerung erstellt
Kiosk Nordstern · RG-10128-1

Fällig seit 26.08.2026
```
**Vertriebler**
```
⏰ Zahlungserinnerung versendet
Kiosk Nordstern · RG-10128-1

Fällig seit 26.08.2026
```
*`{Mahnstufe}` aus ctx (Zahlungserinnerung / Mahnung).*
**Begleitend** → 🛑 `error.sync_aborted` (Verlauf `rechnung`); wartet die Mahnung auf ihre Rechnung, meldet sie nichts (Belege.Hinweis „Wartet auf Rechnung …“)

### 📮 `invoice.dunning_filed` — Mahnung · `live`
**Operations** — 📥 Vorgänge · 586
```
📮 Mahnung erstellt
Kiosk Nordstern · RG-10128-1

Fällig seit 26.08.2026
```
**Vertriebler**
```
📮 Mahnung versendet
Kiosk Nordstern · RG-10128-1

Fällig seit 26.08.2026
```

### ↩️ `invoice.voided` — Storniert · `live`
**Operations** — 📥 Vorgänge · 586
```
↩️ Rechnung storniert
Kiosk Nordstern · RG-10128-1

Nettoumsatz: 312,40 €
Entgangener Ertrag: −78,10 €

Erstellt am 12.08.2026
```
**Vertriebler**
```
↩️ Rechnung storniert
Kiosk Nordstern · RG-10128-1

Nettoumsatz: 312,40 €
Entfallene Provision: −46,86 €

Erstellt am 12.08.2026
```

### ❌ `invoice.written_off` — Ausgebucht · `live`
**Operations** — 📥 Vorgänge · 586
```
❌ Rechnung ausgebucht
Kiosk Nordstern · RG-10128-1

Nettoumsatz: 312,40 €
Entgangener Ertrag: −78,10 €

Fällig seit 26.08.2026
```
**Vertriebler**
```
❌ Rechnung ausgebucht
Kiosk Nordstern · RG-10128-1

Entfallene Provision: −46,86 €

Der Betrag konnte leider nicht eingetrieben werden.

Fällig seit 26.08.2026
```

### 💶 `payout.created` — Provisionsrechnung erfasst · `live`
**Operations** — 📥 Vorgänge · 586
```
💶 Auszahlung beantragt
Max Berger · RG-10128-1

Provisionsrechnung: RG-10128-1 (eingereicht 12.08.2026)
Betrag: 150,00 € (Voller Saldo)
```
**Vertriebler**
```
🧾 Rechnung erfasst
RG-10128-1 · Voller Saldo

Betrag: 150,00 €

Auszahlung erfolgt in Kürze.
```

### 💶 `payout.settled` — Auszahlung abgeschlossen · `live`
**Operations** — 📥 Vorgänge · 586
```
💶 Auszahlung abgeschlossen
Max Berger · RG-10128-1

Provisionsrechnung: RG-10128-1 (vom 12.08.2026)
Betrag: 150,00 € (neuer Saldo 134,20 €)
```
**Vertriebler**
```
💶 Auszahlung unterwegs
RG-10128-1 vom 12.08.2026

Betrag: 150,00 €
Neuer Saldo: 134,20 €

Danke für deine Arbeit! :)
```

### ↩️ `refund.created` — Gutschrift erstellt · `live` · NEU
**Operations** — 📥 Vorgänge · 586
```
↩️ Gutschrift erstellt
Kiosk Nordstern · RK-10003-1

Gutschrift netto: 12,40 €
Provision: −1,48 €
```
**Vertriebler**: „↩️ Gutschrift erfasst“, Gutschrift netto, Provision bei Verrechnung fett.
**Begleitend** → 👉 `task.jtl_inventory_count` (zweite Meldung, nur bei Kommission, seit 18.11.2026)
*Emitter: `[Process] Lexware Voucher (Refund · Store)`.*

### ✅ `refund.settled` — Gutschrift verrechnet · `live` · NEU
**Operations** — 📥 Vorgänge · 586
```
✅ Gutschrift verrechnet
Kiosk Nordstern · RK-10003-1

Gutschrift netto: 12,40 €
Saldo Max (offen): 134,20 €
```
**Vertriebler**: Deine Provision −…, Dein Saldo (offen) fett.
**Begleitend** → 👉 `task.jtl_refund` (zweite Meldung, seit 13.12.2026 nur ohne `Verrechnet mit`)
*Emitter: `[Process] Lexware Voucher (Refund · Store)`.*

*`invoice.overdue` gestrichen (16.08.2026) — der Überfällig-Hinweis läuft über `reminder_filed`.*

---

## 👉 Aufgaben · 585
*Runde 26: Identifikator in der Infozeile. `task.telegram_missing` bleibt gestrichen (18.08.). `task.digest` **gestrichen** (nicht dormant — der 07:00-Lauf kommt nicht).*

### 👉 `task.jtl_missing` · `gebaut · Reimport 6820980 ausstehend`
```
👉 JTL Datensatz anlegen
Kunde & Lager für Kiosk Nordstern

Erstkontakt: Max Berger (angelegt am 15.12.2026)
• Kunde anlegen: Kunden › Limmerstraße 12, 30449 Hannover
• Lager anlegen: Lager › Kiosk Nordstern
• Store aktualisieren: in Airtable; Stores › Kiosk Nordstern › ID
```

### 👉 `task.jtl_stock` · `live`
```
👉 Lager buchen (JTL)
Kiosk Nordstern · UL-10042-1

• Umlagerung buchen: Lager › UL-10042-1 › Wareneingang

Geliefert am 12.08.2026
```

### 👉 `task.jtl_inventory_date` · `live`
```
👉 Prüfdatum setzen (JTL)
Kiosk Nordstern · 10132

• Kunde aktualisieren: Kunden › 10132 › Letzte Bestandsprüfung

Geprüft am 12.08.2026
```
*Emitter: `[Process] Upload Voucher (Inventory)` und `[Process] Upload Voucher (Return)`.*

### 👉 `task.jtl_return` · `live` · NEU
```
👉 Rückholung buchen (JTL)
Kiosk Nordstern · RETURN-10132-2026-08-12

• Umlagerung buchen: Lager › Kiosk Nordstern › Neue Umlagerung

Zurückgeholt am 12.08.2026
```

### 👉 `task.jtl_payment` · `gebaut · Reimport 6633991 ausstehend` · NEU
```
👉 Zahlung setzen (JTL)
Kiosk Nordstern · RG-10128-1

• Zahlung setzen: Verkauf › RG-10128-1

Bezahlt am 24.08.2026
```

### 👉 `task.jtl_refund` · `live`
```
👉 Gutschrift verrechnen (JTL)
Kiosk Nordstern · RK-10003-1

• Zahlung setzen: Verkauf › offene Rechnung
• Status setzen: Verkauf › RK-10003-1 › Verrechnet
```
*Zweite Meldung zu `refund.settled`, seit 13.12.2026 nur ohne `Gutschriften.Verrechnet mit`.*

### 👉 `task.lexware_refund` · `live 13.12.2026` · NEU
```
👉 Gutschrift zuordnen (Lexware)
Kiosk Nordstern · RG-10128-1

Schritte · Überweisung
• Umsatz zuordnen: in Lexware; Finanzen › Umsätze › RG-10128-1
• Differenz erfassen: in Lexware; Finanzen › Umsätze › RK-10003-1
Schritte · Barzahlung
• Zahlung erfassen: in Lexware; Belege › RG-10128-1
• Buchung erfassen: in Lexware; Finanzen › Kassenbuch › RK-10003-1

Fällig am 26.08.2026
```
*Eigener Aufruf aus `[Process] Lexware Voucher (Invoice · Store)`, wenn JTL auf der Rechnung eine Gutschrift verrechnet.*

### 👉 `task.jtl_lock_stock` · `live 18.11.2026` · NEU
```
👉 Abrechnung wechseln (JTL)
Kiosk Nordstern

Abrechnung: Eigenbestand (vorher Kommission)
Eigenbestand seit: 19.10.2026 (Lieferschein AF-10163-1-001)
• Kunde aktualisieren: Kunden › 10132 › Kundengruppe; Kunden › 10132 › Eigenbestand seit
• Lager aktualisieren: Lager › Kiosk Nordstern › Auslieferung sperren
```
*Zweite Meldung zu `store.model_changed` (Wechsel auf Eigenbestand).*

### 👉 `task.jtl_inventory_count` · `live 18.11.2026` · NEU
```
👉 Bestand korrigieren (JTL)
Kiosk Nordstern · RK-10003-1

• Inventur durchführen: Lager › Inventur › Kiosk Nordstern
```
*Zweite Meldung zu `refund.created`, nur bei `Stores.Modell` = Kommission.*

### 👉 `task.partner_tier` · `live 18.11.2026` · NEU
```
👉 Partnerstufe setzen (JTL)
Kiosk Nordstern · Silber

• Kunde aktualisieren: Kunden › 10132 › Label Partnerstufe
```

### 👉 `task.probation_review` · `live 19.11.2026` · NEU
```
👉 Probezeit entscheiden
Kiosk die Ecke · seit 188 Tagen

• Bezahlte Rechnungen: 0 von 2
• Status auf Aktiv setzen oder Rückholung planen

Erste Lieferung am 20.05.2026
```
*Vertriebler: „👉 Probezeit läuft ab“, gleiche Infozeile, Hinweis zur Abstimmung mit Joscha. Wöchentlich bis zur Entscheidung; Emitter: `[Maintain] Store Probation Check`.*

### 👉 `task.bonus_redeem` · `live 18.11.2026` · NEU
```
👉 Jahresbonus einlösen (JTL)
Kiosk Nordstern · AF-10180-1-001

Jahresbonus: 250,00 € (Restguthaben, brutto)
• Rechnung erstellen: Kunden › 10132 › Auftrag

Geliefert am 03.02.2027
```

### 👉 `task.terms_missing` · `offen`
```
👉 Konditionen prüfen
Kiosk Nordstern · RG-10128-1

• Rechnung prüfen: in Lexware; Belege › RG-10128-1 › Leistungsdatum

Rechnung vom 12.08.2026
```
*Live (15.12.2026) schickt `[Process] Lexware Voucher (Invoice · Store)` kein `Gültig für`; die Zeile „• Kondition anlegen: in Airtable; Konditionen › {Gültig für} › Gültig ab“ fällt deshalb weg.*

### 👉 `task.doctype_unclear` · `live`
```
👉 Belegtyp korrigieren
RG-10128-1 · Unbekannt

• Grund prüfen: Belegtyp nicht eindeutig erkannt
• Belegtyp in Airtable setzen — danach läuft der Prozess weiter

Beleg vom 12.08.2026
```

### 👉 `task.voucher_unclear` · `live` (seit 06.12.2026)
```
👉 Beleg prüfen
BLG-00241 · Bestandsprotokoll

• Grund: Kein normalisiertes Belegdatum gelesen. Datum im Kopf nicht sicher lesbar: "4.12.26 1500".
• In der Verwaltung prüfen; »Neu zuordnen« liest den Beleg neu
```
*Beleg aus JTL (ohne Upload zu): statt der Verwaltung „• Hinweis in Airtable leeren, dann wird der Beleg neu gelesen“. Ohne gelesenes Datum fällt die Zeile „Beleg vom …“ weg. Seitenlage nicht sicher erkannt (seit 06.12.2026, „Page issue task“): Grund „Seitenlage nicht geprüft: Seite 1 unsicher · Neu anstoßen: Hinweis leeren.“, ohne Belegart und Datum.*

### 👉 `task.jtl_refund_fix` · `live 15.12.2026` · NEU
*`[Process] Lexware Voucher (Refund · Store)`: die JTL-Gutschrift ist falsch (Menge über dem Offenen der letzten Prüfung, sonst `Grund`, z. B. Kundennummer ist kein Store oder Vertriebler fehlt). Hängt am Store, mit Verlauf `gutschrift_fix`; Erledigt startet den Lauf neu.*
```
👉 Gutschrift korrigieren (JTL)
Kiosk Nordstern

Gutschrift: RK-10003-1 (vom 20.08.2026)
Betrag: −14,76 € (inkl. −2,36 € MwSt.)
• Gutschrift stornieren: Verkauf › RK-10003-1
• Gutschrift erstellen: Kunden › 10132 › Gutschrift

Abschnitt · Zu viel gutgeschrieben
Indo Fusion 25g: 10001-002 (3 Stück gutgeschrieben · 1 offen)

✓ Bestandsprüfung angelegt: in Airtable; Bestandsprüfungen › BSP-10132-2026-08-12 (12.08.2026)
✓ Gutschrift erstellt: in JTL; Verkauf › RK-10003-1 (20.08.2026)
✓ Gutschrift gebucht: in Lexware; Belege › RK-10003-1 (20.08.2026)
✗ Gutschrift angelegt: in Airtable; Gutschriften › RK-10003-1
```
Mit `Grund` statt Positionen:
```
👉 Gutschrift korrigieren (JTL)
Kiosk Nordstern

Gutschrift: RK-10003-1 (vom 20.08.2026)
Betrag: −14,76 € (inkl. −2,36 € MwSt.)
Grund: Vertriebler fehlt
• Gutschrift stornieren: Verkauf › RK-10003-1
• Gutschrift erstellen: Kunden › 10132 › Gutschrift

✓ Gutschrift erstellt: in JTL; Verkauf › RK-10003-1 (20.08.2026)
✓ Gutschrift gebucht: in Lexware; Belege › RK-10003-1 (20.08.2026)
✗ Gutschrift angelegt: in Airtable; Gutschriften › RK-10003-1
```

*Runde 26 / Stand 2026-08-22: **es gibt keinen Digest und es wird keinen geben.** `task.digest` ist aus dem Hub entfernt, der 07:00-Lauf ist gestrichen (→ [[scenarios]], am Live-Hub gemessen). `task.invoice_unlinked` und `task.beleg_no_pdf` waren reine Digest-Zeilen und sind damit **tot** — kein Sender, kein Text, keine Zeile in der Landkarte, und das bleibt so (Entscheidung Joscha). Kommentare, die sie „bis der Digest steht" reservieren, sind Reste eines verworfenen Plans.*

---

## ⚙️ System · 583
*Seit 15.12.2026: Titel „X aktualisiert“, Kachelpaar und Schritte, keine Infozeile, kein Datum.*

### ⚙️ `sync.products` — Produkt-Sync · `live` (R26-Layout mit Hub-Reimport)
*Postet nur bei materieller Änderung; No-Op-Lauf bleibt still. 15.11.2026: an die Vorlage im Hub angeglichen, Anlegen und Ändern getrennt.*
```
⚙️ Produkte aktualisiert

Neu: 2 Produkte (5 Varianten · 5 Preise)
Geändert: 1 Produkte (0 Varianten · 3 Preise)

• Produkte gelesen: in Shopify; Produkte
• Produkte aktualisiert: in Airtable; Produkte, Varianten, Preise
```
**Begleitend** → 🛑 `error.sync_aborted`

### ⚙️ `sync.stores` — Store-Sync · `gebaut · Hub-Reimport ausstehend`
*Runde 26: R24-Streichung zurückgenommen. Erfolgs-Klingel an 6655783 bleibt; ctx `{Stores}` / `{Öffnungszeiten}`.*
```
⚙️ Stores aktualisiert

Geprüft: 12 Stores (im Store-Finder)
Geändert: 1 Stores (Öffnungszeiten)

• Place Details gelesen: in Google; Places API › 12 Stores
• Inhalt aktualisiert: in Shopify; Metaobjekte › Store
```

### ⚙️ `sync.inventory` — Bestand-Sync · `gebaut · Hub-Reimport ausstehend`
*Runde 26: 10.08.-Streichung zurückgenommen. Je Store ein Aufruf mit `{Store}` (Landkarte live, 30.11.2026).*
```
⚙️ Bestand aktualisiert

Sortiment: 18 Sorten (im Store verfügbar)
Geändert: 4 Sorten (1 neu · 0 entfernt)

• Bestand gelesen: in Airtable; Bestände › Kiosk Nordstern
• Inhalt aktualisiert: in Shopify; Metaobjekte › Kiosk Nordstern
```

### ⚙️ `sync.webhooks` — Webhook-Wartung · ohne Text seit 15.12.2026
*`[Maintain] Airtable Webhooks` (tägl. 04:30) sendet weiter, die Zeile der Landkarte hat keinen Text mehr: keine Meldung an die App (Webhooks sind Wartung, kein Abgleich).*

*`system.heartbeat` bleibt gestrichen. Abbrüche → `error.sync_aborted`.*

---

## 🛑 Störungen · 584
*Seit 15.12.2026 (Mitteilungs-Blätter): Kopf, Kacheln, Verlauf; kein `Grund:`/`Folge:`/👉 mehr, die Knöpfe baut die App aus `szenario` und `daten` im Body. Werte über `tokens` aus dem abbrechenden Lauf. **5 Keys mit Sender** (`error.sync_aborted`, `error.store_failed`, `error.return_failed`, dazu die alten `error.payment_unmatched` und `error.refund_blocked` mit je einem Sender). Entfallen: `error.reminder_unmatched`, `error.lexware_orphan`, `error.store_partial`, `error.salesperson_failed`. Mechanik des Verlaufs: [[notify]].*

### 🛑 `error.sync_aborted` · `live 15.12.2026`
*Auffangmeldung jedes Senders (`Szenario`, `Szenario-ID`, `Stufe`, `Verlauf`, `Fehlerschritt`, `Daten`). Der Verlauf hängt an der Variante, die der Sender nennt; die Variante bestimmt auch Datensatz und Kacheln. Beleg-Lauf (Verlauf `lieferung`, Body mit `"daten":{"wiederholung":60}`):*
```
🛑 Lauf abgebrochen
[Dispatch] Upload Voucher · Buchung

✓ Beleg hochgeladen: in Sales App; Vorgänge › Kiosk Nordstern 📄
✗ Lieferung angelegt: in Airtable; Lieferungen › Kiosk Nordstern
○ Inhalt aktualisiert: in Shopify; Metaobjekte › Kiosk Nordstern
○ Post gesendet: in Telegram; Kanäle › Hannover
```
*Mit Kacheln (Verlauf `gutschrift`):*
```
🛑 Lauf abgebrochen
[Process] Lexware Voucher (Refund · Store) · Buchung

Gutschrift: RK-10003-1 (vom 20.08.2026)
Betrag: −14,76 € (inkl. −2,36 € MwSt.)

✓ Gutschrift erstellt: in JTL; Verkauf › RK-10003-1 (20.08.2026)
✓ Gutschrift gebucht: in Lexware; Belege › RK-10003-1 (20.08.2026)
✗ Gutschrift angelegt: in Airtable; Gutschriften › RK-10003-1
```
*Rechnung (Verlauf `rechnung`, mit Zahlungserinnerung):*
```
🛑 Lauf abgebrochen
[Process] JTL Voucher (Reminder) · Umsatz

Rechnung: RG-10128-1 (vom 12.08.2026)
Betrag: 371,76 € (inkl. 59,36 € MwSt.)

✓ Rechnung erstellt: in JTL; Verkauf › RG-10128-1 (12.08.2026)
✓ Rechnung gebucht: in Lexware; Belege › RG-10128-1 (12.08.2026)
✗ Umsatz angelegt: in Airtable; Umsätze › RG-10128-1
✓ Zahlungserinnerung erstellt: in JTL; Verkauf › RG-10128-1 (02.09.2026) 📄
○ Status gesetzt: in Airtable; Umsätze › RG-10128-1 › Überfällig
```
*Zahlungs-Verteiler (Verlauf `zahlung`, `[Dispatch] Lexware Payment`):*
```
🛑 Lauf abgebrochen
[Dispatch] Lexware Payment · Umsatz

Rechnung: RG-10128-1 (vom 12.08.2026)

✓ Rechnung erstellt: in JTL; Verkauf › RG-10128-1
✓ Rechnung gebucht: in Lexware; Belege › RG-10128-1
✗ Umsatz angelegt: in Airtable; Umsätze › RG-10128-1
✓ Zahlung erfasst: in Lexware; Belege › RG-10128-1
○ Status gesetzt: in Airtable; Umsätze › RG-10128-1
```
*Sync (Verlauf `sync_stores`, ohne Datensatz):*
```
🛑 Lauf abgebrochen
[Sync] Google Places to Shopify · Shopify

Geprüft: 7 Stores (von 12 im Store-Finder)
Geändert: 1 Stores (Öffnungszeiten)

✓ Place Details gelesen: in Google; Places API › Kiosk Nordstern (15.12.2026)
✗ Inhalt aktualisiert: in Shopify; Metaobjekte › Kiosk Nordstern
```
*Ohne Verlauf (Weg „No match“ in `[Process] Lexware Payment (Invoice · Store)`, Daten = die drei Eingänge des Workers): nur Kopf und `Fehler`.*
```
🛑 Lauf abgebrochen
[Process] Lexware Payment (Invoice · Store) · Zahlung

Fehler: Umsatz RG-10128-1 nicht gefunden
```

### 🛑 `error.store_failed` · `live 15.12.2026`
*Nur noch „kein Stadtteil“ (`[Create] Store`, Weg „No district“), Verlauf `store`, Fehlerschritt standardmäßig „Adresse gelesen“. Die App bietet dazu das Stadtteil-Blatt.*
```
🛑 Store unvollständig
Kiosk Nordstern · Auflösung

✓ Store angelegt: in Sales App; Stores › Kiosk Nordstern
✓ Place Details gelesen: in Google; Places API › Kiosk Nordstern (15.12.2026)
✗ Adresse gelesen: in LocationIQ; Reverse Geocoding › Kiosk Nordstern
○ Inhalt aktualisiert: in Shopify; Metaobjekte › Kiosk Nordstern
○ Stadtteil zugeordnet: in Airtable; Stores › Kiosk Nordstern › Stadtteil
○ Kontakt angelegt: in Lexware; Kontakte › Kiosk Nordstern
○ Store aktualisiert: in Airtable; Stores › Kiosk Nordstern › Lexware ID
○ Post gesendet: in Telegram; Kanäle › Hannover
```

### 🛑 `error.return_failed` · `live 15.12.2026`
*Gate-Blockade in `[Process] Upload Voucher (Return)`: unklare Positionen, nichts gebucht. Verlauf `rueckholung_gate`.*
```
🛑 Rückholung nicht angelegt
BLG-00077 · Buchungsprüfung

Rückholung: 12.08.2026 (RETURN-10132-2026-08-12)
Volumen: 186 Stück (9 Positionen)

Abschnitt · Unklare Positionen
Pos. 3: 10070-003 (12 Stück · Art.-Nr. unbekannt · Vorschlag 10007-003)
Pos. 5: Borneo (8 Stück · nie an den Store geliefert)

✓ Beleg hochgeladen: in Sales App; Vorgänge › Kiosk Nordstern 📄
✗ Bestandsprüfung angelegt: in Airtable; Bestandsprüfungen › BSP-10132-2026-08-12
○ Rückholung angelegt: in Airtable; Lieferungen › RETURN-10132-2026-08-12
```

### 🛑 `error.payment_unmatched` · `live` (alter Wortlaut)
*Laut Spec entfallen, live sendet ihn noch `[Process] Lexware Payment (Invoice · Salesperson)` (Weg „No match“, gelesen 15.12.2026). `(Invoice · Store)` meldet seit 15.12.2026 `error.sync_aborted`.*
```
🛑 Zahlung ohne Treffer
PR-10012-1

Grund: keine Rechnung mit dieser Nummer in Airtable
Folge: Zahlungsstatus nicht gesetzt

👉 Prüfen, ob PR-10012-1 in Airtable existiert
```

### 🛑 `error.refund_blocked` · `live` (alter Wortlaut)
*Laut Spec entfallen, live sendet ihn noch `[Dispatch] Lexware Voucher` (Rechnung mit `RK-`-Nummer, gelesen 15.12.2026). Der Gutschrift-Worker meldet seit 15.12.2026 `error.sync_aborted` oder `task.jtl_refund_fix`.*
```
🛑 Gutschrift nicht gebucht
RK-10003-1 · Buchungsprüfung

Grund: Rechnung mit RK-Nummer

👉 Beleg prüfen
```

---

*City-Channel hängt an genau zwei Anlässen: Lieferung (`delivery.booked` / `delivery.note_booked` → `city.restock` / `city.strain_new`) und `store.created`.*
