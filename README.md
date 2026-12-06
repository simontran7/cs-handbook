# CS Handbook

A computer science handbook, built with [mdBook](https://rust-lang.github.io/mdBook/).

## Building

Install `mdbook` and `mdbook-katex`, then run:

```sh
mdbook serve --open
```

Pushes to `main` deploy to GitHub Pages through `.github/workflows/deploy.yml`.

## Writing

Theorem-style boxes are blockquotes tagged with a kind:

```md
> [!DEFINITION]
> A **cache** is a small, fast store for recently used data.

> [!THEOREM] Master Theorem
> ...
```

Supported kinds are `DEFINITION`, `THEOREM`, `PROPOSITION` and `COROLLARY`. GitHub alerts (`[!NOTE]`, `[!TIP]`, `[!WARNING]`, ...) render through mdBook as usual.

Math uses `$...$` inline and `$$...$$` for display.

Figures live in `src/<section>/images/<name>.tex` as standalone TikZ documents. Run `./render-figures.sh` to compile them to SVG (needs TeX Live).
