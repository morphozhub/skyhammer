# Photo to Three.js module generator

Writes one Three.js module for each prompt photo through the competition witness. Entry point: `main.py` ->
`async generate(image, seed, witness) -> str | None`. Two lines of work share the entry point; `writer_for` in `main.py` picks one by the
size of the photo: 1328 x 1328 px goes to `miner404b`, every other size to `miner404`. The plans are in the `versions.py` of each package,
the per-prompt limits in its `budget.py`.

## `miner404b`

The draft is written from the photo alone. A second model lists what is weak in it, and the first round gets that list. One line of two
rounds follows, then two late edits by the model of the draft, then short passes. All rounds and edits name the lines of the current module
they replace. A result stays only when a check on the front views does not rate it worse than what it replaces. Credits for the late edits
are held back from the start. A small helper library (`miner404b/factory.js`) is put in front of every module, and the written code calls
it; soft and organic objects are built without it.

The tilt of the object follows the height the photo was taken from (`miner404b/camera.py`, `miner404b/lean.py`), never more than 30 degrees.
At the very end the comparer described below looks at the finished module at a few turns about the vertical, up to 45 degrees either way, so
that the object stands as in the photo; a turn is taken only when it leads clearly, and only the rotation in the wrapper changes.

## `miner404`

One draft is rewritten round by round, and a round's result stays only when a check on two front views does not judge it worse than what it
replaces. The first round works on pose, silhouette and proportions, the second on materials and surface patterns. After four whole rewrites
the rounds become edits by a second model: each edit names line ranges of the current module and replaces them, and it takes the credits
that are left. The first edit finishes the biggest visible faults, the later ones go over the photo part by part, the small parts too; when
the second model has no room left, the first model makes one closing edit. An edit reply stopped by the output limit still applies the
changes it finished, and an edit that breaks the module is retried without its failing parts. A small helper library
(`miner404/factory.js`) is put in front of every module, and the written code calls it.

A module the validator rejects is first mended by a few numbered lines; only when that fails is it typed again as a whole. A module with too
many vertices is lightened well below the limit, and the later rounds are told about it. A module the renderer cannot finish is dropped and
the round goes on with the previous one.

The lean of a low object (15, 22 or 30 degrees) is chosen from renders compared with the photo (`miner404/lean.py`,
`miner404/pitch_view.py`, `miner404/geometry.py`, `miner404/angle.py`); a mid-height object is compared with the photo's outline
(`miner404/tiltpick.py`). The finished module is then shown to the comparer at five amounts of lean toward the viewer, from 0 to 30 degrees,
and the one closest to the photo ships; a larger change needs a larger lead.

## The comparer

One small network (`picker.py` and `compare.py` of each package, one set of weights in `miner404/weights`) looks at the photo and at the four
front views of a module and returns one number. It never edits a module: it decides which edits stay in `miner404b` and which pose of the
finished module ships. It runs on the processor, offline; its weights are stored in 8-bit numbers.

## Third-party code

See `NOTICE.md`.
