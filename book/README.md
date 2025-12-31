# Using the Handbook

This handbook is meant to be read in order. Each chapter introduces one or two CadQuery concepts, then points you at a small script in `../examples/`.

## Suggested workflow

1. Read the chapter.
2. Re-type the example (don’t just run it).
3. Modify one thing at a time (dimensions, workplane, selection).
4. If you get stuck, check `solutions/`.

## Chapter structure (intended)

Most chapters will follow this shape:

- **Goal**: what you’ll be able to model after finishing
- **Key ideas**: the CadQuery concepts being introduced
- **Example**: a minimal, runnable script
- **Exercises**: small changes to reinforce the concept
- **Gotchas**: common mistakes and debugging tips

## Viewing models

CadQuery scripts often create a `result` (or similarly named) solid.

Common ways to view output:

- CQ-editor (recommended for quick iteration)
- Jupyter notebooks (nice for notes)
- Export to STEP/STL, then view in your CAD tool

See `appendices/rendering-notes.md` for tips.
