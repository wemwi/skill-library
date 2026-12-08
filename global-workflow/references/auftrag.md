# Thread-Auftrag

Vorlage für den Auftrag an einen Thread, der diesen Verlauf nie gesehen hat. Zwei Ziele, gleiches Skelett:
- **Thread** — der Normalfall (global-workflow §7); so kurz wie möglich, weil Projektanweisungen, Projekt-Memory und Projektdateien schon da sind
- **unbeaufsichtigter Lauf** — Thread oder einmaliger geplanter Task ohne Joscha (global-workflow §7, §10); braucht zusätzlich `## Bei Blocker`, `## Für Joscha (manuell)` und eine maschinell prüfbare DoD

## Leitgedanke

Ein Thread-Auftrag ist das **Gegenteil einer Zusammenfassung.** Eine Zusammenfassung komprimiert, was passiert ist. Ein Thread-Auftrag projiziert nach vorn: Er trägt nur den *entschiedenen Zustand*, nicht die Herleitung. Das Denken ist HIER passiert — der Thread darf settled questions nicht neu aufrollen.

## Prinzipien (in Reihenfolge der Wichtigkeit)

1. **Entschieden-Zustand, nicht Deliberation.** Outcomes nennen, nicht den Abwägungsweg. „Architektur steht: X. Nicht neu abwägen, umsetzen."
2. **Selbst-tragend, keine Verweise auf den Verlauf.** Kein „wie oben besprochen", kein „die Datei die wir geändert haben". Der Thread sieht kein „oben". Alles als konkreter Anker: Repo, Branch, exakte Pfade.
3. **Definition of Done / Stop-Grenze.** „Fertig wenn Tests grün + PR offen. Nicht weiter optimieren." Sonst wandert der Thread.
4. **Negative Scope.** „Y ist bereits erledigt, nicht anfassen." Verhindert redundante oder zerstörerische Re-Arbeit.

**Nicht** mit reinpacken: Transcript-Dump (kuratierte Entscheidungen schlagen Verlauf), Duplikate aus anderen Skills und was schon in Projektanweisungen oder Projekt-Memory steht. Bei REGELN nur *nennen*, welche Skills gelten — die lädt der Thread selbst. DRY.

## Skelett

Die Felder WAS/WO/REGELN/OUTPUT sind die Prompt-Vollständigkeit aus global-workflow §1. **Entschieden** und **Bereits erledigt** sind die zwei auftragsspezifischen Felder, die den eigentlichen Wert ausmachen.

```
# [Typ] [Thema] · [Aufgabe]
Ziel: [Thread | unbeaufsichtigt]

## Auftrag (WAS)
[Ein Satz: was gebaut/geändert wird]

## Repo & Dateien (WO)
Repo: …   Branch: …
Betroffen: [exakte Pfade — keine „die Datei von vorhin"]
Bau-Code: [Repo, für Make wemwi/make-library — nie Projektdateien]

## Entschieden (nicht neu abwägen)
[Outcomes: Architektur, Patterns, Namen, Versionsentscheidung]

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
 Read-back per Blob-SHA". Zwingend, sonst wandert der Thread.]
```

## Ausfüll-Checks

- Ist jeder Pfad ein echter Anker (Repo + Branch + Datei), oder steckt noch ein „oben/vorhin" drin? → auflösen.
- Steht unter **Entschieden** ein Outcome oder eine Abwägung? → auf das Outcome reduzieren.
- Gibt es eine harte Stop-Grenze? Ohne sie schleift der Thread weiter als gewollt.
- Wird ein Skill-Inhalt zitiert statt nur genannt? → auf den Namen kürzen.
- Hat ein unbeaufsichtigter Auftrag eine Blocker-Regel und eine maschinell prüfbare DoD? → sonst ergänzen.
- Muss der Lauf auf etwas warten (CI, Release, andere Arbeit)? → Worauf, wie lange höchstens, was danach.
- Führt das Thema eine Statusdatei (global-workflow §11)? → unter WO nennen und in der DoD fortschreiben lassen.
