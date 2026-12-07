# Contributing to the AI Knowledge Library

## Place the material

- Use the [document index](INDEX.md) to find the existing topic before adding a page. Keep one canonical explanation; link to it from related chapters instead of copying it.
- For a new page, use `NN-Topic-Name.md` in the closest numbered category or nested topic directory. Start with a single `#` title and use clear section headings. Larger topics may use the established overview, core topics, technical deep dive, tools, and outlook files.
- Use GitHub-flavored Markdown, language-tagged code blocks, and links relative to the **containing file**, not the repo root. For example, a page in `04-RAG/` links to `../02-LLMs/02-Model-Families.md`.
- Keep published paths stable. If a move is necessary, update its incoming links, cite the new canonical path from related chapters, and add the move to the [catalog](CATALOG.md). For a change to the first ten category directories, also check the [portal's scanning rules](ai-library/README.md).

## Verify the claims

| Claim | Evidence to record |
|---|---|
| Model, release, preview, or deprecation | Publisher documentation, exact version or checkpoint, date, and release channel. Separate product UI, API, deployment region, and weights. |
| Pricing, quotas, or license | Current vendor terms or the artifact's actual license, as-of date, region/account tier, and applicable restrictions. |
| Benchmark or case study | Original report or dataset, version/split, harness, limits, sample or workload, and comparison conditions. Label illustrations and estimates. |
| Protocol or API | Versioned specification or official changelog, which parts are required or optional, and client/server compatibility limits. |
| Regulation | Official text or regulator guidance, jurisdiction, applicable role and dates; separate law in force, future effective dates, proposals, and voluntary guidance. |

Don't silently update the date on a historical survey. Identify what was actually checked and keep relevant historical figures labeled with their original period. If a claim cannot be substantiated, narrow it to what the source supports or identify the uncertainty.

## Verify the change

From the repository root with Python 3.10 or later:

```sh
python scripts/generate-index.py
python scripts/generate-index.py --check
```

Commit `INDEX.md` when it changes; do not edit it manually. CI runs the freshness check on pushes and pull requests. Open the changed Markdown in a renderer and follow the added or changed links, including cross-directory links. If you edit core pages, see the [portal instructions](ai-library/README.md) for generating its content and inspecting it in a browser. Generated HTML and build artifacts are not source files.

## Reporting a gap

[Open an issue](https://github.com/hernanda-git/ai-knowledge-library/issues/new) with the topic or current file path, the claim or use case affected, and a primary source if available. For a broken link include both the page containing it and the intended destination. Open a pull request from a branch with a description of the change, its evidence, and what you verified.
