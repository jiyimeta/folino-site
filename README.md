# folino-site

folino's website, published at <https://folino.app> by a Cloudflare Worker with static assets. Workers Builds builds
`main` and deploys it: a push is a release. Other branches get previews on `workers.dev`, which `_headers` and the
Worker keep out of search.

- **Pages**: the home page (`/` in English, `/<locale>/` otherwise) and the FAQ (`/faq/<locale>/`), in folino's five
  languages. Their words are in `_data/home.yml` and `_data/faq.yml`; the structure is in `_layouts/`.
- **`/` and the browser's language**: `/` stays the English page for search engines, but a browser that asks for
  Japanese, Korean or Chinese is sent to that home page by the Worker in `worker/`, which runs for `/` alone
  (`run_worker_first` in `wrangler.jsonc`). A language picked in the switcher is kept in the `folino-lang` cookie and
  wins over the browser's. Its tests: `node --test test/home-redirect.test.mjs`.
- **Not found**: an address with no file gets `404.html`, with a 404 (`not_found_handling` in `wrangler.jsonc`).
- **Privacy policy**: `/privacy-policy/<locale>/` in 13 languages, Markdown in `privacy-policy/`. The App Store, Google
  Play and the app link to it, so its URLs and heading ids are published - don't rename them.
- **Script guides**: `/scripts/stems/v1/` in English and `…/v1/<locale>/` for `ja`, `ko`, `zh-Hans` and `zh-Hant`,
  the written contract of the scripts folino on the Mac runs for Separate into Stems. The app's "Open the Spec" button
  and the skeleton scripts link to these URLs, so a version's address never changes. See below.
- **Moved from harmolo.com**: the old `harmolo.com/folino/` home, FAQ and privacy-policy URLs redirect here, keeping the
  `#anchor`. Apps already shipped link to the old policy URLs, so those redirects stay for good.
- **Shared with harmolo.com**: `assets/css/style.css`, the store badges and the locale plumbing came from
  [jiyimeta.github.io](https://github.com/jiyimeta/jiyimeta.github.io). A fix to one of them may be owed to the other.
- **Screenshots** under `images/<locale>/` are captured with folino's `Scripts/capture-screenshots.sh --bare`.
- **Link previews**: every page's `og:image` is `images/og/<locale>.png`, the home page's hero at 1200×630 in the
  page's language (English for a privacy policy in a language the home page lacks). `ruby tools/og/render.rb` makes
  them from `_data/home.yml` and those screenshots, in the fonts of folino's store screenshots - run it after changing
  either, and commit the PNGs. It needs Google Chrome and the network (the fonts come from Google Fonts), and stops
  if a font did not load rather than writing a picture in a fallback font.

## Script guides

Each page is `scripts/<guide>/v<N>/<locale>.html` (a thin wrapper, layout `guide`) over its text in
`scripts/<guide>/v<N>/_src/<locale>.md`. The wrapper renders the text with `markdownify` and writes any `<...>`
token in its prose (listed in its `escape` front matter; none at the moment, since the guides keep such tokens inside
code spans) as entities, because Markdown would take them for HTML tags and drop them. The replacement runs over the
whole text, so list only tokens that never appear in code.

- **`en` is a copy of Folino's bundled guide**, byte for byte: `_src/en.md` is
  `Packages/Features/Reader/Sources/Reader/Resources/script-guide-<guide>.en.md` in the Folino repo,
  the English text folino also hands an AI (Add a Script…'s copy and the MCP). Refresh it with a plain copy, and keep
  the text free of Liquid (`{{`, `{%`), which Jekyll would run.
- **`ja`, `ko`, `zh-Hans` and `zh-Hant` live only here.** The app bundles English alone (owner, 2026-12-04); these are
  the pages people read in their language. `ja` is reviewed by the owner; `ko`, `zh-Hans` and `zh-Hant` are machine
  translations of the English page, made with the labels of folino's own string catalogs. Code blocks, file names,
  flags, JSON keys and exit codes are identical to the English page.
- **All five follow when the contract's guide changes**: copy `en`, bring `ja` up to date with it (and have it
  reviewed), translate the other three again from the English text, and check that every code block still matches the
  English page.
- **A new contract version gets a new `v<N>/` beside the old one, which stays**: scripts already written link to the
  old address.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```

The `github-pages` gem pins Jekyll and its plugins (it is how the site was built on GitHub Pages, where it started);
`.ruby-version` names the Ruby it needs, and Cloudflare's build reads it too.

## Cloudflare settings

The Worker is named `folino-site`, the same as `name` in `wrangler.jsonc`, and its Workers Builds settings are:

- Build command `RUBYOPT=-EUTF-8 bundle exec jekyll build`; the deploy and preview commands are left at their
  defaults, which deploy with `wrangler.jsonc`. The build image runs `bundle install` itself before the command, and
  its locale is not UTF-8: without `-EUTF-8` Ruby reads files as US-ASCII, and Sass stops at a non-ASCII character in
  `jekyll-theme-primer`, the theme `github-pages` adds by default. No build variables: the output is the same without `JEKYLL_ENV`, and the
  explicit `baseurl` in `_config.yml` keeps github-metadata from needing the repository's name.
- Custom domains `folino.app` and `www.folino.app`; a Cloudflare redirect rule sends `www` to the bare domain.
