# Bookish Reader change log

## 0.7.2 2026-12-25

- Updated to Bookish 0.15.0, which replaces syntax that Svelte has deprecated and needs Svelte 5.57.1 or later. Bound books are unchanged.

## 0.7.1 2026-12-25

- Updated to Bookish 0.14.0, whose package has a new internal layout and now ships its components as TypeScript. Bound books are unchanged.

## 0.7.0 2026-12-05

- Updated to Bookish 0.13.0, and books are now checked by `bookish-press/LocalBook`, the same loader Bookish's import script uses. Bound books are unchanged, byte for byte.
- Problems in a book are listed one per line, with where they are, such as `theme.dark: Unrecognized key: "linkColour"`.
- More of book.json is checked: themes must use real setting names, and `headers`, an `images.media` image, and a `null` `base` are now accepted.
- The binder no longer depends on ajv.

## 0.6.2 2026-12-05

- Updated to Bookish 0.12.1:
    - The default themes now meet WCAG AA contrast (4.5:1) for text in light and dark mode. Books that store their own theme keep their colors; books without one (here, Informatics Teaching Guide) pick up the new defaults.
    - Unclosed formatting and malformed links show the parser's message, such as "Error: Unclosed *", instead of "Unknown segment type node=[object Object]".

## 0.6.1 2026-11-28

- Updated to Bookish 0.12.0. Bound books look the same (all 180 pages of the six books we publish were compared, pixel for pixel), but their search and index improve:
    - Search no longer puts stray spaces around formatted words, so phrases that cross formatting match.
    - The index lists whole words: contractions aren't split into fragments like "didn", accented names like "Rodríguez" are indexed whole, and possessives ("children’s") are indexed under their word.
    - A chapter that uses a word like "constructor" no longer crashes the index page.
    - Word counts and reading times no longer count stray punctuation.
- Symbols (`@name`) stay symbols when a book is edited in Bookish, including lines of symbols that build tables and headers.

## 0.6.0 2026-11-14

- Images are now published as WebP, which cuts a book's image weight by about 90%. Critically Conscious Computing's images went from 212 MB to 20 MB per edition. The binder renames `figure.png` to `figure.webp` in the built copy and rewrites the book's references to match. Your source files don't change. The cover becomes a JPEG instead (or stays a PNG if it has transparency), because it is also the social preview image. GIFs and SVGs are copied unchanged. Set `"format": "original"` under `images` in `bookish.json` to keep the old behaviour.
- Updated to Bookish 0.11.2, whose EPUB export converts WebP images back to JPEG or PNG for e-readers that can't show WebP.

## 0.5.1 2026-11-14

- Updated to Bookish 0.11.0. Its components now read environment variables from SvelteKit 3's `$app/env/public` instead of the deprecated `$env/*` modules. Bound books are otherwise unchanged.

## 0.5.0 2026-11-14

- Updated to Bookish 0.10.0 and SvelteKit 3, keeping the reader on the same toolchain as Bookish: Vite 7 to 8, `@sveltejs/vite-plugin-svelte` 6 to 7, `@sveltejs/adapter-static` 3 to 4, and TypeScript 5 to 6. The `svelte.config.js` settings now live in `vite.config.ts`, and `src/env.ts` declares the environment variables the Bookish components read, since SvelteKit 3 only exposes declared ones.
- Binding now needs Node 24 (24.12 or later), which Bookish 0.10.0's Firebase dependency requires. The publish workflow now takes its Node version from the reader's `package.json`, so a reader branch that changes it can be dry-run with `reader-ref` before it reaches `main`.
- Bound books load about half as much JavaScript: Bookish 0.10.0 no longer sends them the Firebase SDK, which a bound book never used. On the example book the first page load drops from 762 KB to 414 KB (230 KB to 120 KB compressed).

## 0.4.3 2026-09-07

- Updated to Bookish 0.9.5. Greyscale is now a checkbox beside the image size menu rather than part of the Compact preset, and it is off by default — a Compact export used to lose its colour permanently, including when read in Apple Books on a tablet. Keeping colour costs under a tenth of the file size. The print and e-book sections are also left off the table of contents when it is printed.

## 0.4.2 2026-09-07

- Updated to Bookish 0.9.4. A reference whose `url` field holds a bare DOI, a `doi:`-prefixed DOI, an ISBN or a fragment of the citation no longer becomes a broken relative link in the exported EPUB — DOIs resolve through doi.org and anything else renders as text. Header images are also no longer fetched for pages the export leaves out. (0.9.4's other fix, a storage CORS policy, applies to books hosted on bookish.press rather than bound ones.)

## 0.4.1 2026-09-07

- Updated to Bookish 0.9.3, which fixes chapter header images being absent from exported EPUBs. They were fetched and packaged but never rendered, so the file carried their weight without showing them. Rebind to pick this up.

## 0.4.0 2026-09-07

- Updated to Bookish 0.9.2 (`bookish-press@^0.9.2`), which adds EPUB export. Every bound book's table of contents now has an "E-book" section that builds an EPUB in the reader's browser and hands back a file to download, with a choice of image size for the device it's headed to. Nothing is uploaded and no server is involved, so this works for statically hosted books exactly as it does on bookish.press. Rebind your book to pick it up.
- Bookish 0.9.2 also hardens the exporter against the data real books contain: reference years stored as numbers rather than strings, URLs stored as null, Bookdown escaping inside a URL, and unclosed links — each of which either crashed the export or produced an invalid EPUB. All five of the pre-built books at faculty.washington.edu now export with no epubcheck errors.

## 0.3.0 2026-09-02

- Migrated to Svelte 5 and Bookish 0.8.2 (`bookish-press@^0.8.2`, which requires Svelte 5), moving the routes to runes and snippets.
- Upgraded the toolchain: SvelteKit 1 to 2, Vite 4 to 7, `@sveltejs/adapter-static` 2 to 3, `svelte-check` 3 to 4, and `prettier-plugin-svelte` 3 to 4; replaced `svelte-preprocess` with `vitePreprocess` and removed the SvelteKit 1-era tsconfig patch plugin.
- Updated `sharp` to ^0.34 (0.31 predates current Node versions) and `ajv-formats` to ^3; removed `@types/sharp` (sharp ships its own types) and the unused `ts-node`.
- Binding the example book now produces a correct `og:image` for social previews and no stray prerendered page, thanks to the cover-URL fix in Bookish 0.8.2.

## 0.2.45 2026-07-20

- Added support for multiple coexisting editions. Pass an `editions.json` manifest (an array of editions, each with its own `book.json`/`chapters` and `base` sub-path) instead of a single `book.json`, and the binder builds every edition into one deploy directory with a reader-side edition picker that links across them. Editions can share an image pool: images in an `images/` folder next to the manifest are used by every edition, and each edition's own `images/` folder adds to or overrides them. Single-book builds are unchanged.

## 0.2.44 2026-05-02

- Updated to Bookish 0.7.4.

## 0.2.43 2025-05-17

- Updated to Bookish 0.7.1.

## 0.2.43 2024-04-21

- Updated to Bookish 0.6.54.

## 0.2.42 2024-04-21

- Updated to Bookish 0.6.53.

## 0.2.41 2023-11-18

- Updated to Bookish 0.5.73.

## 0.2.40 2023-11-18

- Updated minor versions.
- Updated to Bookish 0.5.7.

## 0.2.31 2023-07-29

- Updated to Bookish 0.5.62
- Updated minor versions of other dependencies

## 0.2.3 2023-06-24

- Updated to Bookish 0.5.5
- Updated to Svelte 4, for smaller books.

## 0.2.2 2023-06-17

- Updated to Bookish 0.5.32

## 0.2.1 2022-03-11

- Created change log
- Pulled bug fixes from `bookish-press` package
- Updated Sveltekit to `1.11`
