# wish — New Year 2027 card site

A static site. No build step, no backend, no external requests. Drop the folder in a repo root and serve it.

## Files

- `index.html` — the composer. Fill in the name, the wish, up to three promises, a toast line and up to nine photographs. "Export card" saves one self-contained HTML file with everything inside it.
- `card.html` — the card template. One deployed page that can render any card from the URL.
- `cards/` — put exported cards here, one file per recipient.
- `.nojekyll` — stops GitHub Pages running Jekyll over the files.

## Deploying

Push the contents of this folder to a repo named `wish` on the account `MRNOWSHIRWAN`. In the repo: Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`. The site is then at:

    https://mrnowshirwan.github.io/wish/

Each exported card gets its own address once uploaded, for example:

    https://mrnowshirwan.github.io/wish/cards/for-niyaz-new-year-2027.html

## card.html from the URL

`card.html` reads its content from query parameters, with sensible defaults if any are missing:

| param | meaning |
| --- | --- |
| `to` | recipient's name |
| `wish` | the wish; `%0A` makes a new paragraph |
| `promises` | up to three, separated by `\|` |
| `toast` | the toast line |
| `p1` `p2` `p3` … | photographs, as relative paths inside this folder (e.g. `photos/a.jpg`); up to nine |
| `lang` | `en` (default) or `hi` for the Hinglish defaults |
| `sign` | the signature line, default `~ nowshirwan` |

Example:

    card.html?to=Ahad&wish=May%20this%20year%20arrive%20quietly.&p1=photos/dusk.jpg

Photographs must be relative paths inside the site, or inline `data:` images. Absolute URLs are ignored on purpose, so a card can never call out to another server.

## Notes

- Fonts (Playfair Display, Inter — both SIL Open Font License) are embedded in the HTML, so nothing is fetched from a font service.
- Photographs are resized on the device before they are embedded; a card with nine photographs is usually around 600 KB to 3 MB.
- Everything respects `prefers-reduced-motion`.
