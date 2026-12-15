# B8 — Fehlerbehandlung & Sichtbarkeit

## Kein stilles Schlucken

Ein grüner Szenario-Lauf muss bedeuten, dass die beabsichtigte Arbeit
tatsächlich passiert ist. Ein globaler Ignore- oder Resume-Handler ohne
Logging verletzt genau das: der Lauf zeigt Erfolg, während die eigentliche
Wirkung ausgeblieben ist.

**Dokumentierter Fall:** ein Modul mit `handleErrors: true` verlor
produktiv PDF-Anhänge still, weil die Ziel-Feld-ID zwischenzeitlich ungültig
geworden war — der Fehler wurde geschluckt, der Lauf lief grün durch, der
Datenverlust blieb tagelang unbemerkt.

## Die richtige Direktive pro Modul

Make bietet fünf Direktiven — Break, Commit, Ignore, Resume, Rollback — mit
unterschiedlicher Semantik:

| Direktive | Wirkung |
|---|---|
| Break | stoppt den Lauf, Bundle landet in Incomplete Executions zur späteren Reparatur |
| Commit | behält bereits erfolgte Änderungen, stoppt den Rest |
| Rollback | macht bereits erfolgte Änderungen rückgängig, stoppt den Rest |
| Ignore | Modul-Fehler wird übergangen, Lauf läuft weiter — nur für wirklich folgenlose Fehler |
| Resume | Lauf läuft mit einem fest definierten Fallback-Wert weiter |

Die Wahl hängt an der Kritikalität des Moduls: ein Pflicht-Write (legt den
Datensatz an, von dem alles Weitere abhängt) verträgt kein pauschales
Ignore. Ein optionaler Anreicherungs-Call (z.B. ein Enrichment-Service, der
ausfallen darf, ohne den Kern-Datensatz zu gefährden) verträgt es.

## Retry mit Cap und Backoff

Ein Retry ohne Obergrenze gegen eine dauerhaft fehlerhafte API verbrennt
unbegrenzt Operationen und blockiert den Worker. Jeder Retry-Mechanismus
braucht eine feste Obergrenze und exponentiellen Backoff, nicht nur eine
kurze feste Wartezeit.

## Mit Warten gerufen: keine unvollständige Ausführung

Ein Szenario, das über `Call a scenario` mit „Wait for the scenario to
finish" gerufen wird, legt keine unvollständige Ausführung an. Make
unterbindet sie für diesen Lauf (im Lauf sichtbar als
`forceDLQCreationOff: true`), auch wenn „Store incomplete executions" am
gerufenen Szenario an ist.

Was daraus folgt:

- **Der Fehler geht an den Aufrufer zurück.** Der Lauf des gerufenen Szenarios
  endet mit Status Fehler, im gerufenen Szenario bleibt nichts zum Fortsetzen.
- **Make wiederholt dort nichts von selbst.** Das automatische Wiederholen bei
  Zeitüberschreitung, 429 und Verbindungsfehler hängt an der unvollständigen
  Ausführung. Jeder vorübergehende Fehler im gerufenen Szenario ist ein Abbruch.
- **Ein Break kann dort nicht parken.** Er endet mit „Creation of incomplete
  execution is not allowed". `Retry + park` und `Park run` gehören an Aufrufe
  ohne Warten und in das auslösende Szenario.
- **Der Fehlerweg liegt am Call-Modul des Aufrufers.** Dort wird der Fehler
  sichtbar gemacht (Hinweis am Datensatz, Meldung) und entschieden, wie es
  weitergeht.
- **Eine Kette mit Warten braucht einen wiederholbaren Neuanstoß.** Weil
  nichts fortgesetzt wird, läuft der Neulauf von vorn. Was ein Abbruch mitten
  im Schreiben stehen lässt, muss der Neulauf erkennen oder vorher entfernen.
- **Bei einem Direktstart gilt das nicht** (Run once, API, Replay): Dann hat
  das Szenario keinen Aufrufer und legt wie jedes andere eine unvollständige
  Ausführung an.

Die Gegenrichtung: Ohne Warten kann das gerufene Szenario parken und Make
wiederholt selbst, der Aufrufer sieht den Fehler aber nicht mehr und wartet
nicht auf das Ergebnis. Aufrufe laufen dann nebeneinander (A2, sync oder
async).

**Beleg (10.11.2026):** Ein sequenzieller Worker, mit Warten gerufen,
scheiterte an einer Zeitüberschreitung. Sein Lauf zeigte Status Fehler und
keine unvollständige Ausführung, der nächste Aufruf zehn Minuten später lief
normal. Eine Annahme aus dem Blueprint („der Worker behält eine
unvollständige Ausführung") hatte ein Audit vorher als Fakt geführt. Solche
Aussagen gehören an einem Lauf geprüft, nicht am Blueprint abgelesen.

## Sequenziell und parken: die Warteschlange steht

Läuft ein Szenario sequenziell und speichert unvollständige Ausführungen,
stellt Make jeden neuen Lauf zurück, solange eine unvollständige Ausführung
offen ist, auch während ihrer geplanten Wiederholungen (`iswaiting`,
`dlqCount`). Ein `Retry + park` (3 × 15 Minuten) hält damit alle Ereignisse
mindestens 45 Minuten an; scheitern alle Versuche, bleibt die Schlange stehen,
bis jemand die Ausführung löscht oder fortsetzt.

- **Worker nicht sequenziell.** Die Reihenfolge sichert der Dispatcher.
  Doppelte Writes bei gleichzeitigen Läufen verhindert ein Idempotenz-Gate
  (Sperre, Version, Search-then-Create), nicht die Warteschlange.
- **Sequenzieller Dispatcher:** Fehler melden und den Lauf beenden (`Stop`),
  nicht parken, es sei denn, das Anhalten ist gewollt (Reihenfolge vor
  Durchsatz) und steht in der Beschreibung.
- **Keine Probeläufe** mit ungültiger Eingabe an sequenziellen Szenarien:
  der geparkte Probelauf hält den nächsten echten Aufruf an.

**Beleg (19.11.2026):** Ein sequenzieller Dispatcher mit `Retry + park` am
Lese-Aufruf parkte um 10:01 einen Lauf; alle Ereignisse bis 10:55 warteten,
ein Beleg wurde nicht gebucht. Am selben Tag hielt ein Probelauf auf einen
gelöschten Entwurf (404, geparkt) den sequenziellen Worker an.

## Fehler im Fehlerweg parkt

Ein Modul im Fehlerweg ohne eigenen Fehlerweg parkt, wenn es scheitert: Make
legt das Bundle als unvollständige Ausführung ab („Bundle was COMMITTed to the
IEQ“), auch wenn der eigentliche Fehler schon behandelt war. In einem
sequenziellen Szenario steht damit der ganze Eingang.

- **Jedes Modul, das scheitern kann, hat einen Fehlerweg**, auch im Fehlerweg:
  Hinweis-Schreiber gehen ohne Hinweis weiter (`Resume`, „Continue without
  Hinweis“), die Störungsmeldung danach läuft trotzdem; Meldungen enden in
  `Skip notify error`. Ausgenommen ist die Ablaufsteuerung (Router, If-else,
  Merge, Iterator, Variablen setzen, die Direktiven selbst).
- **Ausnahme: Fehlerweg endet mit Break.** Endet der Fehlerweg ohnehin mit
  `builtin:Break` (`Retry + park`, `Park run`), brauchen die Module davor keinen
  eigenen Fehlerweg: Scheitern sie, parkt das Bundle wie beim Break. Der
  Unterschied: Es parkt sofort, ohne die Wiederholungen des Break, und die
  Meldung fehlt (sie fehlt mit `Skip notify error` ebenso). Muster:
  Meldung → Break, zwei Module statt drei. Wege mit `Stop`, `Ignore` oder
  `Resume` am Ende parken nicht und behalten den Fehlerweg ihrer Module
  (entschieden 15.12.2026, nach einem Umbau mit 86 solchen Wegen).
- **Vorlage:** `[Create] City` (selectedleafs, 27.11.2026): jedes Modul mit
  „Write error to Hinweis“ + „Continue without Hinweis“, `error.sync_aborted` +
  `Skip notify error`, `Stop`.

**Beleg (30.11.2026):** Im sequenziellen `[Dispatch] Upload Voucher` scheiterte
der Aufruf des Kopf-Lesers, der Fehlerweg „Note failed call“ wollte den Hinweis
an einen Beleg ohne Record-ID schreiben (422) und hatte selbst keinen
Fehlerweg. Der Lauf parkte, der Belegeingang stand über 24 Stunden.

## Leeres Suchergebnis: Make reicht ein Bundle weiter

Findet eine Suche (`airtable:ActionSearchRecords`) nichts, gibt Make ein leeres
Bundle weiter (`__IMTLENGTH__` 0, sonst kein Feld). Die Module dahinter laufen
mit leeren Werten weiter, Filter werden ausgewertet. Ein Filter, der auf einen
leeren Wert hin „passt“ (z. B. „Dateiname beginnt nicht mit …“), lässt es
durch.

- **Wache direkt hinter jeder Suche, deren Treffer weiterlaufen:** ein Filter
  auf die Record-ID (`{{N.id}}`, Operator „exists“), am ersten Modul oder am
  Router dahinter. Nicht darauf verlassen, dass ein späteres Modul zufällig
  filtert: Diese Wache geht beim nächsten Umbau verloren.
- **Bei Webhook-Verteilern ist das leere Ergebnis der Normalfall:** Eine
  Meldung löst einen Lauf aus, der die ganze Inbox liest. Kommen mehrere
  Meldungen je Datensatz oder mehrere Datensätze kurz nacheinander, bucht der
  erste Lauf alles und die übrigen finden nichts. Nach einer Sperre stauen sich
  Meldungen; ohne Wache parkt der Verteiler bei jeder davon erneut.

**Belege:** Lauf vom 09.11.2026 (`__IMTLENGTH__` 0, gestoppt nur vom Filter
eines späteren Moduls), 30.11.2026 und 01.12.2026 (leeres Bundle erreichte
„Read header“, Aufruf mit fehlendem Pflicht-Eingang `document_url`). Seit der
Wache „Has document“ (01.12.2026) enden solche Läufe nach der Suche mit zwei
Operationen.

## DLQ heilt nicht von selbst

Ein Eintrag in Incomplete Executions bleibt liegen, bis er aktiv per
DLQ-Replay abgearbeitet wird — er verschwindet nicht durch bloßes Warten
oder dadurch, dass der auslösende Datensatz das System auf anderem Weg
verlässt (z.B. eine View, die den Datensatz nach erfolgreicher Verarbeitung
nicht mehr zeigt). Der Eintrag und der Grund seines Entstehens sind zwei
unabhängige Zustände.
