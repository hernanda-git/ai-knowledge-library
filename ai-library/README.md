# AI Library web portal

The portal is a view of the library, not the source of truth. Both generators read Markdown files directly inside numbered categories `01`–`10`. They do not recurse into nested topics or scan the other numbered categories. Browse the [complete document index](../INDEX.md) for the full library.

## Static HTML

From `ai-library/`:

```sh
python -m pip install Markdown Pygments
python generate.py
python -m http.server 8000 --bind 127.0.0.1 --directory out
```

Open <http://127.0.0.1:8000/>. Serve the result over HTTP: portal navigation uses root-relative paths, so opening `out/index.html` as a file does not reliably work. `generate.py` replaces the `out/` directory, which is ignored by Git.

## Next.js

From `ai-library/`, with Node.js and the Python packages above installed:

```sh
npm ci
python gen_content_ts.py
npm run dev
```

Open <http://localhost:3000/>. Use `npm run build` and `npm start` for a production build and local serving. The Next.js app reads the checked-in `lib/content.ts`, not the Markdown at runtime. Regenerate the file when core pages change. This view shows excerpts; read the original Markdown for complete sections and citations. Local Markdown cross-links are written for GitHub and may not resolve inside a generated portal page.
