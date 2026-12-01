# Block pulled by a string (simplified)

**Live:** https://zimmermant.github.io/friction-block-string-simple/dist/friction_block_string_simple.html

A simplified version of [Block pulled by a string](https://zimmermant.github.io/friction-block-string/dist/friction_block_string.html) for students: **the tension T is the only control**. A hand pulls the string; μ is fixed at 0.40 (μₖ = 0.30), there is no worked calculation, and the block replays its slide instead of stopping at the wall.

While B stays put, friction equals T, up to μN = 39.2 N. Pull harder and B slides (kinetic friction μₖN = 29.4 N) into wall C, holds there for 1.5 s with the wall taking what friction cannot, then starts again from the left with T unchanged, again and again until T changes.

## The page

- **The scene**: the steel block B on a wooden floor, the string, and a hand pulling it; wall C is a low curb the hand passes over.
- **The free-body diagram of B** drawn as a point, horizontal forces to scale; the wall force is drawn tip-to-tail after friction.
- **The friction gauge** on the tension slider's scale, with the μN mark, and the friction readout.
- **The status**: at rest, slipping, "Hit wall C: replaying", or at rest against wall C.

## Controls

| Control | What it does |
|---|---|
| **Tension T** | 0 to 60 N, step 0.5 N. Within 0.75 N of μN = 39.2 N it lands exactly on it. Moving it during the 1.5 s hold at the wall cancels the replay: B stays at the wall. |
| **Reset** | B back to the start, T back to the value the page was loaded with. |

URL preset: `?t=50` (B slides into wall C, again and again). An old link with `mu=` gets a note: "Fixed here: μ = 0.40 (the link's value is not used)."

Open `dist/friction_block_string_simple.html` in any browser: one self-contained file, no server, no network.

## Building and checking

- `npm test` (Node 22): physics, motion and replay, the scene and the hand, the presets note, unit lints, the template, the build.
- `node build.js`: writes `dist/friction_block_string_simple.html` (one offline file, byte-reproducible, ≤ 250 KB).
- `tools/browser-harness.js`: layout checks in a real browser at 1280×720 and 800×750 (see the file's header).
- `node tools/mutations.mjs --coverage --strict`: the mutation audit (cap memory: `NODE_OPTIONS=--max-old-space-size=2048`).

The hand image was generated with Codex image generation; its source is in `assets/source/`.

## License

MIT (see `LICENSE`).
