# Handover — Session-Übergabe

Vorlage für die Übergabe an eine **frische Session**, die diesen Chat nie gesehen hat. Fünf Ziele, gleiches Skelett:
- **Thread** — im Projekt mit Koordinator der Normalfall (global-workflow §7); das Skelett ist sein Auftrag, so kurz wie möglich, weil Projektanweisungen, Projekt-Memory und Projektdateien schon da sind
- **Agent** — ohne Koordinator vom entscheidenden Chat selbst gestartet, der Normalfall für Entschiedenes und Umkehrbares (global-workflow §7); das Skelett ist sein Auftrag, braucht `## Bei Blocker` und eine maschinell prüfbare DoD
- **Claude Code** — ausgelöst durch einen 🧰-Werkzeugwechsel (global-workflow §4, §7)
- **frischer Chat** — ausgelöst durch einen 🔄-Kontextwechsel (global-workflow §7, „ein Task, ein Chat")
- **unbeaufsichtigter Lauf** — Umsetzung ohne Joscha (global-workflow §10), auch als Prompt eines einmaligen geplanten Tasks bei späterem Start (global-workflow §7); braucht zusätzlich `## Bei Blocker` und `## Für Joscha (manuell)`

## Leitgedanke

Ein Handover ist das **Gegenteil einer Zusammenfassung.** Eine Zusammenfassung komprimiert, was passiert ist. Ein Handover projiziert nach vorn: er trägt nur den *entschiedenen Zustand*, nicht die Herleitung. Das Denken ist HIER passiert — die neue Session darf settled questions nicht neu aufrollen.

## Prinzipien (in Reihenfolge der Wichtigkeit)

1. **Entschieden-Zustand, nicht Deliberation.** Outcomes nennen, nicht den Abwägungsweg. „Architektur steht: X. Nicht neu abwägen, umsetzen."
2. **Selbst-tragend, keine Chat-Referenzen.** Kein „wie oben besprochen", kein „die Datei die wir geändert haben". Die neue Session sieht kein „oben". Alles als konkreter Anker: Repo, Branch, exakte Pfade.
3. **Definition of Done / Stop-Grenze.** Besonders bei Ziel `Claude Code` (agentische Schleife): „Fertig wenn Tests grün + PR offen. Nicht weiter optimieren." Sonst wandert die Session.
4. **Negative Scope.** „Y ist bereits erledigt, nicht anfassen." Verhindert redundante oder zerstörerische Re-Arbeit.

**Nicht** mit reinpacken: Transcript-Dump (kuratierte Entscheidungen schlagen Verlauf) und Duplikate aus anderen Skills. Bei REGELN nur *nennen*, welche Skills drüben gelten — die lädt die neue Session selbst. DRY.

## Skelett

Die Felder WAS/WO/REGELN/OUTPUT sind die Prompt-Vollständigkeit aus global-workflow §1. **Entschieden** und **Bereits erledigt** sind die zwei handover-spezifischen Felder, die den eigentlichen Wert ausmachen.

```
# Handover → [Thread | Agent | Claude Code | frischer Chat | unbeaufsichtigt]

## Auftrag (WAS)
[Ein Satz: was gebaut/geändert wird]

## Repo & Dateien (WO)
Repo: …   Branch: …
Betroffen: [exakte Pfade — keine „die Datei von vorhin"]
Bau-Code: [Repo, für Make wemwi/make-library — nie Projektdateien]

## Entschieden (nicht neu abwägen)
[Outcomes aus diesem Chat: Architektur, Patterns, Namen, Versionsentscheidung]

## Bei Blocker
[Was tun, wenn X nicht geht — Entwurf, Alternative nur vorschlagen, wo stoppen (global-workflow §10)]

## Bereits erledigt / nicht anfassen
[Negative Scope: was steht schon, was darf nicht verändert werden]

## Geltende Skills (REGELN)
[Nur nennen, nicht zitieren — z.B. global-git-conventions + taskspezifischer Skill]

## Für Joscha (manuell)
[Handgriffe, die nur Joscha kann: .skill mounten, Einstellungen, Freigaben]

## Definition of Done (OUTPUT)
[Stop-Kriterium + Verifikation — z.B. „Tests grün, PR gegen main offen,
 Read-back per Blob-SHA". Bei Ziel Claude Code zwingend, sonst wandert die Session.]
```

## Ausfüll-Checks

- Ist jeder Pfad ein echter Anker (Repo + Branch + Datei), oder steckt noch ein „oben/vorhin" drin? → auflösen.
- Steht unter **Entschieden** ein Outcome oder eine Abwägung? → auf das Outcome reduzieren.
- Gibt es eine harte Stop-Grenze? Ohne sie schleift eine Code-Session weiter als gewollt.
- Wird ein Skill-Inhalt zitiert statt nur genannt? → auf den Namen kürzen.
- Hat ein Agent-Auftrag oder ein unbeaufsichtigter Handover eine Blocker-Regel und eine maschinell prüfbare DoD? → sonst ergänzen.
- Muss der Lauf auf etwas warten (CI, Release, andere Arbeit)? → Worauf, wie lange höchstens, was danach.
- Führt das Thema eine Statusdatei (global-workflow §11)? → unter WO nennen und in der DoD fortschreiben lassen.
