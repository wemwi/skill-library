---
name: selectedleafs-figma
description: >-
  Regeln für die selectedleafs-Figma-Dateien (Core, Product, Print, Sales App, Shop):
  Variablen-Architektur Palette → Color Scheme → Kontext, Bindungs- und Modus-Regel,
  Namens-/Seitenschema, Changelog, Audit, Icons. IMMER laden, bevor in einer dieser
  Dateien gebaut, geändert, geprüft oder veröffentlicht wird. Trigger: Tokens, Text
  Styles, Library, Font Awesome. Druckvorlagen: figma-onlineprinters.
metadata:
  version: "1.7.0"
---

# selectedleafs-figma

Die eine Quelle der Figma-Regeln für selectedleafs. Gilt in allen Projekten. Werte (Farben, Größen, Abstände, Radien) stehen in den Variablen und Text Styles der Dateien, nicht hier. Hier stehen die Muster, Regeln und Konventionen, die über alle Chats hinweg gelten.

## Abgrenzung

| Aufgabe | Skill |
|---|---|
| Regeln, Variablen, Struktur, Audit in selectedleafs-Figma-Dateien | dieser |
| Onlineprinters-Druckvorlagen (Dielines, Print-Template-Components) | figma-onlineprinters (Prozess; bei Konflikt gewinnt dieser Skill) |
| React-/HTML-Demos und Artifacts im Markenlook | selectedleafs-brand |
| Plugin-API und `use_figma`-Aufrufe | figma-use (vor jedem `use_figma` laden) |

## Dateien und Hierarchie

| Datei | Schicht | Inhalt | fileKey (nur für Tools) |
|---|---|---|---|
| Core | 1 | Library: Logos, Icons, Typography, File Meta; Variablen und Text Styles nur im Panel | `klq8Vd9FAzzWzKGNri9naw` |
| Product | 2 | Product Labels, Pouch Renderings | `kg9czL1RUVaeIatW5coer2` |
| Print | 3 | Druck: Components und Outputs | `IPEk40v01EMVITXst3UPOT` |
| App (Sales) | 3 | Vertriebler-App (Sales App): Components und Screens | `1o41LEjMxSp0aHNOgVcOQJ` |
| Shop | 3 | geplant, startet auf der aktuellen Core-Version | – |

- Konsum nur abwärts: Core → Product → Print · Shop · Sales App. Gleichrangige Dateien binden sich nie gegenseitig. Was zwei Dateien brauchen, liegt eine Schicht tiefer (Single Source of Truth).
- **Core führt.** Farb-, Größen- und Schrift-Tokens entstehen in Core. Das Shopify-Theme (LIFTR) zieht nach; weichen Theme und Core ab, wird das Theme angepasst. Code-Namen in Core nennen die Theme-Variablen.
- Eine Marke. Die Dateien dienen nur selectedleafs, es gibt keine Marken-Achse.
- Seiten je Datei: `INDEX` · `01 · …` bis `NN · …` · `_SANDBOX`. Print, Shop und Sales App veröffentlichen nur `01 · Components` (Frames Primitives, Composed, Templates).

## Bindungsregel

Drei Ebenen:
- **Palette** — Rohwerte, ein Modus, verborgen, ohne Farb-Scopes. Veröffentlicht sind nur `font-family/*` (für die Text Styles).
- **Rollen** (`Color Scheme`) — Fläche, Inhalt, Akzent, Zustände, `color/global/*`, Overlay, Deckkraft. Werte nur als Alias auf die Palette.
- **Kontext** — `Layout`, `Variety`, `Price Tier`, `Employee`, `Motion` (Dauern `transition/*` in Sekunden, eine Skala für Shop und Apps, Code `var(--transition--*)`).

**Ebenen binden nur Rollen oder Kontext — nie die Palette, nie feste Werte.** Typografie nur über Text Styles. Bewegung über die Animationsstile aus Core (Dauer an `transition/*` gebunden); was ein Stil nicht kann, bleibt Keyframe mit Zeiten aus `transition/*`. Festgelegte Ausnahmen stehen in `references/audit.md`.

- Neue Rolle nur, wenn das Theme sie hat oder als geplante Theme-Rolle aufnimmt **und** mindestens eine Datei sie braucht. Keine Tokens je Baustein. Ein neuer Rohwert kommt in die Palette, gebunden wird die Rolle.
- Pflichtangaben je Variable: Scopes (nie `ALL_SCOPES`, außer boolesche Variablen), Beschreibung, Code-Name, wo das Theme eine CSS-Variable hat.

## Modi

- **Layout** (7 Modi): Desktop, Mobile, DIN A2, DIN A3, DIN A4, DIN A5, `DIN A6 · DIN Lang`. Print skaliert von A4 aus mit √2 je A-Stufe (Regeln in `references/standards.md` §2).
- **Color Scheme** nach der Fläche: `White` (Standard, hell), `Forest` (dunkel; ein „Dark Mode“ ist ein Frame auf Forest), `Cream` (Creme-Flächen in Print).
- Jeder oberste Rahmen setzt seine Modi explizit, auch der Rahmen einer Components-Seite (`White`).
- **Modus-Regel:** Eine farbige Rolle bleibt in allen Modi in ihrer Farbfamilie der Palette; je Modus wechselt nur die Stufe. Ausgenommen sind `background`, `card`, `card-subtle`, `card-sunken`, `grey`, `text`, `icon`, `border`, `disabled`, `disabled-text`.
- Status und Highlights (`color/global/*`) sind modusfrei. Farbige Flächen binden Fläche und `-text` und setzen keinen eigenen Modus.
- Keine Varianten für die Fläche; die Fläche kommt über den Modus. Bausteine mit fester Fläche setzen ihren Modus selbst. Modi an Exemplaren gezielt setzen, nie pauschal löschen.

## Namen

- Tokens: Slash-Hierarchie, lowercase-kebab, Singular. Rollen und Kontext mit Wortnamen nach dem Theme (`color/scheme/link` ↔ `--color-scheme--link`).
- Palette nach Helligkeit: `color/<farbton>/<stufe>`, Stufe = L* (CIELAB) auf 5 gerundet; Alpha-Stufen als Suffix (`color/neutral/5-a10`).
- Text Styles ohne `font/`-Prefix (`heading/h1`, `body/regular`).
- Seiten: Meta-Slots in CAPS (`INDEX`, `_SANDBOX`), Content-Pages `01 · Title Case`.
- Inhalte in Figma auf Englisch, Prozess-Dokumente auf Deutsch.
- Zwischen Zahl und Einheitenzeichen (€, %, g, kg, m, km, MB) steht das schmale geschützte Leerzeichen U+202F, im Code `\u202f`, nie das normale und nie U+2009 (in DM Sans so breit wie das normale). Gilt für alle Texte in Screens und Vorgaben der Bausteine. Vor Wörtern („3 Stores“, „5 Min.“) bleibt das normale. Vor der Meldung nach verbliebenen normalen Leerzeichen suchen.

## Changelog

- SemVer je Datei: **MAJOR** = Umbenennen, Entfernen, Struktur (Konsumenten ziehen nach) · **MINOR** = additiv · **PATCH** = Korrektur.
- **Eine Version pro Datei und Tag**, auch bei mehreren Arbeitsschritten. Summary höchstens drei Zeilen der Changelog-Tabelle, das sind rund 55 Zeichen; nur was sich für Nutzer der Datei ändert; neueste Version oben.
- Nach jedem Eintrag messen: kein `Changelog Entry` höher als 176 px (drei Zeilen). Ist er höher, den Text kürzen.
- Veröffentlichen und Update annehmen macht Joscha von Hand. Als Aufgabe nur nennen, wenn eine andere Datei die geänderten Bausteine bindet (Core, Product). Änderungen in Print, Shop und Sales App wirken in der eigenen Datei sofort; dort nie zum Veröffentlichen auffordern.

## Checkliste vor dem Bauen

1. figma-use laden; `create_session` mit dem fileKey der Datei.
2. Ist das letzte Core-Update in der Datei angenommen? Sonst zuerst annehmen lassen (alte Kopien, Audit R4/R5).
3. Je Seite ein eigener Aufruf mit `setCurrentPageAsync`. Variablen frisch aus einer bestehenden Bindung holen oder per `importVariableByKeyAsync` im selben Aufruf binden (`references/mcp.md`).
4. Nur Rollen und Kontext binden, Schrift über Text Styles, Größen aus `Layout`. Die Marke gewinnt: keine neuen Tokens, nur um Wireframe-Werte zu treffen.
5. Oberste Rahmen: Layout- und Color-Scheme-Modus explizit setzen.
6. Vor einem Umbau die Ausgangswerte sichern; danach Wertabgleich je Ebene, auch auf der Components-Seite und an Exemplaren in anderer Umgebung (`references/audit.md`).
7. Entwürfe mit echten Namen aus Airtable (Stores, Vertriebler), ohne nachzufragen.
8. Zum Schluss Audit R1–R5 (Core zusätzlich R6), die Abnahme (nächster Abschnitt) und ein Changelog-Eintrag.
9. Rückmeldung an Joscha mit Namen (Datei, Seite, Rahmen, Baustein, Variable), nie mit Node-, Variablen- oder Datei-IDs als Referenz.

## Abnahme vor jeder Meldung

Pflicht vor jeder Meldung an Joscha, unabhängig vom Werkzeug (Figma-Agent oder `use_figma`), für Entwürfe in `_SANDBOX` genauso wie für finale Screens und Bausteine. Sie stellt die Prüfung je Karte wieder her, mit der bis 14.12. per `use_figma` gute Ergebnisse entstanden. Sie ersetzt die Sparregel „`use_figma` bündeln, Screenshots nur zur Endprüfung“ vom 15.12.: Durch sie fiel die Prüfung je Karte weg (16.12. abgeschnittene Schatten, gepfuschte Abstände). Bündeln ist erlaubt, ersetzt aber nie die Prüfung; nie überspringen, um Tokens oder Credits zu sparen.

1. **Auto-Layout statt fester Koordinaten.** Rahmen, Zeilen und Abstände über Auto-Layout und `Layout`-Variablen; absolute Lage nur, wo der echte Baustein sie selbst hat (z. B. Divider unten). Neue Auto-Layout-Rahmen auf `AUTO` setzen, sie starten 100 × 100 fest.
2. **Keine Schatten oder Effekte in Clip-Rahmen.** Ein Rahmen mit `clipsContent` schneidet Schatten, Unschärfe und Glas ab. Karten mit Effekt liegen in Rahmen ohne Clip mit genug Innenabstand für den Schatten; muss geclippt werden (Scroll-Ausschnitt), liegt der Effekt außerhalb des Clips.
3. **Abstände gegen das Raster gemessen**, nicht nach Augenmaß: Lage und Abstände per `absoluteBoundingBox` lesen und mit den `Layout`-Variablen bzw. dem Raster des echten Screens vergleichen (Statusleiste, Kopf, Zeilenhöhen, Innenabstände). Nach `clone()` und `appendChild` gespeicherte Rahmenbreite prüfen.
4. **Finale Screens aus Exemplaren der Bausteine**, keine Nachbauten, gelösten Kopien oder Overlay-Texte. Fehlt eine Eigenschaft, den Baustein erweitern. Oberster Rahmen mit explizitem `Layout`- und `Color Scheme`-Modus (Sales App: `Layout` = Mobile).
5. **Ebenen-Abgleich gegen den echten Screen:** Namen, Sichtbarkeit, Texte, Eigenschaften und Modi der Exemplare wie im echten Screen bzw. Baustein.
6. **Prüfung je Karte ist Pflicht:** von jeder Karte ein Screenshot (`get_screenshot` bzw. `node.screenshot()`), hell und dunkel, und mit der laufenden App bzw. dem Baustein abgeglichen: abgeschnittene Kanten und Schatten, Abstände, Texte, Icons. Danach alle Karten eines Vorschlags nebeneinander vergleichen. Das erste Bild, das Joscha sieht, ist geprüft.
7. **In der Meldung** in einem Satz nennen, was geprüft ist, und jede bewusste Abweichung von App oder Baustein.

Was beim Bauen per `use_figma` stolpert, steht in `references/mcp.md` Abschnitt 6.

## Entwürfe in `_SANDBOX`

Ablauf: Entwurf in `_SANDBOX` → Freigabe durch Joscha → Bau → Rahmen löschen. Nichts räumt von selbst auf: Der Bau-Thread übernimmt den freigegebenen Stand in die echten Screens und Bausteine und löscht im selben Zug seinen Rahmen, ohne nachzufragen. Ein Bild in `_SANDBOX` zählt nicht als Figma-Nachzug. Jeder Bau-Auftrag mit Figma nennt das in der Definition of Done.

- **Ordnung:** je Thema ein Rahmen `Vorschlag · <Thema>`. Alle obersten Rahmen stehen in einer Reihe bei y 0, mit 200 px Abstand, lose Einzel-Screens mit 80 px. Rahmen mit Auto-Layout wachsen nach rechts, ohne dass die Nachbarn nachrücken. Nach jedem Bau, der einen Rahmen breiter macht oder neu anlegt, deshalb alle obersten Rahmen auf Überlappung prüfen und die rechten Nachbarn nachrücken. Neue Rahmen 200 px rechts vom äußersten.
- **Aufräumen** von Rahmen, die kein Bau-Thread gelöscht hat, in dieser Reihenfolge:
  1. Je Rahmen Thema und Stand prüfen (echte Screens, Bausteine, laufende App). Freigegeben und gebaut: übernehmen und löschen, ohne nachzufragen. Nur Umbenennungen und Rahmen ohne Freigabe als Liste an Joscha.
  2. Freigegebene Vorschläge in die echten Screens und Bausteine übernehmen; neue Bausteine nach dem Promotion-Pfad (`references/standards.md` §5.3).
  3. Seitennamen gegen das Schema unter „Namen“ prüfen, die ToC im `INDEX` mitpflegen.
  4. Übernommenes und Abgelehntes aus `_SANDBOX` löschen. Was noch nicht freigegeben oder gebaut ist, bleibt stehen.

  Schritte 2–4 sind Bauen: Es gilt die Checkliste oben, mit Audit und Changelog.

## Figma-Agent

Große, generative Entwürfe (ganzer Screen, mehrere Varianten) baut der Agent in Figma; kleine, präzise Änderungen (eine Bindung, ein Stil, ein Name) macht Claude direkt per `use_figma`. Der Agent rechnet über Figma-AI-Credits ab, nicht über das Claude-Limit. Sind die Credits leer, baut Claude per `use_figma`. Die Wahl des Werkzeugs ändert nie den Maßstab, die Abnahme gilt für beide.

- **Regeln:** Custom Skill `selectedleafs-figma-rules` im Team WEMWI, Kurzfassung dieses Skills; der Agent liest ihn selbst. Ändern sich Bindungsregel, Modi, Namen oder Sandbox-Ordnung, den Custom Skill im selben Zug nachziehen (`edit_custom_skill`).
- **Ablauf über Claude in Chrome:** Datei mit `node-id` der Zielseite öffnen, im Agenten-Panel neuen Chat (+), Prompt mit Ziel und Rahmenname `Vorschlag · <Thema>` senden. Fertig ist der Lauf, wenn `find` „Worked for …“ statt „Stop“ zeigt; die Antwort per `read_page` auf die Nachricht lesen. Warten ohne Screenshots; die Prüfung je Karte (Abnahme, Punkt 6) bleibt Pflicht.
- **Danach immer Audit per `use_figma`, nur lesend:** Position, explizite Modi (auch verschachtelte; nur `Color Scheme` und `Layout`, der Agent greift sonst zu den alten Sammlungen „Color Mode“ oder altem „Layout“), Farben je Sammlung, rohe Werte, Text Styles, Herkunft der Bausteine, Icon-Größen nach einem Tausch, Kopf wie bei den Geschwister-Screens, Hilfskonstrukte (Overlay-Text, gelöste Kopien statt Baustein-Eigenschaft). Größere Abweichungen als Korrektur in einen neuen Chat geben, kleine per `use_figma` selbst beheben; fehlt einem Baustein eine Eigenschaft, den Baustein erweitern.
- **Chats** benennt Figma selbst aus dem ersten Prompt; umbenennen geht nicht (geprüft 12.12.2026). Zuordnung über den Rahmennamen.
- **Credits** nach dem Lauf an Joscha melden („View AI credit usage“ unter der Antwort).

## Referenzen

- `references/standards.md` — Volltext der Regeln: Token-Disziplin, Modes und Skalierung, Naming, File-Struktur, Governance, Entscheidungsbaum, Druck. Bei Zweifel gilt der Volltext.
- `references/rollen-und-palette.md` — Ebenen-Regeln, Palette, alle Rollen mit Alias je Modus, Kontext-Sammlungen, alte Namen.
- `references/audit.md` — Audit R1–R6 und W1: Ablauf, festgelegte Ausnahmen, Wertabgleich, Ausgabe.
- `references/mcp.md` — was das Figma-MCP kann und nicht kann, Lehren aus den Umbauten.
- `references/icons.md` — Font-Awesome-Pipeline für Core › Icons.
- Herleitung und Entscheidungsprotokoll (Archiv, keine Regelquelle): Projekt „selectedleafs.com“, `claude/figma-variablen-architektur.md`.

## Pflege

Änderungen an diesem Skill nur, wenn die Library tatsächlich anders gepflegt wird als beschrieben, nicht für temporäre Zustände. Punktuelle Stände („Page X hat noch manuelle Text-Styles“) gehören in `todos.md` oder den Chat. Neue MCP-Lehren kommen in `references/mcp.md`.
