# AGENTS.md — working notes for AI sessions on SpektraLab

The macOS desktop product built on the **spektrafilm** engine. Extracted from
the `spektrafilm` fork into its own repository on 2026-09-11; current as of
1.1.1 + main, 2026-09-26. This file records conventions and, more importantly,
the traps that cost real debugging time.

**Read first:** `ARCHITECTURE.md` §0 (the map), §7 (the app, including §7.7
*surfaces that show the frame* and §7.8 *export*), then the traps below —
trap 26 before trusting any green run, trap 33 before trusting any green
surface.

---

## What this repo is, in one screen

> 不要为了修 rendering problem 去污染 material model。
>
> **Do not pollute the material model to fix a rendering problem.** A film or
> paper profile describes measured capability, not a control surface. Scene
> placement belongs before the film, output headroom belongs after the print,
> and the final look belongs in Layer 2. Fix the stage that owns the decision;
> never rewrite a measured response to hide a limitation in another stage.

**One binary.** The macOS app under `modern_UI/` has a C++ render engine
(`engine/`) compiled into it and reached through a hand-written `extern "C"`
surface; it renders into an `MTLTexture` the canvas draws. There is no Python
in this repository — no `src/`, no `.venv`, no subprocess, at build time or at
run time. `ARCHITECTURE.md` §0 is the map and §8 is the engine. RFC-014 §8 is
the after-the-fact record: what parity measures, why each bar is where it is,
and the bugs already found.

**Half of this product is an interface, and it now has a picture.**
`screenshots/` is the app as it renders — the editor window, the before/after
split, grain at 1:1 — captured from the *running app*, not from the snapshot
harness. Look at it before changing anything on the canvas or the rails.
`ARCHITECTURE.md` §7 says what each row of each rail costs (four different
things on the left rail alone), `modern_UI/Spektrafilm/README.md` is the
detail, and `modern_UI/reference_layout/Main/` is the drawing the layout is
measured against. A capture earns its place by settling arguments: this one is
what caught §7.3 still describing a tier ladder five days after the ladder was
deleted — a `full` badge at a 33 % fit is a thing a document cannot talk its
way out of.

**The Python reference is not here, and two things need it.** The upstream
fork's `src/` package is the oracle `engine/tests/parity_*.py` compare against,
and the only thing that can re-bake `engine/resources/`. Both take it as an
explicit `PYTHONPATH` — see README, "Parity harnesses" and "Rebaking the engine
resources". Nothing else in this repository does. `engine/resources/` is
tracked precisely so that building the app never needs it.

**There is no CPU fallback and no Python at run time.** If something is slow,
it is not "falling back" — there is nothing to fall back to. A 45 MP full
render is 0.87 s; a number near the old numba figures means something else is
wrong, and three such causes are already recorded (trap 18).

**The frontend/backend split is historical.** `CONTRACT-frontend-backend.md` §4
divided this work between two concurrent sessions — frontend on `modern_UI/**`,
backend on `src/**`, `tests/**`, `scripts/**`, `rfc/**`. The backend half of
that split belonged to the Python engine, which stayed behind in the fork. What
came across is one product with one owner, so §4 no longer routes anything.
The contract is still worth reading for **§1, the wire**, which has not changed.
`AGENTS.md`, `ARCHITECTURE.md`, `API-SPEC-*` and `CONTRACT-*` are **kept, and
owned by whoever changes what they describe** (owner's decision, 2026-10-03;
the "say so before editing" rule was the split's and is gone). In particular
`API-SPEC-callable-render-service.md` is the live wire contract — cited by
`params.cpp`, `engine.cpp`, `parity_schema.py`, `Params.swift` and the tests —
so **a wire change edits its section in the same commit**.

**`native/` is gone.** It was the stdio proxy host, from before the engine
existed and superseded by it (RFC-014 §6 step 6). It was deliberately not
carried across, and nothing references it.

**The whole method surface is ported** as of 2026-09-10. `export`,
`export_di` and `preview_stock_lut` were the last three refused by name; they
are now `spk_reprint` at the full tier, `spk_export_di` +
`spk_print_lut_table`, and `spk_preview_stock_lut`. **The engine gained no
file writer**: it returns pixels and the baked table, and `Exporter.swift`
writes the TIFF, the `.cube` and the print preview through ImageIO. See
`ARCHITECTURE.md` §8.8 for where the boundary falls and why.

**The engine's data comes from the app bundle**, not from a checkout above it.
See trap 14.

---

## Environment

**No virtualenv, and no Python, for anything this repository builds.** Xcode
26.6, macOS 15+, Apple silicon:

```bash
engine/build.sh bundle       # C++ engine + MSL kernels + sync baked resources
xcodebuild -project modern_UI/Spektrafilm/Spektrafilm.xcodeproj \
           -scheme Spektrafilm -derivedDataPath build/DerivedData build
```

A `python3` is used only by the `Tools/*.py` generators (`gen-project.py`,
`gen-catalog.py`), which are standard-library-only.

**The Python reference lives in the fork**, at
`~/Documents/Summer 2026/spektrafilm`. The parity harnesses and
`engine/tools/bake_resources.py` reach it through `PYTHONPATH=<fork>/src` and
that fork's `.venv` — see README. That fork's Environment notes (its venv, its
two checkouts, `-W ignore`) apply to work done *there*, not here.

**Trap 14 no longer bites here.** It was about a venv's editable install
pinning `spektrafilm` to whichever checkout created it, so that two checkouts
silently ran each other's code. There is no venv in this repository to be
confused; if you are chasing that class of bug you are in the reference
checkout, not this one.

---

## Fixed experimental setup

Do not change these without a reason; every recorded number assumes them.

| | |
|---|---|
| film profile | `kodak_portra_400` |
| print profile | `kodak_portra_endura` |
| smoke image | `tests/Test_image/_smoke_1mp.tif` (1 MP, for fast iteration) |
| 45 MP frame | `tests/Test_image/Nikon Z7ii/_DSC2439.NEF` (5504×8256) |
| device precision | float32 on macOS (see Traps) |
| grain sampler | `exact` (RFC-002); `--sampler scipy` for the old stream |
| working precision | `float32` (the default since RFC-006; `float64` is the validation baseline) |

The engine's parity harnesses are `engine/tests/parity_*.py`, driven against
the upstream Python oracle through `PYTHONPATH` (README, "Parity harnesses").
Use the **1 MP** frame for them: parity is a correctness question, and a check
you can afford on every change beats one you run at the end.

The Python-era measurement kit (`scripts/gpu_native/`, `compare.py`,
`tests/baseline/`) lives in the fork, not here, and `tests/baseline/` is gone
for good — **do not restore it**. Numbers in this file measured against it
stay as history; they cannot be reproduced as written.

Whole-app timings come from the app's own instrument (`Session.LoadClock`,
`SPEKTRAFILM_CANVAS_LOG=1`, "The app" below): it measures what the user
experiences rather than what a script measures.

---

## Building and testing

### The engine

```bash
engine/build.sh all          # metallib + static lib + dylib + test drivers + bundle
engine/build.sh metallib     # just the kernels (after editing a .metal)
engine/build.sh bundle       # sync resources into the app's Resources/engine
engine/build.sh dylib        # what the ctypes parity harnesses load
```

`engine/resources/` is **tracked here** (15 MB of baked output), so a fresh
clone can build without baking anything. Re-baking needs the Python reference
tree and is rare — see README, "Rebaking the engine resources".

**Run the parity harnesses before believing any engine change.** They take
under a minute together and each one catches a different class of mistake.

⚠️ **The `parity_*.py` commands below run from a checkout that has the Python
reference** — the fork, not this repository — with `REF` set to that checkout's
root. They drive this repository's dylib through ctypes, so they must also be
pointed at *this* `engine/`; the simplest form is to run them from here with
`PYTHONPATH` naming the fork's `src`. The two that are pure C++ run here.

```bash
export REF=~/Documents/Summer\ 2026/spektrafilm          # the Python reference
export PYTHONPATH="$REF/src:engine/tests"
"$REF/.venv/bin/python" engine/tests/parity_setup.py     # constants
"$REF/.venv/bin/python" engine/tests/parity_schema.py    # the wire
"$REF/.venv/bin/python" engine/tests/parity_render.py    # the picture
"$REF/.venv/bin/python" engine/tests/parity_session.py   # every field, live
"$REF/.venv/bin/python" engine/tests/parity_grain.py     # distributions
"$REF/.venv/bin/python" engine/tests/parity_lut.py       # the print tables, bit-exact
# and these two need nothing but this repository:
engine/build/gpu_smoke engine/resources/spektrafilm.metallib   # the boundary
engine/tests/check_math_guard.sh                               # that the guard fires
```

`parity_render.py --size 180` uses a small synthetic frame and runs in
seconds; with no `--size` it uses the 1 MP frame RFC-014 §3 prescribes.
`ARCHITECTURE.md` §8.6 says what each holds and why the bars are where they
are. There are **six** now; `parity_lut.py` is the newest and holds the print
tables bit-exact, plus the LUT apply and the DI normalisation at
`parity_render`'s bars.

To run a harness against the resources **inside a built `.app`** rather than
the checkout's — the only way to check that what shipped is what was tested,
since `engine/build.sh bundle` is an rsync that leaves a *stale* bundle rather
than an empty one when it does not run:

```bash
SPEKTRAFILM_ENGINE_RESOURCES=/path/to/SpektraLab.app/Contents/Resources/Resources/engine \
    PYTHONPATH="$REF/src" "$REF/.venv/bin/python" engine/tests/parity_lut.py
```

### The app

```bash
cd modern_UI/Spektrafilm
python3 Tools/gen-project.py        # REGENERATE after adding/removing any source file
xcodebuild -project Spektrafilm.xcodeproj -scheme Spektrafilm \
    -configuration Debug -derivedDataPath build/DerivedData build
xcodebuild -project Spektrafilm.xcodeproj -scheme SpektrafilmTests \
    -configuration Debug -derivedDataPath build/DerivedData test   # full suite; ~430 tests, ~420 s with fixtures
```

**Test gates.** Do not run the full `SpektrafilmTests` target after every small
commit. Use the smallest gate that can catch the change, and widen only at a
real integration boundary:

- While implementing, build the affected target and run only the test classes
  or cases that cover the change (`-only-testing:SpektrafilmTests/...`). A new
  regression test should be shown red on the old or deliberately broken
  behavior before it is shown green.
- After a coherent group of commits, or before merging/pushing a branch, run
  the full `SpektrafilmTests` target once. A real run with fixtures is ~420 s (it was ~390 at 277 tests);
  anything under a minute means the fixture-dependent cases were skipped
  (trap 26), not that the suite became fast.
- Run the engine parity harnesses only when engine inputs, kernels, resources,
  or the render boundary changed. Do not pay for them on a UI-only commit.
- A commit records the narrow gate that ran. The full gate belongs to the
  integration boundary, not to every worker handoff.

Two more scripts the app target depends on, both idempotent:

```bash
Tools/bundle-licenses.sh          # the GPL / CC BY-SA / Apache texts into Resources/Licenses
Tools/check-bundle-resources.sh   # the app's own pre-build phase, runnable alone
Tools/package.sh [--dry-run]      # archive -> export -> DMG -> notarise -> spctl
```

`check-bundle-resources.sh` fails the build when either the engine's baked
resources or the licence texts are missing. The licences are **not optional
decoration**: the bundle carries CC BY-SA profiles and GPL binaries, and
`LicensingTests` asserts the texts are present *and readable through the same
accessor the About panel uses*.

`project.pbxproj` is **generated from the filesystem** by `Tools/gen-project.py`
(ids are sha1s of the file's path *relative to the project*, so two checkouts
of the same tree generate the same bytes). The "relative" is load-bearing and
was not always true: the ids used to hash the absolute path, so a git worktree
and the main checkout produced files identical in every byte except all 1,400
ids, and any merge between them conflicted over a change neither side had
made. It also lists the engine's C++
translation units, so **a new `engine/src/**/*.cpp` needs the generator too** —
without it the file simply is not compiled, and the failure is a link error
about a missing symbol rather than anything pointing at the file. A new
`.swift` that is not in the project fails with `cannot find X in scope`, which
reads like a missing import.

The test target is standalone (no TEST_HOST) and compiles the app's sources
plus the engine's. `EngineClientTests` covers the C ABI boundary from Swift;
`ParamsTests.testWireNamesMatchTheServiceSchema` still pins the field names
against `service/schema.py`, which is what catches a rename before it becomes
a runtime rejection.

**A stale test binary reports a stale result.** `xcodebuild test` piped
straight into `grep` can report a failure from the previous build; if a
failure looks impossible, run it once more before investigating it.

Capturing the interface:

```bash
Tools/snapshot.sh [image.NEF]        # offscreen, three window sizes
Tools/capture-live.sh [image.NEF]    # the REAL window, via the window server
SPEKTRAFILM_CANVAS_LOG=1 …           # one line per draw, plus the open-path timings
```

`snapshot.sh` renders through `cacheDisplay`, which **cannot see a
`CAMetalLayer`** and substitutes an offscreen render of the canvas. That blind
spot hid a drawable pixel format `CAMetalLayer` rejects (the app crashed on
launch) and a redraw that never reached the view (blank canvas, correct
numbers). `capture-live.sh` is the only capture that proves the canvas draws,
and it needs a live GUI session — if `CGWindowListCopyWindowInfo` reports
almost no on-screen windows, the failure is environmental, not a regression.

**An in-process test is a third harness with a third blind spot: it cannot see
a stall.** Measured 2026-09-12 — a collapse animation that takes 113 ms of dead
time in the real window finishes in 174–181 ms inside the test process, because
there is no display link and therefore nothing to starve. Pass counts, layout
passes, travel and CPU time are what an in-process harness measures honestly;
"does it stutter for the user" is not, and needs the real window. The reverse
also holds and is easier to forget: a starved main thread shows up in the *log*
as a gap in the draw lines, so `SPEKTRAFILM_CANVAS_LOG=1` through a real
gesture is the cheap way to tell "the layout pass is expensive" from "the
layout pass asked the canvas to do more" — a burst with no draws in it is the
first, a burst with draws still ticking is the second.

The app's own timing instrument, which you should not delete:

```
$ SPEKTRAFILM_CANVAS_LOG=1 …/Spektrafilm --snapshot 1600x900 /tmp/o.png \
      --open "tests/Test_image/A7m3/DSC03710.ARW" --wait 90 2>&1 >/dev/null \
  | grep -E "open path|full render"
session: open path (ms): decode 76 · preview-texture 195 · linear-tiff 51
         · service.open 1613 · solve 30 · reprint 44 · TOTAL 2011
         · core=native-metal
session: full render requested for DSC03710.ARW
session: full render <w>x<h> landed in <n> ms
```

**`core=native-metal` is the first thing to check**, and it is now the *only*
value it can take — if it says anything else the app is not running this
engine. `service.open` keeps its name for continuity; there is no service, and
what it measures is Core Image rendering the linear TIFF to a float bitmap plus
the upload. On a 24 MP RAW that read is most of it.

The `full render … landed` line is the one that says the frame reached the
canvas at its **own** resolution. It used to read `detail preview 3400x2266
landed`, from the tier ladder deleted on 2026-09-12 (`ARCHITECTURE.md` §7.3);
grepping for `detail` finds nothing now. `renderFullRender` drops a result
whose generation, selection or *session* has moved, so when the render is slow
the line never appears and the app looks like it never showed full resolution
— which is what a 13.6 s render did before trap 18 was fixed. The `full` badge
in the canvas's top-right corner is the same fact, on screen
(`Session.canvasBadges`).

Snapshot flags for canvas features a test cannot see: `--zoom`, `--geometry`,
`--mask`, `--compare`.

---

### Black and white (2026-10-09; in every build since 1.3.3)

`engine/resources_product/` holds the product's own data: four film profiles (Tri-X 400, and since
2026-10-09 T-Max 100, Neopan 100 Acros II and HP5 Plus 400), an Ilford Multigrade IV RC paper profile, the paper's grade table and its filter-pack row (`NOTICE.md` there
says what each is built from). `engine/build.sh bundle` lays its profiles into the app's
`Resources/engine/profiles/` beside spektrafilm's, `Tools/gen-catalog.py` lists them with
`monochrome`, and the app offers them only where `FeatureFlags.blackAndWhite` is on -- **every build
since 1.3.3** (Debug only before that). There: a third film group, the film and the silver paper as a pair
(`StockCatalog.canPrint`), `grain_sublayers_active` false on a B&W film, Multigrade filter 2 sent
as the wire's neutral pack, no EDR. No lens-filter or grade control yet, and no per-film grain
amount. `engine/tests/bw_checks.py` still overlays the directory on `engine/resources/` in a
scratch folder; it needs only `build.sh dylib` and no Python reference:

```sh
python3 engine/tests/bw_checks.py
```

The one engine change for black and white is the wire field `camera_filter` (API-SPEC §15), which
shapes the picture and not the film's edge. Grain, sharpness and halation for Tri-X are still the
colour defaults (it renders RMS ~7 against the sheet's 17). The research, with what is measured and
what is assumed: `research/black-and-white-tri-x.md`, `research/black-and-white-three-more-films.md`,
`research/colour-film-granularity.md` (`/research` is ignored; these were added by hand).
Each of the four has its `kEdgeLooks` row; HP5 Plus has a 135 layout of its own (`Edge135::Ilford`).

### The AI assistant (fork addition, 2026-11-01)

`AI/` and the rail's AI tab: film proofs ranked by a vision model, then a
scoped refinement through `applyAgentEdit`. `ARCHITECTURE.md` §7.14 is the
map. Three things to keep:

- **Never proof on `session.client`.** An `EngineClient` holds one session and
  `open` replaces it; `ProofSheet.render` makes its own client for exactly
  that reason. `AISessionTests.testProofsLeaveTheSessionAlone` catches the
  regression (it was shown red with the shared client: 384 px back instead
  of 1200).
- **The model only moves existing controls.** A new refinable field is a row
  in `AIPrompts.refinable` *and* in `AgentSchema`; nothing in `AI/` writes
  pixels, profiles or LUTs.
- **The opt-in end-to-end test is free locally:**
  `TEST_RUNNER_SPK_AI_E2E=http://localhost:11434/v1
  TEST_RUNNER_SPK_AI_MODEL=<vision model> TEST_RUNNER_SPK_AI_IMAGE=<photo>`
  with `-only-testing:SpektrafilmTests/AIEndToEndTests`. Toward a reference
  picture the test is `AIEvalTests`, and `Tools/ai-eval.sh` runs it: a JSON
  manifest of photos, references and modes (`refine`, `choose+refine`), each
  run on a fresh copy, the `ReferenceImage.distance` before, after choosing
  and after Refine, and where the pick stands among the proofs by film
  distance. It writes `results.json`, `summary.md` and `sheet.jpg`; the
  manifest, how to read the table and how the references were made are in
  `Tools/ai-eval/README.md`. It replaced `AIReferenceEndToEndTests`; its
  single-case form (`TEST_RUNNER_SPK_AI_IMAGE` + `…_REFERENCE`, `…_CHOOSE=1`,
  `…_OUT`) still works.
- **Run the evaluation after changing a prompt in `AIPrompts.swift`, the
  model, or the choose/refine flow in `AIAssistant.swift`, and compare it with
  the previous `results.json` (`--baseline`).** A green suite does not cover
  this: the refiner telling the enlarger filters' direction backwards (45bcc2c)
  and Apply printing the previous film (4dacb23) passed every unit test and
  were found only by measuring the distance to a reference. A row is marked
  when a one-sided permutation test against the baseline's runs gives
  p < 0.05; three runs against three cannot get there, so `runs` defaults
  to 5. It replaced a fixed 0.5, which marked a case whose prompt had not
  changed. The baseline counts only on the same cases, machine and model;
  `--resummarize` re-sums old results with no model.

## Traps

The 21+ historical numerical, backend, colour-pipeline, and benchmark traps are kept verbatim in [docs/traps.md](docs/traps.md). Read the relevant section before changing kernels, colour science, MLX/Metal code, or benchmarks.
