# CadQuery Handbook (By Example)

A personal, example-driven handbook for learning **CadQuery** by building up from fundamentals to more advanced, parametric modeling patterns.

## What’s inside

- `book/` – the written handbook (chapters + appendices)
- `examples/` – runnable CadQuery scripts referenced by chapters
- `assets/` – images and diagrams used in the book

## How to use this repo

1. Start reading at `book/part-1-foundations/chapter-01-thinking-in-cadquery.md`.
2. Run the matching examples in `examples/` as you go.
3. Try the exercises, then compare with `book/solutions/`.

## Running examples

CadQuery can be installed in a few different ways depending on your OS and whether you use CQ-editor, conda, etc. Follow the official CadQuery install instructions first.

Once you have a working CadQuery environment, you can typically run scripts like:

```bash
python examples/chapter-01/plate_basic.py
```

Tip: for interactive viewing, use **CQ-editor** or a Jupyter setup that can display CadQuery objects.

## Notes / conventions

- Units: millimeters (mm) unless a chapter says otherwise.
- Files are named `chapter-XX-...` to keep ordering consistent.

## License

MIT — see `LICENSE`.
