# Handover: book store links and store logos

Written 9 December 2026, at the end of a Claude Code session. Paste this into a new session:

> Read docs/HANDOVER-store-links.md and finish the store-logo work it describes.

## Goal

Make it easy for visitors to buy Jan's books. Every book links to its own page at each store, and the buy area is prominent. The last step still to do is putting **each store's logo on its button**. Antony approved downloading the six logos from the stores' own websites.

## Done (all uncommitted on `main`)

Changed files: `index.html`, `styles.css`, `script.js`, `README.md`, plus the new `images/stores/bokon.png`.

- **"Köp boken" box under each book** (`.buy-block`, id `kop-<book>`) in `index.html`. Each store button is
  `<a ... data-format="print|ebook|audiobook"><span class="buy-store">Store</span><span class="buy-format">…</span></a>`.
  The first `<li>` has `class="buy-primary"` and shows as the gold button. The styles are in `styles.css` under "Where to buy". On phones the buttons sit in a 2-column grid and the first one spans the full width.
- **Kungablod** has a description now (it used to say "coming soon") and a "Ny" badge.
- **After the release** (`data-show="past"`), the hero, header and phone action bar say **"Köp Kungablod"** and link to `#kop-kungablod` with `data-open-book="kungablod"`. The hero also has a "Börja med del 1" button.
- **`script.js`**: `data-open-book` links and `#kop-<book>` URLs open that book on the shelf. Shop-click tracking now also records `format`.
- **The Google information in `<head>`** has the print ISBNs, the e-book and audiobook editions (`workExample`), and both author pages in `sameAs`. It still parses as JSON.

### Verified store links (read from each store's own author or search page)

| Book | Edition | ISBN | Links |
|---|---|---|---|
| Stridslarm | Häftad 2017 | 9789163748806 | adlibris.com/sv/bok/stridslarm-9789163748806 · bokus.com/bok/9789163748806/stridslarm/ · akademibokhandeln.se/bok/stridslarm/9789163748806 |
| Stridslarm | Ljudbok / e-bok | 9789189343139 / 9789189492271 | storytel.com/se/books/stridslarm-1132654 · nextory.com/se/book/stridslarm-2384382 |
| Jagad | Häftad 2021 | 9789152717677 | adlibris.com/sv/bok/jagad-9789152717677 · bokus.com/bok/9789152717677/jagad/ · akademibokhandeln.se/bok/jagad/9789152717677 |
| Jagad | Ljudbok / e-bok | 9789189736337 / 9789189736382 | storytel.com/se/books/jagad-2059091 · bokon.se/ebok/jagad_jan-stenborg-2/ · nextory.com/se/book/jagad-2590981 |
| Kungablod | Storpocket 2026 (Bookea) | 9789190223475 | adlibris.com/sv/bok/kungablod-9789190223475 · bokus.com/bok/9789190223475/kungablod/ · akademibokhandeln.se/bok/kungablod/9789190223475 |
| Kungablod | E-bok (26 Nov 2026) | 9789190223697 | storytel.com/se/books/kungablod-15766032 · nextory.com/se/book/kungablod-7635320 |

Storytel's Kungablod is labelled "E-bok" because that is the only digital edition found. Check it on the page.

## Still to do

1. **Collect the logos into `images/stores/`.** `bokon.png` is already there (236×100, RGBA). Bokus and Akademibokhandeln answer HTTP 429 to `curl`, so read their files in the built-in browser instead: open the URL, then run JS `new XMLSerializer().serializeToString(document.documentElement)` and write the text to a file.
   - **Bokus**: `https://www.bokus.com/logotype.svg`. One orange path, 124×33, clean (no scripts).
   - **Akademibokhandeln**: `https://www.akademibokhandeln.se/logotype.svg`. 266.8×194.7: a large book emblem (two paths, y 0–164) above a thin wordmark (y 180–194). That is too tall for a button, so use only the emblem, or crop the viewBox to the wordmark `0 178 267 18`, and test which reads better.
   - **Adlibris**: an inline `<svg>` in the header link `a[href="/sv"]` on adlibris.com/sv (136×33, red #D60D0D, contains a `<mask>`).
   - **Storytel**: two inline SVGs in the header link `a[href="/se"]` on storytel.com: the orange mark (viewBox 0 0 21 24) and the wordmark (0 0 88 24). Combine them into one SVG, viewBox about `0 0 113 24`, with the wordmark at `translate(25 0)`.
   - **Nextory**: a CSS `mask-image` data-URI on `span.nx-header-logo` on nextory.com/se (200×51). URL-decode it into an `.svg` file.
   - Before saving any SVG, check that it has no `<script>`, `on*=`, `<foreignObject>` or external `href`.
2. **Put the logos on the buttons.** Replace the text inside `.buy-store` with `<img src="images/stores/<store>.svg" alt="Store name" height="20">`, or keep the text visually hidden next to the image. To match the indigo theme, show the logos in one colour: `filter: brightness(0) invert(1)` (cream/white) on normal buttons and `filter: brightness(0)` on the gold `.buy-primary`. Check that Bokon's PNG has a transparent background, otherwise the filter turns it into a solid block. Keep the format label (Häftad / Ljudbok / E-bok) under each logo. The security policy allows `img-src 'self'`, so local files work.
3. **Check it in a browser.** The local server could not start in the last session (macOS refused access to the folder). In a terminal, run `python3 -m http.server 8000` and open `http://localhost:8000/?event=past`. Check the three buy boxes, that "Köp Kungablod" opens the right book, and the phone width (375px). `tests/qa.mjs` runs the full checks (see docs/LAUNCH.md §3).
4. **Commit** once Antony has seen it.
