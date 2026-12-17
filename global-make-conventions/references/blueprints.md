# B10 — Blueprint- & Deploy-Hygiene

## Blueprint immer als JSON-Datei

Ein Blueprint wird nie als Prosa-Beschreibung, Chat-Text oder Teil-Snippet
übergeben — immer als vollständige, valide JSON-Datei. Das ist die einzige
Form, die verlustfrei importierbar ist und sich eindeutig gegen einen
vorherigen Stand diffen lässt.

## Query-String-Konvention für API-Calls

Wo ein Modul (nativ oder HTTP) Query-Parameter setzt, gehören sie in die
dafür vorgesehenen Parameter-/Query-String-Felder des Moduls — nicht als
Teil der URL zusammengebaut (String-Konkatenation). Beim aktuellen
generischen HTTP-Modul `http:MakeRequest` (v4) ist das die
`queryParameters`-Liste (`{name, value}`-Paare im Mapper), nicht die
`url`. Grund: das Modul übernimmt dann Encodierung (Sonderzeichen,
Leerzeichen) korrekt, und die Parameter bleiben im Blueprint als
strukturierte Werte statt als Teil eines unstrukturierten URL-Strings
sichtbar — leichter zu lesen, leichter zu ändern, ohne die URL-Struktur
selbst anzufassen.

## UI-Export statt programmatischem Full-Fetch

Für ein bereits bestehendes Szenario wird der Export über die Make-UI
(⋯ → Export Blueprint) angefordert, nicht ein programmatischer Full-Fetch
über die API. Der UI-Export liefert einen kleineren, saubereren Blueprint
ohne Laufzeit-Metadaten (z.B. ohne den `scheduling`-Key, ohne
Designer-Sample-Daten), die ein API-Fetch mitliefert und die beim
Zurückschreiben unnötige Diffs erzeugen.

Umgekehrt trägt die Kopie des Blueprints aus dem Editor in `metadata`
zusätzlich `zone` und `notes`, der Stand aus `scenarios_get` nicht (gelesen
14.11.2026). Wer beide Stände vergleicht, nimmt diese zwei Schlüssel aus.

## Aggregatoren: ganz oder gar nicht

Aggregator-Module (`util:TextAggregator`, `builtin:BasicAggregator` etc.)
sind mapper-fragil: ihre Bindung an das Feeder-Modul hängt an internen
Referenzen, die eine UI-Bearbeitung anders aktualisiert als ein
Blueprint-Edit. Ein Aggregator wird deshalb entweder komplett per Blueprint
bearbeitet oder komplett im UI — eine gemischte Bearbeitung (erst UI, dann
Blueprint-Patch oder umgekehrt) zerstört die Bindung leise, ohne sichtbaren
Fehler beim Speichern.

## Connection-Bindings nach jedem Update verifizieren

Ein programmatisches Update eines vollständigen Blueprints setzt
Connection-Bindings mal zurück, mal nicht — das Verhalten ist über
verschiedene Szenarien/Update-Wege hinweg nicht verlässlich vorhersagbar.
Die sichere Invariante ist deshalb: nach jedem Blueprint-Update die
Bindings aktiv prüfen (z.B. über die Modul-Konfiguration in der UI oder
einen Testlauf), statt sich auf ein einmal beobachtetes Verhalten zu
verlassen und anzunehmen, es gelte für jedes künftige Update gleich.

## StartSubscenario-Interface nach jedem Import verifizieren

Das Interface eines `Start scenario`-Triggers — die typisierten Inputs/Outputs,
über die ein Call-a-scenario-Ziel angesprochen wird — ist eine **eigene
Szenario-Einstellung**, kein Teil des Flows. Im UI-Export lebt es als
top-level `io`-Block (`input_spec`/`output_spec`), getrennt vom `flow`. Ein
Blueprint-Import, der diesen Block nicht mitträgt, **wischt das Interface leer**,
ohne einen Fehler zu werfen: das Szenario importiert grün, aber die deklarierten
Felder sind weg. Betroffen sind nur Call-a-scenario-Ziele (StartSubscenario-
Trigger) — `CustomWebHook`-Szenarien haben kein Interface und sind gegen diesen
Fehlermodus immun.

**Bau-Regel.** Jedes StartSub-Blueprint, das zum Import geht, behält seinen
top-level `io`-Block (`input_spec`/`output_spec`) — nie auf `name`/`flow`/
`metadata` reduzieren. Die Felder gehören zusätzlich in
`trigger.metadata.interface`, damit der Trigger-Knoten selbst sie kennt.

**Neue Ein- oder Ausgänge an allen drei Stellen (belegt 17.12.2026).** Ein
neuer Eingang oder eine neue Rückgabe nur im `io`-Block reicht nicht: Der Start
braucht ihn auch in `metadata.interface`, das `Return`-Modul
(`scenario-service:ReturnData`) die Rückgabe in `metadata.expect` (sonst fehlt
der Ausgang im Ergebnis des Aufrufers), und jeder Aufrufer („Call a scenario“)
das Feld in `metadata.expect[0].spec`. Check im Bauskript: jeder Name aus
`io.input_spec` steht in Start `metadata.interface` und in `expect[0].spec` der
Aufrufer, jeder aus `io.output_spec` in `metadata.expect` des Return.

**Pflicht-Verifikation nach jedem StartSub-Import.** Direkt nach dem Import das
Interface aktiv prüfen (`scenarios_interface(id)`). Ist es leer, wird es
restauriert: `validate_scenario_interface` (Kontrakt bilden) →
`scenarios_set-interface` (setzen). Nicht annehmen, das Interface sei
durchgekommen — der Import meldet keinen Fehler, wenn es fehlt.

**MCP-Falle bei der Restauration.** `scenarios_set-interface` lehnt ein
`help: ""` ab — das Feld braucht ≥1 Zeichen oder muss ganz weggelassen werden.
Ein Feld-Objekt vom Typ `text` hat die Form
`{name, type, label, required, multiline}` — `multiline` ist bei `text`
**Pflicht**, sonst schlägt das Setzen fehl.

**Weitere Interface-Befunde (gelesen 12. und 14.11.2026).**
- `validate_scenario_interface` lehnt die Listenform eines Eingangs ab
  (`type: array` mit `spec: [Felder]`), die Make selbst führt und versteht. Ein
  solches Interface lässt sich über diese Prüfung nicht wiederherstellen; dann
  zählt allein der `io`-Block im Import-JSON.
- Ein Eingang oder eine Rückgabe vom Typ Sammlung ohne den Schlüssel `spec`
  reicht alles durch. Mit leerer Spezifikation (`spec: []`) kommt ein Eingang
  leer an.
- Ob der Blueprint aus `scenarios_get` das Interface trägt, schwankt (am
  12.11.2026 nicht, am 14.11.2026 ja). Gelesen wird es deshalb immer über
  `scenarios_interface`.

**Symptom, wenn es durchrutscht** (Realfall 14.08.): ein Notification-Hub-
Szenario wurde mit leerem Interface importiert. Alle Referenzen auf die
Trigger-Bundle-Felder (`{{1.key}}`, `{{1.id}}`, `{{1.ctx}}`) liefen damit ins
Leere — jede ausgelöste Notification meldete „Unbekannter Schlüssel" und stürzte
auf den Default-Thread ab, was in `[400] message thread not found` endete. Ein
leeres Interface ist also kein kosmetischer Defekt, sondern bricht jeden
nachgelagerten Consumer, der auf die Trigger-Felder mappt.

## Scheduling nach jedem Import verifizieren

Dieselbe Klasse Fehler wie beim StartSub-Interface, nur an einer anderen
Einstellung: **der Import überschreibt das Scheduling.** Er zieht den Wert aus
dem Blueprint, und wenn der Blueprint einen Intervall-Wert trägt (weil er aus
einem anderen Szenario stammt, weil beim Zusammenbauen ein `scheduling`-Block
mitgeschleift wurde, oder weil der Export einen Zwischenstand konserviert hat),
steht das Szenario nach dem Import auf Intervall — auch wenn es vorher richtig
auf `immediately` lief.

**Warum das nicht auffällt.** Der Import meldet keinen Fehler. Das Szenario ist
aktiv, grün, und produziert Executions. Bei einem Webhook-Trigger wird die
Queue aber nur noch im Takt abgeholt, und jeder Zyklus quittiert mit
`Trigger cannot be handled when processing an incomplete execution` — 1 Operation,
kein Durchlauf, der eingehende Call ist weg. Details in `references/settings.md`.

**Pflicht-Verifikation nach jedem Import.** Direkt nach dem Import
`scenarios_get(id)` lesen und `scheduling` gegen den Soll-Zustand halten. Für
jedes Szenario mit `hookId` muss dort `{"type": "immediately"}` stehen. Nicht
annehmen, es sei durchgekommen — genau wie beim Interface.

**Ein `scheduling`-Block im Import-JSON schützt nicht** (beobachtet am
10.11.2026): Das Import-JSON eines Webhook-Szenarios trug top-level
`"scheduling": {"type": "immediately"}`, der Editor zeigte nach dem Import
trotzdem „Every 15 minutes". Beim Import über die Oberfläche deshalb vor dem
Speichern die Anzeige oben rechts lesen und in den „Schedule settings" auf
„Immediately" stellen (Runs je Minute wie vorher), danach wie oben per
`scenarios_get` prüfen.

**Was der Editor dabei zeigt (gelesen 14.11.2026):** Die Anzeige springt schon
beim Import auf „Every 15 minutes“, sichtbar vor dem Speichern. Wer vor dem
Speichern zurückstellt, speichert den falschen Zeitplan nie. Das Feld „Maximum
runs to start per minute“ zeigt nach dem Zurückstellen 100; wird es geleert,
speichert der Editor `maximum_runs_per_minute: null`. Dann den Wert von vorher
eintragen oder nach dem Speichern den Zeitplan allein richtigstellen und
zurücklesen.

**Praktisch: die Nachkontrolle ist eine Liste, kein Einzelcheck.** `scenarios_list`
gibt `hookId` und `scheduling` in derselben Antwort zurück. Ein Abgleich über den
ganzen Team-Bestand („jedes Szenario mit `hookId` ≠ null hat
`scheduling.type = immediately`") findet auch die Fälle, die ein früherer Import
gekippt hat und die seitdem still mitlaufen. Zweites Signal im selben Datensatz:
ein Execution-Zähler, der zur fachlichen Häufigkeit nicht passt (vierstellig bei
einem Szenario, das ein paar Mal pro Woche laufen sollte) — das sind die
Leerzyklen.

## Kein Router in einem If-else-Zweig

Der Make-Editor lehnt einen Router ab, der zwischen einem If-else und seinem
Merge steht oder im Zweig eines If-else ohne Merge: „Routers can't be used
between If-else and Merge modules“ und „This Router is inside an If-else branch
that hasn't been closed with a Merge module, so the scenario can't run“.
`validate_blueprint_schema` prüft das nicht und meldet „Blueprint is valid“
(Realfall 11.11.2026: Import im Editor abgelehnt, die Prüfung vorher grün).

**Statt des Routers** ein eigenes If-else mit Merge im Zweig (Make: Nested
If-else and Merge). Die Bedingung steht am Zweig, nicht als Filter am ersten
Modul des Zweigs. Ein leerer Sonst-Zweig trägt einen Platzhalter
(`placeholder:Placeholder`), damit das Bündel den Merge erreicht. Ohne
Platzhalter verliert ein leerer Zweig beim Import still die Merge-Verbindung
(Re-Export `merge: false`, der Merge kennt nur einen Zweig; belegt 17.12.2026).
Ein Sonst-Zweig mit Platzhalter trägt `merge: true`, der Merge `filters` mit
einem Eintrag je Zweig (`[null, null]`). `scenario_get` zeigt Platzhalter nicht,
nur der UI-Export. If-else und
Merge kosten laut Make Operationen, aber keine Credits. Der Editor ergänzt am
Else-Zweig eines neuen If-else `disabled: false`; beim Gegenlesen ist das keine
Abweichung (gelesen 12.11.2026).

**Gemessen in der Laufansicht (zwei Läufe, 13.11.2026):** Merge zählt als
Operation mit 0 Credits; If-else, Platzhalter und Start zählen nicht. Ein
Code-Schritt kostet 2 Credits. „Call a scenario“ zählt nicht in der Summe der
Operationen des Laufs und kostet 0 Credits.

**Prüfung vor der Lieferung**, im Bauskript oder Test: den Fluss rekursiv
durchgehen; unter `branches[].flow` eines `builtin:BasicIfElse` darf kein
`builtin:BasicRouter` stehen, auch nicht in verschachtelten Zweigen. Ein If-else
in einer Router-Route ist erlaubt (geprüft am Live-Stand).

## Kein Filter am ersten Modul eines If-else-Zweigs

Make verwirft beim Import still den Filter am ersten Modul eines If-else-Zweigs.
Import und Speichern laufen ohne Meldung durch, das Szenario läuft danach ohne
die Bedingung. Realfall 15.12.2026: Beim Umbau eines Szenarios wanderten Module
per Skript in den Zweig „Not in Shopify“ eines neuen If-else; der Filter
„Mapping ok“ am ersten davon war nach dem Import weg, 110 s lang ohne Filter
(kein Lauf in der Zeit). Gefunden hat es erst der Vergleich des Re-Exports mit
dem Bau.

**Wohin die Bedingung gehört:** gilt sie für den ganzen If-else, als Filter am
If-else-Modul selbst (dort bleibt sie beim Import, belegt am selben Fall); gilt
sie nur für einen Zweig, in dessen Bedingung. Das deckt sich mit der Regel oben
(„Die Bedingung steht am Zweig, nicht als Filter am ersten Modul des Zweigs“).

**Prüfung vor der Lieferung**, im Bauskript oder Test: unter `branches[].flow[0]`
eines `builtin:BasicIfElse` kein `filter`, auch in verschachtelten Zweigen. Nach
dem Import den Re-Export gegen den Bau vergleichen (Prüfsumme des Flusses), nie
ohne diesen Vergleich abschließen.

## Bytes nie mehrfach durch den Kontext

Ein Blueprint-Inhalt sollte innerhalb eines Chat-/Agent-Kontexts nicht
wiederholt gelesen und vollständig zurückgeschrieben werden — jeder
Lese-Schreib-Zyklus verdoppelt die Bytes im Kontext und akkumuliert über
mehrere Korrekturschleifen. Die konkrete Mechanik (Basis = installierte/
exportierte Version, Edits als Diff statt Volltext, ein einziger
vollständiger Durchlauf beim finalen Paketieren) ist projektübergreifend in
`global-workflow` §4 beschrieben und wird hier nur als Prinzip referenziert,
nicht dupliziert.
