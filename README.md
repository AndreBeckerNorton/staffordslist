# Stafford's List

A directory of cybernetic rollups — companies that acquire operating businesses
and connect AI directly to service delivery. Sibling of
[Deming's List](https://demingslist.com). Named for Stafford Beer; the term
comes from Soren Larson's
["Cybernetic Arbitrage"](https://hypersoren.xyz/posts/cybernetic-arbitrage/).

## How it works

There is no build. `index.html` is the whole site — CSS inline, no JavaScript,
no webfonts, no external requests. Edit it directly and deploy the folder to
any static host (GitHub Pages works as-is; `.nojekyll` is included).

- **Add a company:** copy a `<tr>` in the right section of `index.html` and
  edit the four cells (name, vertical, one-line note, site).
- **Move a company between sections:** cut its `<tr>` into the other table.
- **Update the date:** edit the "Updated …" line in the utility band.
- **Custom domain:** the site currently lives at
  https://andrebeckernorton.github.io/staffordslist/ and the `canonical`,
  `og:url`, and `og:image` metas point there. When a real domain is
  registered, add a `CNAME` file (like demingslist), update those metas,
  and change the 404 page's home link from `/staffordslist/` back to `/`.

## The mark

The mark is a segmented ouroboros — the traditional emblem of cybernetics
(it is the symbol of the American Society for Cybernetics): twelve ink
segments and an orange head, one gap away from closing the loop. Read it
either way — an ancient snake eating its tail, or a dashed feedback circuit
about to complete. The inline SVG lives in `index.html`'s masthead;
`favicon.svg` and `og.png` carry the same drawing. Earlier concepts (the
Project Cybersyn Opsroom chair among them) are archived in `research/marks/`.

## research/

The JSON files in `research/` are the editorial archive behind the list:
per-company scores on the six-dimension framework, acquisition histories with
dates and status, sources, confidence levels, and open questions — for all 31
companies. They are not used by the site; they are the receipts. Consult them
before changing a row, and update them when the facts change.
