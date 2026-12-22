---
title: worktree
audience:
  - taskfile-consumer-project
  - consumer-developer
  - consumer-ci
content_mode: reference
track: developer-docs
last_updated: 2026-12-22
source_language: en
---

# worktree

Parallele Arbeitskopien als [git worktrees](https://git-scm.com/docs/git-worktree)
erstellen und verwalten. Jedes Projekt, das diese Sammlung nutzt, erhält
denselben vorhersehbaren, wiederverwendbaren Weg, um einen isolierten Checkout
für einen Feature-Branch anzulegen, ohne den primären Checkout je von
`develop` wegzuschalten.

Siehe [Referenzen → Gemeinsamer Vertrag](../index.md#gemeinsamer-vertrag) für
die Konventionen zu `USER_WORKING_DIR`, Pin-Strategie und Override-Syntax,
die modulübergreifend gelten.

## Voraussetzungen

- `git` im `PATH`, ausgeführt innerhalb eines Repositories mit dem Remote,
  das die Variable `WORKTREE_FETCH_REMOTE` benennt (Default
  `origin`) — `<repo>` wird aus der URL dieses Remotes abgeleitet, nie aus
  dem Arbeitsverzeichnis geraten.
- Wenn das Modul als Remote-Include eingebunden ist: eine `.taskrc.yml` im
  Konsumenten-Repository, die dem Host vertraut, damit Task das Modul auch
  in einem frisch angelegten Worktree lädt. Die Datei und die Alternativen
  stehen unter [Fehlerbehebung](#fehlerbehebung).
- Optional die Umgebungsvariable `NOLTE_WORKTREE_ROOT`, um festzulegen, wo
  Worktrees landen. Sie gewinnt zur Laufzeit gegen die Variable
  `WORKTREE_ROOT_DEFAULT`; beide haben den Default `~/repos/.worktrees`.

## Layout

Jeder Worktree landet am selben vorhersehbaren Ort:

```text
${NOLTE_WORKTREE_ROOT:-~/repos/.worktrees}/<repo>/<slug>/
```

`<repo>` stammt aus der URL des Remotes, das `WORKTREE_FETCH_REMOTE` benennt
(Default `origin`; dasselbe Remote, aus dem der Basis-Ref gefetcht wird), und
`<slug>` ist ein einzelnes kebab-case-Pfadsegment (der Branch-Name ohne
Prefix, sofern nicht explizit angegeben).

## Tasks

| Task | Beschreibung |
|------|--------------|
| `worktree:add -- <branch> [slug]` | Den Base-Ref fetchen, `<branch>` daraus in einem neuen Worktree erstellen und einen `.resume/<slug>/plan.md`-Plan-Stub anlegen. |
| `worktree:remove -- <slug> [force]` | Den Worktree für `<slug>` entfernen. Der Branch bleibt erhalten. `force` übergeben, um einen Worktree mit nicht committeter oder untracked Arbeit zu verwerfen (inklusive des Plan-Stubs). |
| `worktree:list` | `git worktree list` für das aktuelle Repository ausführen. |
| `worktree:root` | Den aufgelösten Worktree-Root dieser Maschine ausgeben. |

`worktree:add` validiert den Branch-Prefix gegen
`WORKTREE_ALLOWED_PREFIXES` (die Branching-Modell-Regel): Der Pfad-Slug darf
den Prefix weglassen, der Branch selbst muss aber einen tragen. Der Branch
wird stets aus dem frisch gefetchten Base-Ref geschnitten, sodass er
unabhängig vom Zustand des lokalen Checkouts an der Remote-Spitze beginnt.
Der Base-Ref ist `<WORKTREE_FETCH_REMOTE>/<WORKTREE_FETCH_BRANCH>`, mit den
Defaults also `origin/develop`, sofern `WORKTREE_BASE_REF` keinen anderen Ref
benennt.

Der angelegte `.resume/<slug>/plan.md` ist ein Plan-before-work-Gate: vor
Beginn der eigentlichen Arbeit ausfüllen, damit eine frische, fortsetzbare
Session im Worktree die Arbeit von einem bekannten Startpunkt aufnehmen kann.
Er liegt unter `.resume/`; dieses Verzeichnis hält das Konsument-Repository
üblicherweise aus der Versionskontrolle heraus.

## Variablen

| Variable | Default | Zweck |
|----------|---------|-------|
| `WORKTREE_FETCH_REMOTE` | `origin` | Remote, das vor dem Erstellen des Worktrees gefetcht wird; `<repo>` wird aus seiner URL abgeleitet. |
| `WORKTREE_FETCH_BRANCH` | `develop` | Branch, der vor dem Erstellen des Worktrees gefetcht wird. |
| `WORKTREE_BASE_REF` | leer | Ref, aus dem neue Branches geschnitten werden. Leer bedeutet `<WORKTREE_FETCH_REMOTE>/<WORKTREE_FETCH_BRANCH>`, mit den Defaults also `origin/develop`. |
| `WORKTREE_ALLOWED_PREFIXES` | `feat fix chore docs exp` | Leerzeichengetrennte Branch-Prefixes, die `add` akzeptiert. |
| `WORKTREE_ROOT_DEFAULT` | `~/repos/.worktrees` | Fallback-Root, wenn `NOLTE_WORKTREE_ROOT` nicht gesetzt ist. |

Ein Wert im `vars:`-Block des `includes:`-Eintrags überschreibt jeden dieser
Defaults, wie das folgende Beispiel zeigt. Dabei gilt:

- **Der Base-Ref folgt den Fetch-Einstellungen.** Wer nur
  `WORKTREE_FETCH_REMOTE: upstream` setzt, fetcht `upstream/develop` und
  schneidet den Branch daraus. `WORKTREE_BASE_REF` nur setzen, um aus einem
  anderen als dem gefetchten Ref zu schneiden. Ein expliziter Wert gewinnt
  immer; das Modul prüft nicht, ob er zum gefetchten Branch passt.
- **Exportierte Umgebungsvariablen erreichen die Defaults.** Eine
  gleichnamige Variable in der aufrufenden Umgebung, etwa ein exportiertes
  `WORKTREE_FETCH_BRANCH`, ersetzt den Default ebenfalls. Ein am
  `includes:`-Eintrag übergebener Wert gewinnt gegen die Umgebung. Die Tasks
  lesen jeden Wert als reine Daten: Shell-Syntax in einem Wert, etwa `$(…)`
  oder Backticks, wird nicht ausgewertet. `WORKTREE_ROOT_DEFAULT` expandiert
  ein führendes `~` und sonst nichts.
- **Overrides am `includes:`-Eintrag setzen.** Eine gleichnamige Variable im
  Root-`vars:`-Block des Konsumenten-Taskfiles erreicht das Modul nicht.

## Beispiel

```yaml
version: '3'

vars:
  TASK_COLLECTION_BASE: https://raw.githubusercontent.com/nolte/taskfiles/main/src

includes:
  worktree:
    taskfile: "{{.TASK_COLLECTION_BASE}}/taskfile-include-worktree.yaml"
    vars:
      WORKTREE_FETCH_BRANCH: "main"
      WORKTREE_ALLOWED_PREFIXES: "feat fix chore"
```

Mit diesen Werten fetcht `worktree:add` `origin main`, schneidet den Branch
aus `origin/main` und akzeptiert nur die drei gelisteten Prefixes.

Der `includes:`-Key ist der Task-Namespace, und der Konsument wählt ihn frei.
Wenn „worktree" nicht die gewünschte Bezeichnung ist, lässt sich dasselbe
Modul unter einem anderen Key mounten — etwa `workingcopy` — und jeder Task
antwortet dann unter diesem Prefix, bei identischem Verhalten:

```yaml
includes:
  workingcopy: "{{.TASK_COLLECTION_BASE}}/taskfile-include-worktree.yaml"
```

```bash
task workingcopy:add -- feat/parser-fix
task workingcopy:remove -- parser-fix
```

Anschließend aus dem Arbeitsverzeichnis des Konsumenten:

```bash
# Worktree für einen Feature-Branch aus dem Base-Ref erstellen.
task worktree:add -- feat/parser-fix

# Expliziten kurzen Slug als Verzeichnisnamen übergeben.
task worktree:add -- chore/ci-tidy ci

# Inspizieren und aufräumen.
task worktree:list
task worktree:remove -- ci
```

## Fehlerbehebung

- **`worktree:add` lehnt den Branch ab.** Der Branch muss einen der Prefixes
  aus `WORKTREE_ALLOWED_PREFIXES` tragen (Default `feat fix chore docs exp`).
  Der Slug darf den Prefix weglassen, der Branch nicht. Die Fehlermeldung
  nennt die Ursache:
    - `has no prefix` — der Branch hat überhaupt kein `<prefix>/`-Segment
      (etwa `parser-fix` oder ein nacktes `feat`). Den vollen Namen angeben,
      etwa `feat/parser-fix`.
    - `lacks an allowed prefix` — der Branch hat einen Prefix, der aber nicht
      exakt einem der gelisteten Prefixes entspricht (etwa `wip/parser-fix`
      oder `fix chore/parser-fix`). Einen der gelisteten Prefixes verwenden
      oder eine eigene Liste als `WORKTREE_ALLOWED_PREFIXES` am
      `includes:`-Eintrag übergeben (siehe [Variablen](#variablen)). Die
      Meldung gibt die wirksame Liste aus.
    - `has an empty name after` — der Branch ist ein nackter Prefix mit
      abschließendem Schrägstrich (etwa `feat/`). Den Namen nach dem
      Schrägstrich ergänzen.
    - `must not contain whitespace` — der gequotete Branch-Name enthält ein
      Leerzeichen oder einen Tab (etwa `"feat/parser fix"`). Die Wörter mit
      einem Bindestrich verbinden, etwa `feat/parser-fix`.
    - `is not a valid git branch name` — der Name verletzt die
      Ref-Namensregeln von git (`git check-ref-format`), etwa `feat/x~1`,
      `feat/x.lock`, `feat/x:y`, `feat/a..b` oder ein abschließender
      Schrägstrich wie in `feat/x/`. `add` bricht vor dem Fetch ab. Die
      unzulässigen Zeichen entfernen, etwa `feat/x-1`.
- **`✖ Slug '<slug>' must be a single kebab-case path segment.`** Der Slug
  benennt genau ein Verzeichnis unter `<root>/<repo>/`. `add` und `remove`
  lehnen daher einen Slug mit `/` oder `..`, mit führendem `.` oder `-` sowie
  das nackte `.` ab (das `<root>/<repo>` selbst zum Worktree machen würde).
  Einen einfachen Namen übergeben, etwa `parser-fix`.
- **`✖ Not inside a git repository: <dir>`.** `add` und `remove` leiten
  `<repo>` aus dem aktuellen Checkout ab und brechen daher vor jedem Fetch
  und jedem Schreibzugriff ab, wenn das Arbeitsverzeichnis zu keinem
  Repository gehört. In einen Clone des Repositorys wechseln und erneut
  ausführen.
- **`worktree:remove` scheitert ohne `force`.** `git worktree remove`
  weigert sich, einen Worktree mit nicht committeten oder untracked Dateien
  zu entfernen — und der angelegte `.resume/<slug>/plan.md` zählt als
  untracked, sofern das Konsument-Repository `.resume/` nicht gitignored. Mit
  `task worktree:remove -- <slug> force` erneut ausführen, um ihn zu
  verwerfen, oder die Arbeit zuvor committen bzw. verschieben.
- **Der Worktree landete am falschen Ort.** Der Root ist
  `NOLTE_WORKTREE_ROOT`, falls gesetzt, sonst `WORKTREE_ROOT_DEFAULT`. Mit
  `task worktree:root` den aufgelösten Wert der aktuellen Maschine anzeigen.
- **`task: Taskfile "<url>" not trusted by user` in einem neuen Worktree.**
  Diese Meldung gibt Task selbst aus, während es das Konsumenten-Taskfile
  lädt, also bevor ein Task dieses Moduls läuft; das Modul kann sie weder
  melden noch beheben. Task speichert die Antwort auf seine
  Vertrauensabfrage pro Verzeichnis, im dortigen Ordner `.task/`. Ein von
  `add` gerade angelegter Worktree ist ein neues Verzeichnis und erbt keine
  Antwort, deshalb bricht dort jeder `task`-Aufruf ab, wenn kein Terminal
  zum Bestätigen angeschlossen ist. Eine `.taskrc.yml` neben dem
  Konsumenten-Taskfile committen; jeder Worktree checkt sie dann mit dem
  Branch aus:

    ```yaml
    remote:
      trusted-hosts:
        - raw.githubusercontent.com
    ```

    Für eine Shell `TASK_REMOTE_TRUSTED_HOSTS=raw.githubusercontent.com`
    exportieren, für einen einzelnen Aufruf
    `--trusted-hosts raw.githubusercontent.com` übergeben. Ein einmaliges
    `task --yes <task>` im Worktree bestätigt die Abfrage für dieses
    Verzeichnis. Eine Variable namens `TASK_TRUSTED_HOSTS` liest Task nicht.
    Gemessen mit go-task 3.52.0 und 3.55.0.
- **`✖ No remote '<name>' to derive <repo> from (WORKTREE_FETCH_REMOTE).`**
  `add` und `remove` leiten `<repo>` aus dem Remote ab, das
  `WORKTREE_FETCH_REMOTE` benennt (Default `origin`), und brechen vor jedem
  Fetch und jedem Schreibzugriff ab, wenn das Repository es nicht hat. Die
  Meldung listet die vorhandenen Remotes. Das fehlende Remote hinzufügen
  (`git remote add <name> <url>`), innerhalb eines Clones ausführen, der es
  bereits hat, oder eines der vorhandenen Remotes benennen, indem
  `WORKTREE_FETCH_REMOTE` am `includes:`-Eintrag übergeben wird (siehe
  [Variablen](#variablen)). Der Base-Ref folgt diesem Remote, eine zweite
  Variable ist dafür nicht nötig.
- **`✖ Cannot derive <repo> from URL '<url>' of remote '<name>'.`**
  `<repo>` ist das letzte Segment der Remote-URL: abschließende `/` werden
  entfernt, genommen wird der Teil nach dem letzten `/` oder `:`, ohne
  `.git`-Suffix — `git@host:org/repo.git`, `git@host:repo.git` und
  `https://host/repo/` ergeben also alle `repo`. Bleibt kein brauchbarer
  Name übrig (etwa bei der Remote-URL `.`), brechen `add` und `remove` vor
  jedem Fetch und jedem Schreibzugriff ab. Das Remote auf eine URL setzen,
  die das Repository benennt (`git remote set-url`).
