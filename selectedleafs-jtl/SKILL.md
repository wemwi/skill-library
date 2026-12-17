---
name: selectedleafs-jtl
description: >-
  JTL-Wawi bei selectedleafs: Benennung der Kommissionslager, Benutzervariablen und
  Formeln für Druckvorlagen (List & Label), QR-Belegcode, Lehren. Laden bei
  JTL-Vorlagen, JTL_DirectQuery, Lager, Druck.
metadata:
  version: "1.0.0"
---

# selectedleafs · JTL-Wawi

Universelle Abfragen, Formeln und Regeln für JTL-Wawi (Druckvorlagen im List-&-Label-Designer, Lager, Kundenstamm). Make und Airtable stehen in `selectedleafs-pos-operations`, hier nur JTL.

## Ausgabe an Joscha

- Jede Formel, Abfrage oder Benennung, die Joscha in JTL einfügt, **vollständig in einem eigenen Codeblock** liefern (Kopier-Knopf), nichts anderes im Block.
- Platzhalter nie im Codeblock raten: echte Feld- oder Variablennamen aus diesem Skill oder aus der Vorlage (Joscha kopiert sie aus dem Designer).
- Nach jeder Vorlagen-Änderung an Codes: Probedruck als PDF anfordern und prüfen (Inhalt auslesen, Größe messen), bevor etwas darauf baut.

## Kommissionslager

| Feld | Schema |
|---|---|
| Name | `<PLZ> · <Name>` |
| Kürzel | `KOM-<Kundennummer>` |

Das Kürzel ist der Schlüssel: `@CustomerID` leitet die Kundennummer daraus ab (`REPLACE(w.cKuerzel,'KOM-','')`).

## Universelle Benutzervariablen in Druckvorgängen

**@CustomerID** · Kundennummer des Kommissionsstores, über die Umlagerung des Auftrags ins Zielllager `KOM-…`. Liefert **Text**, kein `Str$` drumherum. Ohne Umlagerung in ein KOM-Lager: `### KEIN MAPPING ###`.
```
JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 k.cKundenNr FROM dbo.tBestellung b JOIN dbo.tUmlagerung u ON u.kBestellung = b.kBestellung JOIN dbo.tWarenLager w ON w.kWarenLager = u.kZielLager JOIN dbo.tkunde k ON k.cKundenNr = REPLACE(w.cKuerzel,'KOM-','') WHERE b.cBestellNr = '" + Report.SalesOrderNumber + "'), '### KEIN MAPPING ###')")
```

**@CustomerSource** · Herkunft (`tkunde.cHerkunft`) desselben Stores, sonst leer.
```
JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 NULLIF(LTRIM(RTRIM(k.cHerkunft)),'') FROM dbo.tBestellung b JOIN dbo.tUmlagerung u ON u.kBestellung = b.kBestellung JOIN dbo.tWarenLager w ON w.kWarenLager = u.kZielLager JOIN dbo.tkunde k ON k.cKundenNr = REPLACE(w.cKuerzel,'KOM-','') WHERE b.cBestellNr = '" + Report.SalesOrderNumber + "'), '')")
```

**@Salesperson** · Name des Vertrieblers: Teil vor `_` im eigenen Kundenfeld „Vertriebler“ (Wert `<Name>_<Kontakt>`).
```
Left$(JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 ef.cWertVarchar FROM dbo.tkunde k JOIN Kunde.tKundeEigenesFeld ef ON ef.kKunde = k.kKunde JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Vertriebler' AND k.cKundenNr = '" + ToString$(@CustomerID) + "'), '')"), StrPos(JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 ef.cWertVarchar FROM dbo.tkunde k JOIN Kunde.tKundeEigenesFeld ef ON ef.kKunde = k.kKunde JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Vertriebler' AND k.cKundenNr = '" + ToString$(@CustomerID) + "'), '')"), "_"))
```

**@SalespersonContact** · Kontakt des Vertrieblers: Teil nach `_` im Feld „Vertriebler“ des Rechnungskunden (`Report.Customer`).
```
Mid$(JTL_DirectQuery("SELECT ISNULL(MAX(ef.cWertVarchar),'') FROM Kunde.tKundeEigenesFeld ef JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Vertriebler' AND ef.kKunde = " + Str$(Report.Customer.InternalId,0,0)), StrPos(JTL_DirectQuery("SELECT ISNULL(MAX(ef.cWertVarchar),'') FROM Kunde.tKundeEigenesFeld ef JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Vertriebler' AND ef.kKunde = " + Str$(Report.Customer.InternalId,0,0)), "_") + 1)
```

**@WarehouseCustomerID** · Kundennummer des Kommissionsstores direkt aus dem Lager (`@WarehouseID`), für Vorlagen ohne Auftrag (z. B. Rückholung: kennt nur das Lager). Nur Kürzel `KOM-…`, sonst leer.
```
JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 k.cKundenNr FROM dbo.tWarenLager w JOIN dbo.tkunde k ON k.cKundenNr = REPLACE(w.cKuerzel,'KOM-','') WHERE w.kWarenLager = " + ToString$(@WarehouseID) + " AND w.cKuerzel LIKE 'KOM-%'), '')")
```

**@WarehouseSalesperson** · wie @Salesperson, Kunde über `@WarehouseCustomerID`.
```
Left$(JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 ef.cWertVarchar FROM dbo.tkunde k JOIN Kunde.tKundeEigenesFeld ef ON ef.kKunde = k.kKunde JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Vertriebler' AND k.cKundenNr = '" + ToString$(@WarehouseCustomerID) + "'), '')"), StrPos(JTL_DirectQuery("SELECT ISNULL((SELECT TOP 1 ef.cWertVarchar FROM dbo.tkunde k JOIN Kunde.tKundeEigenesFeld ef ON ef.kKunde = k.kKunde JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Vertriebler' AND k.cKundenNr = '" + ToString$(@WarehouseCustomerID) + "'), '')"), "_"))
```

Welche Variante: Vorlage mit Auftrag (Übergabeprotokoll, Lieferschein) → @CustomerID/@Salesperson; Vorlage mit Lager (Rückholung) → @WarehouseCustomerID/@WarehouseSalesperson. Variablennamen englisch (Lager = Warehouse). `StrPos`/`Mid$` zählen ab 0, das Splitten am `_` stimmt (combit-Doku).

**@CatalogVersion** · Version der Preisliste (eigenes Firmenfeld „Version Preisliste“), z. B. für „Partnerkatalog 2026 / 2027“.
```
JTL_DirectQuery("SELECT ISNULL(MAX(ef.cWertVarchar),'') FROM Firma.tFirmaEigenesFeld ef JOIN tAttributSprache a ON a.kAttribut = ef.kAttribut WHERE a.cName = 'Version Preisliste' AND ef.kFirma = 1")
```

## QR-Belegcode auf Protokollen (SLP1)

Format `SLP1:<UP|RP>:<Nummer>:<Seite>/<+|n>:<JJJJMMTT>:<Kundennr>`; letzte Seite trägt `n/n`, alle anderen `n/+`. Die Sales App sperrt damit „Senden“, bis alle Seiten da sind; Make überspringt die KI für den Kopf. Konzept: Projektdatei `knowledge/claude/konzept-qr-belege.md` (Projekt „selectedleafs.com · Technik“).

Übergabeprotokoll (abgenommen 17.12.2026):
```
Barcode("SLP1:UP:" + Report.SalesOrderNumber + ":" + Page$() + "/" + Cond(LastPage(), Page$(), "+") + ":" + Date$(Report.CreationDate,"%04y%02m%02d") + ":" + @CustomerID, "QRCode")
```
Rückholprotokoll (abgenommen 17.12.2026): Die Vorlage kennt nur das Lager und hat keine Belegnummer, deshalb steht im Nummernfeld das Lager-Kürzel (der Scanner verlangt dort einen Wert).
```
Barcode("SLP1:RP:KOM-" + @WarehouseCustomerID + ":" + Page$() + "/" + Cond(LastPage(), Page$(), "+") + ":" + Date$(Report.CreationDate,"%04y%02m%02d") + ":" + @WarehouseCustomerID, "QRCode")
```

Platzierung: freies Barcode-Objekt unten rechts, **22 × 22 mm**, links daneben `"Seite " + Page$() + " von " + TotalPages$()`. In der Objektliste den **Barcode mit dem Berichtscontainer verknüpfen** (Barcode unter dem Container, nicht umgekehrt).

## List & Label: Lehren (belegt an Probedrucken 17.12.2026)

- **`TotalPages$()` geht nur in Textobjekten.** Es liefert einen Platzhalter, den List & Label erst nach der letzten Seite im Text ersetzt; in einem Barcode bleibt er stehen („H0H“). Ende einer Vorlage stattdessen mit `LastPage()` erkennen.
- **`LastPage()` ist in freien Objekten immer falsch.** Richtig nur in Tabellen, Layoutbereichen und Objekten, die mit der Tabelle bzw. dem Berichtscontainer verknüpft sind (Objektliste › „Verketten mit …“). Layoutbereiche (Projekt › Seiteneinrichtung) steuern nur Papier und Schacht, Objekte lassen sich ihnen nicht zuordnen.
- **Barcode-Objekte** brauchen als Formel `Barcode(<Text>, "<Typ>")`, reiner Text ergibt „Fehler im Typ des Rückgabewerts“. Typname für QR: `"QRCode"` (ohne Leerzeichen).
- **QR-Größe:** List & Label kodiert QR im Byte-Modus, 37 Zeichen ergeben Version 3 (29 Module). Für Handyscans (2400 px lange Kante) ≥ 6 px je Modul ansetzen: 22 mm bei 29 Modulen.
- **`Str$`** nimmt nur Zahl oder Datum; Text-Variablen (z. B. `@CustomerID`) direkt verketten.
- `Page$()` ist beim Druck der Seite bekannt und geht überall, auch im Barcode.

## Grenzen und Eigenheiten

- **Make hat keinen Zugriff auf JTL.** Daten aus JTL kommen nur als Mail-PDF (Lieferschein, Mahnung) oder über Lexware an; ein Wert, den Make braucht, muss deshalb auf den Beleg gedruckt werden (z. B. SLP1-Code).
- **Rechnungen verschickt JTL erst 10 Minuten nach dem Ausstellen.**
- **Übergabeprotokoll = Druckvorlage vom Typ Lieferschein**, obwohl es aus einer Umlagerung zwischen Lagern entsteht: Lagervariablen gibt es dort nicht, das Ziellager nur per `JTL_DirectQuery` (siehe @CustomerID).
- **Rückhol-Vorlagen kennen keinen Kunden, nur das Lager.** Eine offizielle Verknüpfung Lager ↔ Kunde gibt es in JTL nicht; der Kunde kommt über das Kürzel `KOM-<Kundennummer>`.

## Datenbank

Tabellen, Views und Prozeduren: öffentliche Doku `https://wawi-db.jtl-software.de/tables/<Version>` (Spalten erscheinen erst per Klick; Lesen braucht den Browser).