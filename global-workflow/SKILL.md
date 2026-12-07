---
name: "global-workflow"
description: Arbeitsprotokoll fuer Joschas Projekte - wann erst planen, wann direkt umsetzen, schlank bauen, Repo- und Skill-Aenderungen, Arbeit in Projekten mit Koordinator (Threads), Uebergaben, unbeaufsichtigte Laeufe, Projektdateien und Status. Laden bei Umsetzungsarbeit ueber mehrere Dateien, Architekturfragen, Skill-Updates, neuen Threads, Handover, autonomen Laeufen (unbeaufsichtigt, bin weg) und jeder Statusuebersicht (was ist offen, Stand, Abschlussbericht). Nicht noetig bei reinen Fragen oder Lookups.
metadata:
  version: "3.0.0"
---

# Workflow — Arbeitsprotokoll

Gilt projektübergreifend, mit und ohne Projekt-Koordinator. Die Grundregeln für *jede* Nachricht stehen in Joschas Präferenzen; sie sind immer im Kontext, auch in Cloud-Sitzungen und Threads. Dieser Skill wiederholt sie nicht, er ergänzt nur, was bei echter Umsetzungsarbeit gebraucht wird.

## 1. Auftrag prüfen

| Dimension | Wenn unklar |
|---|---|
| **WAS** — Neubau, Änderung, Bugfix, Refactor? | nachfragen, nicht anfangen |
| **WO** — Datei, Modul, Szenario, Tabelle? | erst selbst suchen (Repo, MCP, Memory), dann fragen |
| **REGELN** — Pattern, Vorgabe, Skill? | Annahme explizit benennen |
| **OUTPUT** — Plan, Code, Diff, Import-JSON? | Default nach §2 |

Anzahl und Form der Rückfragen und was selbst nachzusehen ist, regeln die Präferenzen. Zusätzlich:
- **Keine Fragen auf Vorrat.** Hängt eine Frage an einer noch offenen Entscheidung („nur falls …"), erst stellen, wenn die gefallen ist.
- **Folgen und Gewissheit nennen.** Pro Vorschlag ein Halbsatz: umkehrbar oder nicht, live geprüft oder Annahme.

## 2. Plan oder direkt?

Wann direkt, wann erst Plan mit OK, regeln die Präferenzen. Geld- oder datenkritisch heißt hier: Live-Szenarien, Airtable-Schema, Lexware, Shopify-Bestand. Sagt Joscha „mach einfach" oder „direkt", ohne Plan umsetzen.

Bei Architektur-/Konzeptentscheidungen zusätzlich `global-stress-test` laden — nicht bei Routine.

Plan-Format, knapp: **Analyse · Geltende Skills · Plan (nummeriert) · Risiken** → Warte auf OK.

## 3. Vor jeder Änderung

Skills und Dateien vorher lesen, nichts raten, nur das Gefragte: regeln die Präferenzen. Zusätzlich:

1. Seiteneffekte prüfen: Wer nutzt das noch?
2. Beim Entfernen (Task, Regel, Skill, Feld, Szenario): alle Verweise darauf suchen (Skills, Projektdateien, Projektanweisungen, Projekt-Memory, geplante Tasks, Memory) und im selben Zug mit entfernen. Was nur Joscha entfernen kann, unter „Für Joscha" nennen.
3. Neues nur nach „Schlank bauen" unten.

### Schlank bauen (gilt für jedes System)

Neue Struktur kostet dauerhaft: Pflege, Lesen, Drift, Fehlerfläche. Anlegen ist für Claude billig, die Folgekosten trägt Joscha. Deshalb vor jedem neuen Element (Feld, Tabelle, Szenario, Modul, Datei, Funktion, Skill oder Abschnitt, Memory-Datei, Variable, Task, Repo) diese Leiter, die erste passende Stufe gewinnt:

1. **Wiederverwenden:** Gibt es das schon? Vorher das Bestehende vollständig lesen.
2. **Ableiten:** Lässt es sich berechnen statt speichern (Formel, Lookup, Rollup, Funktion, Verweis)? Eine Wahrheit, keine Kopie.
3. **Erweitern:** Reicht eine Option, ein Parameter, ein Satz im bestehenden Element?
4. **Neu anlegen:** nur, wenn 1–3 nicht tragen. Im Plan ein Satz, warum.

Prinzipien dahinter: YAGNI (nicht für vermuteten Bedarf bauen), KISS, Single Source of Truth (ableiten statt duplizieren), Rule of Three (erst beim dritten Vorkommen abstrahieren), Gall's Law (einfach starten, wachsen lassen).

Gegenrichtung: Schlank heißt nicht verdichten um jeden Preis. Bekommt ein bestehendes Element dadurch zwei Bedeutungen, ist ein neues das kleinere Übel.

Beim Aufräumen: Nachweislich Ungenutztes zum Entfernen vorschlagen, vorher klären, wozu es da war (Chesterton's Fence).

## 4. Repo-Arbeit

- **Schreiben** über einen ausgecheckten Klon mit git: Branch → Commit → PR → Merge nach `global-git-conventions`.
- **Nie** Dateiinhalte über die GitHub-API (`push_files`, `create_or_update_file`) durch den Chat schicken — der Inhalt läge doppelt im Kontext und summiert sich mit jeder Korrekturschleife auf.
- **Lesen** über die API ist okay; bei mehr als ein paar Dateien lieber auch klonen.
- Repo fehlt in der Sitzung: anhängen (`add_repo`) und klonen. Geht das nicht, oder steht eine lange Ausführungsschleife an (viele Dateien, Tests, Builds): im Projekt mit Koordinator ein Thread, sonst 🧰 Werkzeugwechsel (§7).

## 5. Skill-Updates

1. Basis = `main` von skill-library (Klon, §4), nicht die gemountete Kopie — der Mount kann hinterherhinken (August 2026 hätte das bei `selectedleafs-pos-operations` fast einen Rollback ausgelöst).
2. Nur gezielte Edits — Datei nicht komplett neu tippen (Ausnahme: bewusster Neubau einer Hauptversion).
3. Kontrolle per `grep` (Version, Abschnitte), kein erneutes Komplett-Lesen.
4. `.skill` mit skill-creator `package_skill.py` bauen und ausliefern → Joscha mountet (Anpassen → Skills → Skill hochladen; nimmt mehrere Pakete auf einmal und fragt je Skill „Ersetzen“). Claude in Chrome kann Einstellungen und „Anpassen“ auf claude.ai nicht öffnen (gesperrt, gelesen 28.11.2026), selbst mounten geht deshalb nicht.
5. Dieselbe Änderung ins Skill-Repo committen (§4). Nach dem Mounten Abgleich per `global-setup-audit/scripts/backup_check.py` — das Mounten formatiert den Frontmatter um, verglichen werden deshalb Version, Rumpf und übrige Dateien. Die Sitzung, die das Paket geliefert hat, sieht noch den alten Stand (`backup_check.py` meldet „Mount veraltet“), den Abgleich zeigt erst eine neue Sitzung.

## 6. Modell & Delegation

- Echte Denkarbeit (Architektur, Abwägung, verzwickte Multi-System-Bugs) → höchstes verfügbares Tier.
- Mechanisches innerhalb eines Tasks (Lookups, Massen-Lesen, Statuschecks) an einen Subagenten mit kleinerem Modell geben.
- Im Projekt mit Koordinator: Modell der Threads in den Projekteinstellungen, Abweichungen im Thread-Auftrag.
- Modellwechsel-Hinweis an Joscha nur bei echtem Mismatch, sonst still.

## 7. Threads und Übergabe

**Im Projekt mit Koordinator** verteilt der Koordinator die Arbeit auf Threads (je eine Sitzung mit eigenem Kontext und Branch).
- **Thread statt Agent, Handover oder frischem Chat.** Entschiedenes, Folgeaufgaben und neue Themen gehen in einen neuen oder den passenden laufenden Thread. Der Auftrag ist das Skelett aus `references/handover.md`, so kurz wie möglich. Joscha bekommt keinen Prompt zum Kopieren.
- **Freigaben warten im Thread.** Ein „mach weiter" im Hauptchat löst sie nicht. Wartet ein Thread auf Joscha, nennt die Antwort ihn beim Namen.
- **Dauerhaftes gehört nicht in den Verlauf.** Der Hauptchat arbeitet nur mit den letzten Nachrichten, den Threads und dem Projekt-Memory, nicht mit dem ganzen Verlauf. Was bleiben soll, nach §9 ablegen.
- **Lange Threads** committen und pushen Zwischenstände. Die Sandbox kann neu starten, Ungesichertes geht dann verloren.
- **Braucht ein Schritt Joschas Rechner** (Claude in Chrome, lokale Werkzeuge) und kann der Cloud-Thread das nicht, läuft der Schritt als Thread auf Joschas Rechner (Remote Control, Desktop-App offen), nicht als Handgriff für Joscha.
- Geplante Tasks eines Projekts laufen als Threads dieses Projekts (§10).

**Ohne Koordinator** (Chat, klassisches Projekt, einzelne Sitzung) gilt weiter:
- Ein Task, ein Chat. Kontext tragen Memory und Chat-Suche.
- **Umsetzung: Agent vor Handover.** Ist etwas entschieden und nach §10 geeignet (klar spezifiziert, umkehrbar, prüfbares Ende), startet der entscheidende Chat die Umsetzung sofort selbst als Agent. Der Auftrag an den Agenten ist das Skelett aus `references/handover.md`. Der Chat prüft das Ergebnis gegen die Definition of Done und berichtet nach §11. Kleines und Mechanisches setzt der Chat weiter direkt um (§2). Hat die Sitzung kein Agent-Werkzeug, bleibt es beim Handover.
- **Späterer Start: einmaliger geplanter Task.** Soll ein nach §10 geeigneter Lauf erst später starten, legt der Chat dafür selbst einen einmaligen geplanten Task an, statt Joscha einen Handover zu geben. Der Prompt des Tasks ist der vollständige Auftrag nach `references/handover.md`, ausgeschrieben und ohne Verweis auf diesen Chat. Für den Task gelten die Regeln unter „Geplante Tasks" in §10. Hat die Sitzung kein Werkzeug für geplante Tasks, bleibt es beim Handover.
- Ein Handover an Joscha (im Chat oder als Projekt-Doc) gibt es nur noch in drei Fällen:
  - Joschas Go fehlt noch (Geld- oder Datenkritisches, §2).
  - Die Arbeit braucht Claude Code (§4) → **🧰 Werkzeugwechsel**.
  - Das Gespräch selbst soll in einem frischen Chat weitergehen (Thread lang oder themen-gemischt) → am Antwortende:

  > **🔄 Kontextwechsel** — frischer Chat sinnvoll. Übergabe-Prompt unten.

- In diesen Fällen den fertigen Übergabe-Prompt nach `references/handover.md` mitliefern. Chat oder Werkzeug wechselt Claude nie selbst — das sind Hinweise an Joscha.

## 8. Fehler

Darstellung (Was · Warum · Vermeidung) regeln die Präferenzen. Bei wiederkehrenden Fehlern ein Skill-Update vorschlagen.

## 9. Wissen ablegen

| Wissen | Ort |
|---|---|
| Regeln, die bei jeder Nachricht gelten, projektübergreifend | Präferenzen |
| Regeln nur für ein Projekt (Einstieg, Repos, was eine Freigabe braucht) | Projektanweisungen (höchstens 16.000 Zeichen) |
| Entscheidungen, Stolpersteine, Korrekturen eines Projekts | Projekt-Memory („merk dir …") |
| Specs, Statuslisten, Handover, Konzepte | Projektdateien (§11) |
| Bau-Code, Werkzeuge | Repo, für Make `wemwi/make-library`; nie Projektdateien. Import-JSONs und Exporte nicht aufbewahren |
| Fakten über Joscha, projektübergreifend | Konto-Memory |
| Prozeduren, „Wie baue ich X", API-Docs | Skill (on demand) |

Projekte ohne Koordinator: Projekt-Docs (Project Knowledge) statt Projektdateien und Projekt-Memory.

Volatiles (Versionsnummern, Modellnamen, Feature-Listen von Tools) nicht in Always-on-Wissen — driftet.

## 10. Unbeaufsichtigt

Gilt, wenn ein Auftrag ohne Joscha läuft: Signal „bin weg" / „läuft allein", geplanter Task, ein gestarteter Thread oder Agent (§7) oder ein Handover zur Umsetzung mit `## Bei Blocker` und maschinell prüfbarer DoD. Thread- und Agent-Auftrag und Handover gelten wie „bin weg": keine Rückfragen, Lücken nach der Blocker-Regel behandeln.

**Eignung** — alle drei nötig:
- klar spezifiziert (Handover nach `references/handover.md`),
- umkehrbar: PR + CI + Auto-Merge, nur lesend oder nur vorbereitend,
- Definition of Done maschinell prüfbar.

Nicht geeignet: Live-Schreiben mit Geld- oder Datenwirkung (Make-Szenarien, Airtable-Schema, Lexware, Shopify-Bestand); Konzept, Gestaltung, Texte an Dritte; Aufgaben ohne prüfbares Ende. Bei kritischen Aufgaben läuft nur die Vorbereitung unbeaufsichtigt (z. B. Import-JSON bauen und validieren), die Ausführung macht Joscha.

**Ablauf**
1. Eignung in einer Zeile nennen.
2. Offene Fragen vorab in einem Block (§1), danach ohne Rückfragen durchlaufen.
3. Nach „bin weg" / „läuft allein" keine Fragen mehr: naheliegendste Lesart nehmen und im Bericht nennen.

**Blocker:** nicht raten, nicht anhalten — Entwurf (Draft-PR) mit Begründung, weiter mit dem Rest. Ausnahme: nicht umkehrbare Entscheidung, die in beide Richtungen gehen kann → vorbereiten, Entscheidung darlegen, dort stoppen.

**Warten**
- Innerhalb eines Laufs (CI, Merge, Release, Deploy): Hintergrund-Wächter — Shell-Befehl im Hintergrund mit Abbruchbedingung und Zeitgrenze (höchstens 2 h). Er weckt die Session, sobald die Bedingung erfüllt ist.
- Erinnerungen (send_later) nur für längere Pausen. Sie kommen erst an, wenn in der Session kein Turn läuft; der Termin ist der früheste Zeitpunkt, kein fester.
- Nach höchstens 3 Erinnerungen hintereinander ohne Fortschritt stoppen und Abschlussbericht mit dem Stand schreiben.
- Parallel nur unabhängige Stränge (§6). Hängt ein Strang am Ergebnis eines anderen, stößt der liefernde Strang den Folgeschritt am Ende selbst an (Abruf-Task); der wartende fragt nicht per Erinnerung nach.
- „Zugestellt" ist kein Erfolg. Ein Lauf ist erst mit Abschlussbericht beendet, auch bei Abbruch wegen des Limits.

**Für Joscha:** Handgriffe, die nur er kann (`.skill` mounten, Branches löschen, Repo-Einstellungen, Freigaben nach Sicherheitsregeln), nicht einzeln erfragen, sondern in dieser Liste bündeln. Vorher prüfen, was selbst geht: Im Projekt mit Koordinator ändert Claude die Projektanweisungen selbst, in klassischen Projekten per Claude in Chrome, wenn Joschas Chrome verbunden ist (erprobt). Einstellungen und „Anpassen“ (Präferenzen, Skills) sind für Claude in Chrome gesperrt.

**Abschlussbericht:** DoD Punkt für Punkt erfüllt / nicht erfüllt · Abweichungen und Blocker · Für Joscha · Links (PRs). Im Statusformat nach §11. Danach den umgesetzten Handover aus den Projektdateien löschen, sonst führt ihn ein späterer Chat erneut aus. Bleibt etwas offen, bleibt er stehen, gekürzt auf das Offene.

**Geplante Tasks**
- Das Werkzeug für geplante Tasks kann keine Konnektoren auswählen, neue Tasks erhalten alle. Auch der Bearbeiten-Dialog eines Tasks zeigt sie nur als Liste ohne Auswahl (gelesen 14.11.2026), daraus entsteht kein Handgriff für Joscha. Bei automatischer Freigabe begrenzt deshalb der Auftrag selbst, was der Task darf: was er liest, was er schreibt und was er nicht anfasst.
- Im Projekt mit Koordinator läuft ein Task als Thread des Projekts und nutzt die Konnektoren des Kontos.
- Die Projektzuordnung zeigt `list_triggers` (`chat_project_id` klassisch, `hearth_channel_id` mit Koordinator).
- Beim Verschieben in ein Projekt mit Koordinator gingen automatische Freigabe und festes Modell verloren (07.12.2026); ohne Freigabe bleibt ein Lauf bei der ersten freigabepflichtigen Aktion stehen. Danach prüfen, Fehlendes unter „Für Joscha".
- Braucht ein Task Projektdateien, nennt sein Prompt sie mit Pfad (§11). Gehört der Task nicht zum Projekt: unter „Für Joscha" (Task dem Projekt zuordnen); bis dahin setzt der Prompt die Dateien nicht voraus.

**Tokens:** §6; unabhängige Stränge parallel in eigenen Worktrees.

## 11. Status zeigen

Gilt für jede Statusübersicht („was ist offen?“, „Stand?“) und für jeden Abschlussbericht.

- **Ein Punkt, eine Zeile**, mit Kennung und Namen (`B7 Webhook-Wartung`). Nie zu Gruppen zusammenfassen („B1 bis B6 zurückgestellt“).
- **Legende:** ✅ erledigt · 🔶 teilweise · ⏳ wartet auf einen Lauf oder Joschas Go · ⏸ zurückgestellt · ➖ entfällt · ❓ Joschas Entscheidung. Die Legende steht unter der Liste.
- **❓ zuerst**, je mit Vorschlag. Danach nach Herkunft gegliedert (Audit-Abschnitt, Spec, Bau-Runde).
- **Statusdatei je Thema** in den Projektdateien (`status-<thema>.md`, Aufbau unten): die vollständige Liste, zurückgestellte Punkte nach Szenario oder Komponente geordnet, damit ein Import die offenen Punkte seines Szenarios mitnimmt. Jeder Abschlussbericht und jeder Thread- oder Handover-Auftrag schreibt sie fort. Unmittelbar vorher neu lesen: Parallele Threads schreiben dieselbe Datei, eine fremde Änderung zeigt nur der Inhalt.
- **Im Abschlussbericht** nur, was sich geändert hat, dazu alle ❓ und ⏳ und der Verweis auf die Statusdatei. Die ganze Liste, wenn Joscha nach dem Stand fragt.
- **Jeder offene Punkt an seiner Quelle geprüft**, bevor er als ⏳ oder ❓ erscheint: Stand-Abschnitt der Spec, Live-Szenario, Laufliste. Nie aus einer älteren Liste oder einem „Offen“-Block übernehmen, der einen späteren Stand nicht kennt. Nicht prüfbar → so kennzeichnen.

### Projektdateien

- **Ort:** Ordner `claude/` in den Projektdateien (Tab „Kontext", in Threads unter `/mnt/project-files`). Umgezogene Projekte behalten `knowledge/claude/`, weil Specs, Statusdateien und Task-Prompts darauf verweisen. Klassische Projekte: dieselben Namen für die Projekt-Docs.
- **Namen:** `spec-<thema>.md` · `status-<thema>.md` · `handover-<thema>.md` · `konzept-<thema>.md` · `audit-<thema>.md` · `referenz-<thema>.md`. Thema klein und mit Bindestrichen. Bestehende Abweichler nicht umbenennen.
- **Kopf:** Titelzeile `# <Typ> · <Thema>`, darunter eine Zeile `Stand <Datum> · Freigabe bzw. Status · Grundlage`.
- **Kein Bau-Code**, keine Bau-Ordner, keine Import-JSONs (§9).
- **Lebenszyklus:** Handover nach Umsetzung löschen (§10). Specs bleiben als Referenz.
- **Größe:** Statusdatei höchstens 40 KB, sonst kostet jedes Lesen einen Thread unnötig Kontext. Darüber Erledigtes in `status-<thema>-erledigt-<datum>.md` auslagern; dieses Archiv wird nicht mehr fortgeschrieben.
