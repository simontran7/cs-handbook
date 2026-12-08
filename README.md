# CS Handbook

computer science handbook

## Installation

### Dependencies

- mdbook
- mdbook-katex
- TeX Live

### Steps

```sh
mdbook serve --open
```

## Writing

### Callouts

Just as mdBook's own alerts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`), titled boxes are blockquotes tagged with a kind, which becomes the title.

For example:

```md
> [!DEFINITION]
> A **cache** is a small, fast store for recently used data.

> [!THEOREM] Master Theorem
> ...
```

Otherwise, a box without a title is named after its first **bold** term. 

### Math

Write LaTeX with `$...$` inline and `$$...$$` for display.

### Figures

Figures live in `src/<section>/images/<name>.tex` as standalone TikZ documents, which are compiled to svg with TeX Live when you run `./render-figures.sh`.
