# Architecture

How the code is put together, so you can find things and change them safely.

## Files

| File | Lines (approx.) | Contains |
|------|-----------------|----------|
| `index.html` | 3,200 | The page markup (lines 1 to 337) and one inline `<script>` (line 338 to the end) with all the logic. |
| `css/styles.css` | 940 | Every style rule. |
| `css/fonts.css` | 50 | `@font-face` rules for Inter and IBM Plex Mono, pointing at `../vendor/fonts/`. |
| `vendor/gsap/gsap.min.js` | – | GSAP 3.12.5, loaded by a plain `<script src>` tag before the app script. |

I kept the JavaScript inside `index.html` on purpose: the split I wanted was HTML and CSS. The code is already divided into clearly labelled modules (below), so moving it to a separate `app.js` later is a copy-and-paste job: cut everything between `<script>` and `</script>`, save it as `js/app.js`, and replace the block with `<script src="js/app.js"></script>`.

Scripts are loaded in this order, and the order matters: `gsap.min.js` (in `<head>`), then the inline app script at the end of `<body>`. The app starts on `DOMContentLoaded`.

## CSS layout

Styles are written in this order:

1. `:root` design tokens (colours, fonts, radii, header height). Change the look here first.
2. Base rules (`*`, `html, body`).
3. Layout: `.app-shell`, `.top-header`, `.workspace` and the three `.panel`s.
4. Components: buttons, badges, matrix tables, vector chips, graph edges and nodes, tutor card, modals.
5. `@media (min-width: 1220px)` for the wide desktop layout and `@media (max-width: 899px)` for the phone layout with the bottom tab bar.

Colours have meaning and are reused everywhere: emerald = safe/available, sky blue = allocated, amber = request/checking, rose = rejected/deadlock, violet = extra accent.

## JavaScript modules

Everything lives in the inline script, in eight labelled sections (search for `MODULE n`).

| # | Class / object | Job |
|---|----------------|-----|
| 1 | `BankerEngine` | Pure maths. No DOM access. Validates input and derives `Need` and `Available` (`validateAndDerive`), and produces step lists: `generateSafetyTrace`, `generateRequestTrace`, `generateDetectionTrace`, plus `analyzeConditions` for the four conditions. |
| 2 | `PRESETS` | The five example systems A to E as plain objects. |
| 3 | `GraphLayoutOptimizer` | Works out node positions with the fewest crossing lines (brute force for small graphs, barycentre sorting for larger ones; ring and bipartite layouts). |
| 4 | `SimulationController` | Holds the list of steps, the current index, and play/pause/next/previous/jump/speed. Calls back whenever the step changes. |
| 5 | `GSAPAnimator` | Small GSAP animations for each step (pulse on the active process, bounce on free dots, flash on rejected edges). Skips itself if the user prefers reduced motion or GSAP is missing. |
| 6 | `RAGRenderer` | Draws the resource allocation graph as SVG, and handles drag, pan and zoom. |
| 7 | `TestSuite` | Nine checks against the engine and layout, run from the Tests button. |
| 8 | `DeadlockLabApp` | Wires everything to the buttons and inputs, keeps the current system `state`, and re-renders the panels. |

### The key idea: a trace is a list of steps

The engine never touches the screen. Each `generate…Trace` function returns an object with a `steps` array, and each step is a plain object describing one moment, for example:

```
{ type, title, what, why, comparison, result, next,
  work, finish, available, allocation, need, requests,
  activeProcess, blockedProcesses, deadlockedProcesses,
  safeSequence, edgeHighlights }
```

`SimulationController` walks through the array; `DeadlockLabApp.onSimulationStep` fills the tutor panel from the text fields and passes the step to `RAGRenderer.render` to draw it. Because steps are just data, going back, jumping and "skip to end" are trivial, and the engine can be tested without a browser.

### Data flow

```
user edits a matrix / picks a mode
        |
DeadlockLabApp.state  --->  BankerEngine.validateAndDerive
        |                         |
        |                    (valid?) -- no --> red error box, no steps
        v
BankerEngine.generate...Trace(state)  --->  steps[]
        |
SimulationController (current step)
        |
onSimulationStep --> tutor panel, Work/Finish pills, history list,
                     RAGRenderer.render, GSAPAnimator.animateStep
```

### The system state object

```
{
  processes:  [{ name: 'P0' }, ...],
  resources:  [{ name: 'R0', total: 10 }, ...],
  allocation: [[...m numbers] for each process],
  max:        [[...m numbers] for each process],
  pendingRequests: [[...m numbers] for each process]   // used by Detection
}
```

`Need` and `Available` are never stored; they are always recomputed from the above.

## Common changes

| I want to... | Do this |
|--------------|---------|
| Add an example | Add an entry to `PRESETS`, add an `<option>` to `#preset-selector` in the HTML. Check it with the Tests button or a new test. |
| Change colours or fonts | Edit the tokens in `:root` at the top of `css/styles.css`. |
| Change the text of an explanation | Search for the sentence in `BankerEngine`; each step's text is written there. |
| Raise the process or resource limits | `addProcess` / `addResource` in `DeadlockLabApp`, the Wizard limits in `renderWizard` / `handleWizardNext`, and the layout code (brute-force layout is only used while both counts are 5 or fewer). |
| Add a test | Add an object with `name` and `fn` (throw an `Error` on failure) to the list in `TestSuite.runAll`. |

## Testing

- In the browser: **Tests** button, expect `9 / 9 PASSED`.
- Outside the browser, I checked the page headlessly with jsdom: boot the page, run `TestSuite.runAll()`, then load every example in every mode and jump to the last step, looking for exceptions. All 20 combinations ran without errors.

## Things to know

- All user-facing text is inserted with template strings into `innerHTML`. That is fine here because every value comes from the user's own numbers and process names on their own machine. If you ever share state between people (URLs, saved files), escape process names first.
- Process names are limited to 5 characters in the input.
- The graph is drawn in a fixed 900 × 620 coordinate space and scaled to fit; dragging is clamped inside it.
