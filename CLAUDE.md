# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this project is

**Objectif BAC D** is a single-page web app that helps one student —
**FOFANA ASSITA ALEXANDRA**, in Terminale D (Cote d'Ivoire), preparing for the
2026 baccalaureate — revise, practice, and run timed mock exams across her seven
subjects.

The UI is entirely in **French** (the app interface, content, and all subject
data). Keep this in mind when adding or editing copy: match the existing French
wording and tone. Note that the source text deliberately avoids accented
characters (e.g. "Mathematiques", "matiere", "epreuve") — follow that same
convention so the data stays visually consistent.

## Tech stack

- **Plain, dependency-free front end**: vanilla HTML, CSS, and JavaScript (ES2020+).
- **No build step, no package manager, no framework, no bundler.** There is no
  `package.json`, no `node_modules`, no transpilation. The files served are the
  files written.
- **State persistence** uses the browser `localStorage` API only — there is no
  backend, server, database, or network call anywhere in the app.

## File structure

The entire app is four files at the repository root:

| File         | Role |
|--------------|------|
| `index.html` | Page shell and static layout (header, hero, workspace, tab buttons, empty panel containers). Loads `styles.css` and `app.js`. |
| `styles.css` | All styling. Uses CSS custom properties (`:root` design tokens), CSS grid layouts, responsive `@media` breakpoints at 1100px and 700px, and a dedicated `@media print` block for printable revision sheets. |
| `app.js`     | All data and behavior. Holds the `subjects` data array, app `state`, render functions, and a single delegated click handler. |
| `README.md`  | Minimal (title only). |

## How `app.js` is organized

Read in this order to understand it:

1. **`studentName`** — the student's name, reused as a label across panels.
2. **`subjects`** — the heart of the app: an array of 7 subject objects. This is
   the content/data layer. Each subject has the shape:
   ```js
   {
     id: "math",                 // stable key used in state + localStorage
     name: "Mathematiques",      // display name (French)
     priority: "Tres prioritaire", // revision-priority label shown on the card
     course:    [ { title, key, content, method: [...] }, ... ],
     exercises: [ { title, points, statement, correction }, ... ],
     exam:      { duration /* minutes */, sections: [ "..." , ... ] }
   }
   ```
   The 7 subject `id`s are: `math`, `pc`, `svt`, `philo`, `fr`, `en`, `hg`.
3. **`state`** — current `subjectId`, `activeTab`, `score`, `completed`, plus the
   live exam timer (`timerId`, `remaining`). Persisted fields are hydrated from
   `localStorage` on load.
4. **Helpers** — `$`/`$$` (querySelector wrappers), `currentSubject()`,
   `save()` (writes state to `localStorage` and updates the hero counters),
   `markDone(points)`, `formatTime(seconds)`.
5. **Render functions** — `renderSubjects`, `renderTabs`, `renderCourse`,
   `renderPractice`, `renderExam`, and the top-level `render()` that calls them
   all. Rendering is done by setting `innerHTML` from template literals; there is
   no virtual DOM or reactive framework.
6. **`startTimer()`** — drives the mock-exam countdown via `setInterval`.
7. **Event handling** — one delegated `document` click listener dispatches on
   `data-*` attributes (`data-subject`, `data-tab`, `data-complete`, `data-print`)
   and element ids (`startExam`, `stopExam`); plus a `change` listener on the
   subject `<select>`. `render()` is called once at the bottom to boot the app.

## The three work modes (tabs)

Each subject is studied through three panels, switched by the tabs:

- **Cours** (`course`) — lessons with a "to remember" key point and a method
  pill-row.
- **Exercices** (`practice`) — exercises with a statement, blank answer lines,
  and a `<details>`-hidden correction (intentionally hidden until the student
  has attempted it).
- **Epreuve realiste** (`exam`) — a timed mock paper with a countdown timer,
  sections, and a free-text notes area.

Completing a mode awards points via `data-complete` (Cours = 5, Exercices = 10,
Epreuve = 20) and increments the "activites terminees" counter.

## localStorage keys

State survives reloads under these keys (all prefixed `assita-`):
`assita-subject`, `assita-tab`, `assita-score`, `assita-completed`. If you change
the data shape, consider that returning users may have stale values stored.

## Conventions to follow

- **Keep it dependency-free.** Do not introduce build tooling, npm packages, or
  frameworks unless the user explicitly asks. The zero-build simplicity is a
  feature.
- **Data vs. presentation.** To add/edit study content, change the `subjects`
  array in `app.js` — nothing else. To add a whole new subject, append a new
  object with a unique `id` and the full `course`/`exercises`/`exam` shape; the
  subject `<select>` and grid render automatically from the array.
- **Rendering style.** New UI is built with template-literal `innerHTML` inside a
  `render*` function, matching the existing pattern. Wire interactions through the
  existing delegated click handler using `data-*` attributes rather than adding
  per-element listeners.
- **Styling.** Reuse the existing CSS custom properties (`--blue`, `--ink`,
  `--muted`, etc.) and existing class names (`.content-card`, `.panel-layout`,
  `.pill`, `.actions`, `.primary`/`.secondary`/`.success`). Preserve the
  `@media print` rules — printing clean revision sheets is an intended use.
- **Language.** All user-facing strings are French and avoid accents; stay
  consistent.

## Running and testing

There is no test suite and no server requirement. To run the app, open
`index.html` directly in a browser, or serve the folder statically, e.g.:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

Verify changes manually in the browser: switch subjects, switch tabs, start/stop
the exam timer, mark activities done (check the hero counters and that they
persist across reload), and test the print layout. There is no linter or
formatter configured.

## Git workflow

- Active development branch for this work: `claude/claude-md-docs-8kwdpw`.
- The default branch is `main`.
- Make focused commits with clear messages; do not open a pull request unless the
  user explicitly asks.
