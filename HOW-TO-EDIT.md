# Editing this site

`index.html` is the whole page. Open it in any text editor.

- **Wording**: search for the sentence you want to change and edit it in place.
  All the prose is plain text between HTML tags.
- **Numbers in charts**: the chart data sits near the bottom, inside `<script>`,
  as arrays like `const DENS=[[2,0.03470,1.67e-3], ...]`.
- **Images and fonts**: in `assets/`. Replace a file, keep the name.
- **Preview**: double-click `index.html`. Everything runs locally, no internet needed.

`saleem-research.pdf` is the same content as a dated document, for citing or
depositing on Zenodo.

To publish an edited version, send `index.html` and the `assets` folder back to me.

## Where this site is hosted

Published at https://mhd-saleem.github.io/ via GitHub Pages, from the
repository named mhd-saleem.github.io.

The link-preview tags near the top of index.html are already set to that address.
If you later attach a custom domain, update these two values to match:

  <meta property="og:url"   content="https://mhd-saleem.github.io/">
  <meta property="og:image" content="https://mhd-saleem.github.io/assets/a02.jpg">

To change anything: edit the file in GitHub's web interface and commit. Changes go
live in about a minute. Keep index.html, assets/ and saleem-research.pdf together
at the top level of the repository, not inside a subfolder.

The site needs no server, no database and no build step, and makes no network
requests at all.
