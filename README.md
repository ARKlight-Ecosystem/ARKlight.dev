<table width="100%">
<tr>
<td width="180" valign="middle" align="center">

<img src="assets/ARKlight-logo.png" alt="ARKlight" width="150">

</td>
<td valign="middle">
<div align="center">

# ARKlight.dev

**The public website for the ARKlight Compiler Framework, written in ARKlight itself. A home page, getting started, a five-lesson tutorial, a reference, concept notes, and worked examples, compiled to plain `HTML` `CSS` `JavaScript` and served as static files.**

Motto: **Write Once, Compile Everywhere**

[![Website](https://img.shields.io/website?url=https%3A%2F%2Farklight.arklight-compiler.workers.dev%2F&style=flat-square&label=website)](https://arklight.arklight-compiler.workers.dev/)
[![Built with ARKlight](https://img.shields.io/badge/built%20with-ARKlight%20v0.70.1-B3261E?style=flat-square)](https://github.com/ARKlight-Ecosystem/ARKlight)
[![Python](https://img.shields.io/badge/python-%3E%3D3.10-3776AB?style=flat-square&logo=python&logoColor=white)](https://pypi.org/project/arklight/)
[![Cloudflare](https://img.shields.io/badge/deployed%20on-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)](docs/DEPLOY-CLOUDFLARE.md)
[![GitHub Stars](https://img.shields.io/github/stars/ARKlight-Ecosystem/ARKlight.dev?style=flat-square&logo=github)](https://github.com/ARKlight-Ecosystem/ARKlight.dev)
[![Compiler](https://img.shields.io/badge/compiler-ARKlight-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ARKlight-Ecosystem/ARKlight)

</div>
</td>
</tr>
</table>

The source of [arklight.arklight-compiler.workers.dev](https://arklight.arklight-compiler.workers.dev/),
the official site for [ARKlight](https://github.com/ARKlight-Ecosystem/ARKlight). It is
the compiler's own best test: a real, multi-page site with navigation, sidebars, SEO
tags, a sitemap, and a design system, all authored as Python data and compiled by
`arklight build`. The browser never executes Python, and nothing here needs a server.

Written against **ARKlight v0.70.1** (`main`, commit `10a2225`).

## New here?

If you want to see what an ARKlight site looks like in practice, or you are about to
edit this one, read in this order:

1. **[`pages/manifest.py`](pages/manifest.py)**: every route on the site, in one list.
2. **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)**: why `site.py` is generated, and how the pieces connect.
3. **[`docs/AUTHORING.md`](docs/AUTHORING.md)**: how to add or edit a page.

Looking for the compiler itself? That lives in
[ARKlight](https://github.com/ARKlight-Ecosystem/ARKlight). This repository is the
website that documents it.

## Public repository

This repository, like [ARKlight](https://github.com/ARKlight-Ecosystem/ARKlight)
itself, is public on GitHub: anyone can read the source, open an issue, or send a
pull request. There is no private build step and no hidden content. What you see in
this checkout, `make build` turns into exactly what ships. The footer of every page
links back here and to the compiler's own repository.

## Quick start

```bash
pip install arklight
export ARKLIGHT_ACCEPT_LICENSE=1      # only after reading ARKlight's LICENSE
export SITE_URL=https://your-domain   # no default on purpose; canonical tags need it

make build       # check -> generate site.py -> arklight build -> island -> sitemap/robots
make serve       # http://localhost:8000, with extensionless URLs like GitHub Pages
```

`make help` lists everything:

| Command | What it does |
|---|---|
| `make build` | Check content, regenerate `site.py`, build the site, build the island, write `sitemap.xml` and `robots.txt` |
| `make check` | Structure and SEO field checks over the manifest and content |
| `make site` | Regenerate `site.py` from `pages/manifest.py` |
| `make island` | Build `examples/markdown-island/` on its own, nested under the main build's output |
| `make serve` | Serve `ARK/` locally with extensionless URLs |
| `make clean` | Remove `ARK/` |

## What's on the site

The manifest defines **33 routes**:

| Section | Routes | What it covers |
|---|---|---|
| Home | 1 | The landing page |
| Start | 2 | Getting started, and why ARKlight |
| Tutorial | 6 | An overview plus five lessons: pages and routes, state and actions, styling and layout, reusable components, lists and conditionals |
| Reference | 6 | Overview, components, actions, CLI, gotchas, experimental APIs |
| Concepts | 5 | Parsing, compilation, rendering model, state model, fixture-driven docs |
| Notes | 5 | Styling model, preprocessing, sourcemaps and debugging, custom elements, build tooling |
| Examples | 5 | Overview, hello site, counter, todo list, Markdown authoring |
| Project | 2 | Changelog and license |
| System | 1 | The generated `404` page |

## Layout

```text
pages/manifest.py        the source of truth: every route, its section, its nav label
content/*.py             page content as plain Python data (title, description, blocks)
components/render.py     turns content into ARKlight Page(...) trees; SEO head tags
theme.py                 Material You (MD3) design tokens; applied to the Site in site.py
site_config.py           site-wide settings; SITE_URL has no default on purpose
site.py                  GENERATED by scripts/gen_site.py (routes must be literal decorators)
scripts/                 gen_site, check_content, postbuild (sitemap/robots), serve
assets/                  the official ARKlight mark (favicon, apple-touch-icon, og-image)
examples/markdown-island a separate ARKlight project, nested into the main build
md-theme-demo/           the scaffolded Markdown project the island is based on
docs/                    architecture, authoring, deployment, responsive design, SEO notes
reference/               Svelte v2.16.1 source (shallow, no .git), a layout reference only
wrangler.jsonc           Cloudflare Workers static-assets config (no Worker script)
```

## How it builds

```text
pages/manifest.py ──┐
content/*.py ───────┼─> scripts/gen_site.py ─> site.py
site_config.py ─────┤                              │
theme.py ───────────┘                              v
                              components/render.py (called by every route)
                                                   │
                         arklight build site.py ───┘──> ARK/*.html
                                                   │
                         scripts/postbuild.py ─────┴──> sitemap.xml, robots.txt
```

`site.py` is generated because ARKlight reads route decorators statically, so routes
have to be written out literally. The manifest stays plain Python and is the only
place a route is ever declared. See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Design

The visual design is [Material You](https://m3.material.io) (Material Design 3):
Material's color-role system (`primary`/`surface`/`outline`/...), seeded from a
crimson tone taken from the official ARKlight mark rather than Material's stock
baseline purple, its shape scale (pill-shaped nav and buttons, 16px cards), and its
two-tier elevation shadows. All of it lives in `theme.py` as data: one `ROLES`
dict, applied once via `site.style_selector(...)` in `scripts/gen_site.py`, and not
scattered across the page content. Responsive behavior is mobile-first and mostly
intrinsic; see [`docs/RESPONSIVE.md`](docs/RESPONSIVE.md).

The favicon, apple-touch-icon and Open Graph image are all generated from the one
official logo, `assets/ARKlight-logo.png`. See [`docs/SEO.md`](docs/SEO.md) for how.

## Deploying

The site is plain static files, so it deploys anywhere that hosts static files. The
live site runs on Cloudflare Workers as static assets, with no Worker script and no
Node.js build step. [`wrangler.jsonc`](wrangler.jsonc) points at the `ARK/` output
directory and serves the site's own generated `404.html`. The dashboard settings the
config file cannot cover are in [`docs/DEPLOY-CLOUDFLARE.md`](docs/DEPLOY-CLOUDFLARE.md).

## Documentation

| Document | What it covers |
|---|---|
| [`docs/AUTHORING.md`](docs/AUTHORING.md) | How to add or edit a page |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Why `site.py` is generated, and the build flow |
| [`docs/SEO.md`](docs/SEO.md) | What is done, what is not, and what to verify once the site is hosted |
| [`docs/RESPONSIVE.md`](docs/RESPONSIVE.md) | Mobile-first layout techniques and where each rule lives |
| [`docs/DEPLOY-CLOUDFLARE.md`](docs/DEPLOY-CLOUDFLARE.md) | Git-connected, auto-deploy-on-push setup |
| [`docs/SVELTE-REFERENCE.md`](docs/SVELTE-REFERENCE.md) | What the `reference/` checkout actually is |

## Svelte reference

This site's page structure (home, tutorial, reference, examples) is modeled on the
Svelte v2 site. The `reference/` directory holds a shallow checkout of Svelte v2.16.1
for that purpose. It is a **layout model only**: none of its styling is used here.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

The Svelte v2.16.1 source in `reference/` is MIT licensed, and its own license file
is preserved in `reference/svelte-v2.16.1/LICENSE`.

## Known gaps (honest list)

* This is the core site only. It covers "what is it, how do I start, what are the
  rules, what are the limits" and nothing past that; it does not try to be a full
  docs site.
* The `examples/markdown-island` project uses Markdown authoring that, at the time
  of writing, is built against ARKlight's `alpha` channel rather than the pinned
  `main` release. See its [README](examples/markdown-island/README.md) and the
  `/examples/markdown-authoring` page for the full story.

## License

ARKlight.dev is the website for [ARKlight](https://github.com/ARKlight-Ecosystem/ARKlight).
Building it requires the ARKlight compiler, which is licensed under the
[GNU General Public License v3.0](https://github.com/ARKlight-Ecosystem/ARKlight/blob/main/LICENSE)
or later plus the ARKlight Additional Terms. 

ARKlight.dev itself is licensed under [MIT](https://github.com/ARKlight-Ecosystem/ARKlight.dev/blob/main/LICENSE)

**This site's output.** Under those terms, the HTML and CSS that `arklight build`
generates are not covered by the GPL. The one exception is `arklight.js`, ARKlight's
own runtime, which is copied into the output and must keep its "Generated by
ARKlight" comment.

**Logo.** `assets/ARKlight-logo.png` and the favicon, apple-touch-icon and Open Graph
images derived from it are not covered by the GPL grant. Displaying them verbatim is
welcome. Modifying them and distributing the result as "the ARKlight logo", or using
them in a way that implies endorsement by this project, is not covered by any license
granted here.

**Svelte reference.** MIT, as described [above](#svelte-reference).
