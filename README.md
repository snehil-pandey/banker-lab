# OS Deadlock & Banker's Algorithm Laboratory

An interactive page for learning how an operating system avoids and detects deadlock. You set up processes and resources, press Play, and watch Banker's Algorithm work through them one step at a time, with a plain-language explanation of every step.

I wanted something where I could change a number in the Allocation matrix and immediately see why the system flipped from safe to unsafe, instead of only reading worked examples in a textbook.

## Run it

Try it live at **https://snehil-pandey.github.io/banker-lab/**, or open `index.html` in any modern browser. That's it.

- No install, no build step, no internet connection needed.
- The two things it depends on (the GSAP animation library and the Inter and IBM Plex Mono fonts) are saved inside `vendor/`. Nothing is loaded from a CDN, so the tool can't break because a remote file moved or changed.
- If your browser is strict about local files, you can also run `python3 -m http.server` in this folder and open `http://localhost:8000`.

## What it can do

- **Banker's Safety** – checks whether the system is in a safe state and builds the safe sequence step by step.
- **Resource Request** – pick a process and a request vector; the tool tests whether granting it keeps the system safe, and rolls it back if not.
- **Deadlock Detection** – uses the actual outstanding requests (not worst-case Max) to find processes that are really stuck.
- **Conditions & Recovery** – shows which of the four necessary conditions for deadlock hold, how to prevent each one, and lets you try recovery (terminate a process, or preempt resources).
- A live **resource allocation graph** you can drag, zoom and pan.
- A **tutor panel** that explains what is happening, why, and shows the exact vector comparison being made.
- Five ready-made examples (A to E), an input **wizard** for your own data, and a built-in **test suite** (the "Tests" button).

## Folder layout

```
index.html              page structure and the JavaScript (inline, at the bottom)
css/
  styles.css            all styling: colours, layout, components, mobile rules
  fonts.css             @font-face rules pointing at the local font files
vendor/
  gsap/gsap.min.js      GSAP 3.12.5 (animations)
  fonts/                Inter and IBM Plex Mono (.woff2) with their licences
docs/
  USER_GUIDE.md         how to use every control
  LEARNING_GUIDE.md     the theory, worked examples and exercises
  ARCHITECTURE.md       how the code is organised, and how to change it
  VENDORED_LIBRARIES.md what is bundled, why, and how to update it
CHANGELOG.md            what changed from the original single file
```

## Where to start

1. New to the topic: read [docs/LEARNING_GUIDE.md](docs/LEARNING_GUIDE.md), then load Example A in the tool and press Play.
2. Just want to use it: [docs/USER_GUIDE.md](docs/USER_GUIDE.md).
3. Want to change the code: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Limits

- Up to 8 processes and 6 resource types.
- Each resource type can have 1 to 15 instances.
- The tool teaches the algorithms; it isn't a real scheduler or a model of a real kernel.

## Licences

The tool's own code is mine. Bundled third-party files keep their own licences: GSAP uses GreenSock's standard "no charge" licence (see `docs/VENDORED_LIBRARIES.md`), and the fonts are under the SIL Open Font License (licence files are in `vendor/fonts/`).
