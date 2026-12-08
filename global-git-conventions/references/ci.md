# ci.md — Auto-Merge für alle PRs + CI sparsam

Zwei Regeln, die zusammengehören: **jeder PR mergt sich selbst**, sobald seine Prüfung
grün ist — und **die Prüfung kostet nur so viele Actions-Minuten wie nötig**.

## Warum Minuten zählen

Öffentliche Repos mit Standard-Runnern sind frei. Private Repos haben ein Monatskontingent
(GitHub Free 2.000, Pro 3.000 Minuten), danach wird pro Minute abgerechnet
(Linux 2-Core 0,006 $, Windows 2-Core 0,010 $, macOS ein Vielfaches). **Jeder Job wird auf
volle Minuten aufgerundet** — ein 5-Sekunden-Job kostet 1 Minute. Ist das Kontingent ohne
Budget aufgebraucht, blockiert GitHub alle Läufe.

Messwert (Okt. 2026, `first-commerce-import-*`): > 1.000 Läufe in drei Wochen je Repo;
größte Posten waren Windows-Tests bei jedem PR-Push, Doppelläufe nach dem Merge und ein
Automerge-Workflow, der nach jedem anderen Workflow und zusätzlich stündlich startete.

## Auto-Merge für alle PRs

- **Jeder PR wird gemergt (Squash), sobald seine Prüf-Jobs grün sind.** Release-PRs mergt
  `release-please.yml` selbst (`automation.md`).
- **Ausnahmen:** Entwürfe, PRs aus Forks, `renovate/*` (Renovate bleibt manuell,
  `automation.md`), `release-please--*` und PRs mit Label **`kein-automerge`**. Label
  entfernen → Merge läuft nach (`unlabeled`-Event).
- **Mechanik:** ein `automerge`-Job als **letzter Job im Prüf-Workflow**, `needs:` auf die
  Prüf-Jobs. Vorlage: `assets/automation/automerge.yml`. Merge per PAT `RELEASE_PLEASE`,
  damit release-please danach anläuft (`automation.md`, Stolperfalle 1).
- **Nicht** als eigener Workflow über `workflow_run` und **nicht** per Cron-Polling: Beides
  startet bei jedem anderen Workflow bzw. stündlich einen Lauf — jeder kostet mindestens
  eine Minute, fast immer ohne etwas zu tun.
- **Kein natives `--auto`**: braucht Required Checks bzw. in privaten Repos GitHub Pro
  (`automation.md`, Hinweis „Kein Allow auto-merge").
- Repo ohne PR-Prüfung: den `check`-Job der Vorlage weglassen, `needs:` streichen — der PR
  mergt dann direkt.
- **Mehrere PRs zur selben Zeit:** Werden im selben Repo mehrere PRs gleichzeitig geöffnet,
  kann ein Merge mit „Base branch was modified. Review and try the merge again.“ scheitern,
  weil im selben Moment ein anderer PR gemergt wurde (15.11.2026, `skill-library`). PRs
  deshalb nacheinander öffnen. Ist es passiert: den gescheiterten Job neu starten
  (`rerun-failed-jobs`), er mergt dann.

## CI-Sparregeln

**MUST** in privaten Repos, **SHOULD** in öffentlichen.

1. **`timeout-minutes` an jedem Job.** Default sind 360 Minuten — ein hängender Job frisst
   sonst sechs Stunden.
2. **`concurrency` mit `cancel-in-progress: true`** je PR/Branch. Ein neuer Push bricht den
   veralteten Lauf ab.
3. **Kein Doppellauf nach dem Merge.** Was auf dem PR grün war, läuft nach dem Squash-Merge
   nicht noch einmal auf `main`. Auf `push: main` laufen nur Deploy und release-please.
4. **Entwürfe prüfen nur schnell.** Die volle Suite läuft erst ab `ready_for_review` bzw.
   für Nicht-Entwürfe.
5. **Windows/macOS nur wo nötig** — und dann einmal vor dem Merge (nicht bei jedem Push)
   oder per `paths`-Filter nur bei plattformrelevanten Dateien.
6. **`paths`/`paths-ignore`**, damit reine Doku-Änderungen keine Tests starten.
7. **Ereignis statt Polling.** Kein Cron für etwas, das ein Event auslösen kann.
8. **Renovate bündeln:** montags vor 6 Uhr (`schedule`, `Europe/Berlin`) ein gebündelter
   Minor/Patch-PR je Repo; Major (und 0.x-Minor) erst nach Häkchen im Dependency
   Dashboard. So startet nicht jeder Einzel-Bump eine Suite. Renovate öffnet seine PRs
   als **Entwurf** (`draftPR`): jeder Rebase kostet nur die schnelle Prüfung (Regel 4),
   den vollen Lauf startet Joscha mit „Ready for review“. Vorlage:
   `assets/automation/renovate.json`, Details `automation.md`.
9. **Release-PR ohne Prüf-Job.** Der Release-PR (`release-please--…`) ändert nur
   CHANGELOG, Manifest und Version, release-please mergt ihn selbst. Jeder Prüf-Job trägt
   `if: ${{ !startsWith(github.head_ref, 'release-please--') }}`; übersprungene Jobs
   kosten nichts. Der Filter steht am Job, weil `on: pull_request` Kopf-Zweige nicht
   filtern kann.
10. **Tests nur für das Geänderte.** Die Tests im CI fahren nur, was von den geänderten
    Dateien abhängt, abgeleitet aus dem Import-Graphen statt aus einer gepflegten Liste:
    `vitest run --changed HEAD^1` (Vorlage). Was der
    Graph nicht sieht (Konfiguration, Lockfile, Migrationen, per Pfad gelesene Dateien,
    `.github/workflows/**`), steht in `forceRerunTriggers` der Vitest-Konfiguration und
    startet dann alle Tests. **Basis:** Checkout mit `fetch-depth: 2`, verglichen wird gegen
    `HEAD^1` (main im Merge-Commit des PRs). Vitest fragt `git diff <Basis>...HEAD` ab und
    braucht die Merge-Basis; fehlt sie (flacher Checkout), schluckt Vitest den git-Fehler und
    meldet grün ohne Tests (08.12.2026, `selectedleafs-app` #148). Deshalb läuft dieselbe
    git-Abfrage vorher allein und lässt den Schritt bei einem Fehler scheitern (Vorlage).
    Andere Test-Runner: gleichwertige Option, sonst Pfad-Auswahl im Job (Beispiel
    `first-commerce-import-engine`, Job `aenderungen`). Die ganze Suite fährt der Thread
    vor dem PR in seiner Sitzung (SKILL.md, Grundprinzip 8); dort kostet sie nichts.

Messwert (Dez. 2026, `selectedleafs-app`, 30 Tage): 221 Prüfläufe à rund 9 Minuten Tests;
78 davon auf dem Release-PR (je zwei pro Merge), 29 auf dem Renovate-PR. Regeln 8 bis 10
sind die Antwort darauf.

Kontrolle: Der monatliche Setup-Audit (`global-setup-audit`, Repo-Check) misst die Läufe je
Repo und meldet Verstöße gegen diese Regeln.
