# SSIMPL Specification

The SSIMPL specification is written with [ReSpec](https://respec.org/docs/), a tool that turns an
annotated HTML source file into a formatted specification document.

## Files

| File | Purpose |
|---|---|
| `src/index.html` | **The source** of the normative core specification. |
| `src/suites.html` | **The source** of the normative companion *SSIMPL Crypto Suites*. |
| `src/guide.html` | **The source** of the informative *SSIMPL Guide*: rationale, optional mechanisms, recommendations, threat model and privacy. |
| `index.html`, `suites.html`, `guide.html` | **The build output.** Generated from the files in `src/`; do not edit by hand, changes are overwritten on the next build. |
| `package.json` | Declares the ReSpec dependency and the `build` script. |

## Setup

Requires [Node.js](https://nodejs.org/). Run once after cloning:

```sh
npm install
npx puppeteer browsers install chrome
```

ReSpec renders the document in a headless Chrome browser; the second command downloads that browser.
Recent npm versions block dependency install scripts, so `npm install` does not download it for you.

To update ReSpec later, run `npm install respec@latest --save-dev` followed by the browser command above.

Do **not** use `sudo` for these commands. If you did in the past, files owned by `root` will cause
`EACCES: permission denied` errors; fix them with:

```sh
sudo chown -R $(whoami) node_modules package.json package-lock.json ~/.cache
```

## Building

```sh
npm run build
```

This runs ReSpec for all three documents in `src/`. A successful build prints nothing. Warnings (for example broken links or unused definitions) are printed
as `[WARNING]` and should be fixed in `src/index.html`.

## Deployment

The site is deployed as a static site on DigitalOcean App Platform. Because the built `index.html` is committed,
the platform does not run ReSpec; it only copies the committed files into `public/`:

| Setting | Value |
|---|---|
| Build command | `npm run build:site` |
| Output directory | `public` |
| Environment variable | `PUPPETEER_SKIP_DOWNLOAD=true` (skips the headless Chrome download during `npm install`) |

Always run `npm run build` locally and commit the updated `index.html`, `suites.html` and `guide.html` before deploying.

## Previewing while editing

Open `src/index.html` directly in a browser. ReSpec renders it on the fly, so a page refresh shows your
changes without building. The ReSpec pill in the top-right corner shows errors and warnings, and its
menu has an **Export** option that produces the same output as the build command.

## Editing the source

- **Configuration** lives in the `respecConfig` object at the top of `src/index.html`: editors, the GitHub
  repository, the editor's draft URL (`edDraftURI`) and the bibliography (`localBiblio`).
- **Sections** are `<section>` elements with a heading. ReSpec numbers them and builds the table of
  contents automatically. Give headings an `id` so they can be linked to with `<a href="#id"></a>`;
  an empty link gets the section title as its text.
- **References**: cite with `[[KEY]]`, where `KEY` is an entry in `localBiblio` (e.g. `[[BIP39]]`).
  To add a reference, add an entry with a `title` and `href` to `localBiblio`.
- **Definitions**: define a term with `<dfn>term</dfn>` and link to it with `[=term=]`. ReSpec warns when a
  definition is never linked to.
- **Notes and examples**: `<p class="note">`, `<aside class="example" title="...">`, and
  `<pre class="nohighlight">` for code blocks that should not be syntax-highlighted.
- **Conformance keywords** (MUST, SHOULD, MAY, ...) are written in capitals and are styled automatically.

See the [ReSpec documentation](https://respec.org/docs/) for everything else.

## Troubleshooting

| Error | Cause and fix |
|---|---|
| `TimeoutError: Waiting failed: 30000ms exceeded` | The installed ReSpec is too old for the version that `src/index.html` loads from w3.org. Run `npm install respec@latest --save-dev`, then `npx puppeteer browsers install chrome`. |
| `Could not find Chrome (ver. ...)` | The headless browser for this ReSpec version is missing. Run `npx puppeteer browsers install chrome`. |
| `EACCES: permission denied` | Files were created with `sudo`. See the `chown` command under [Setup](#setup). |
