# CS Handbook

computer science handbook

## Building

Install `mdbook` and `mdbook-katex`, then run:

```sh
mdbook serve --open
```

Pushes to `main` deploy to GitHub Pages through `.github/workflows/deploy.yml`.

## Writing

Titled boxes are blockquotes tagged with a kind:

```md
> [!DEFINITION]
> A **cache** is a small, fast store for recently used data.

> [!THEOREM] Master Theorem
> ...
```

Any kind works and all boxes share one style. The kind becomes the title, so `[!COROLLARY]` gives "Corollary" and `[!PROOF_SKETCH]` gives "Proof sketch". A box without a title is named after its first **bold** term. mdBook's own alerts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`) render as usual.

Math uses `$...$` inline and `$$...$$` for display.

Figures live in `src/<section>/images/<name>.tex` as standalone TikZ documents. Run `./render-figures.sh` to compile them to SVG (needs TeX Live).
