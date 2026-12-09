# rendodge.github.io

My portfolio page, served by GitHub Pages at <https://rendodge.github.io>.

A single static `index.html` with its own CSS — no build step, no framework, no
dependencies. Edit the file, commit, push; Pages rebuilds in about a minute.

`images/` holds one picture per project. `tanager-subpixel-fire.png` is the
headline figure from that repository, resized to 1600 px wide for the web.

Three projects are still showing a dashed "image wanted" panel in place of a
picture. To fill one in: drop the file in `images/`, then replace that
`<div class="wanted">…</div>` block with the `<figure class="shot">` markup the
fire project uses.
