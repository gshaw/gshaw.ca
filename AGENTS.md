# Agent Notes

Background for AI agents working in this repo.

## What this is

The personal site of Gerry Shaw, live at [gshaw.ca](https://gshaw.ca). A Hugo site
served by a Cloudflare Worker (`gshaw-ca`) that has no script, only the built files. It exists to introduce Gerry
and his apps to people, search engines, and AI agents.

**The repo and the site are both public.** Anything committed here is published. Keep
private notes, credentials, and personal context out of tracked files.

## Guiding principle

Keep it minimal. Prefer removing over adding. Don't introduce files, themes, Hugo modules,
build steps, or config unless asked — a smaller site is the goal, not a more capable one.

There is no theme and no Hugo module: every template is in `layouts/`. Adding either is a
real change to the project's shape; ask first.

## Commands

```sh
mise run dev       # https://gs.dev.gshaw.ca, hugo on :4030 with live reload
mise run check     # build + spell + markdownlint + internal links
mise run deploy    # site deploy: guard, check, wait for the build, verify
mise run verify    # curl the live site
mise run deploy-status  # site status: is main live?
```

**The dev URL is `https://gs.dev.gshaw.ca`**, on the Mac and the phone over the tailnet.
Caddy on lagoon forwards it to :4030, so give Gerry that URL to try a branch, never a
`ts.net` address or a port. One server owns it: `devhost serve gs`, run from your
checkout, stops whatever holds :4030 and runs the dev task there as a launchd job that
outlives your session (a background command stops at 2 hours). `devhost stop gs` ends it.
How it works: Workshop's `Tooling/one-dev-url.md`.

**Read the counts, not just the exit code.** lychee prints `N OK` and cspell prints
`Files checked: N`. A green run over zero files checked nothing.

Hugo and the check tools (cspell, markdownlint-cli2, lychee) are pinned in `.mise.toml`.
The build runs with `--panicOnWarning`, so a deprecation warning fails it rather than
scrolling past.

## Deploys

Workers Builds builds every push. `main` runs `hugo` and `wrangler deploy` to
production; any other branch runs `wrangler preview`, which gives it a Preview URL
(`https://<branch>-gshaw-ca.gerry-shaw.workers.dev`) and a comment on its PR.
`wrangler.jsonc` serves `public/` with no script. The two build triggers each set
`HUGO_VERSION`, so a Hugo bump means changing `.mise.toml` and both triggers together.

**Every change lands through a PR, squash-merged** (2026-11-21). Never push to `main`.
Branch, open the PR, and Workers Builds comments its Preview URL. `gh pr merge --squash`
is the deploy, since Workers Builds deploys every push to `main`. Then pull `main` and
run `mise run deploy`, which runs `site deploy gshaw-ca`. `site` is dotfiles' command
(`~/.local/bin/site`), so the task only runs on Gerry's Mac. Its guard refuses unless the
checkout is clean and is `main` level with `origin/main`, or a detached HEAD at
`origin/main`, as in a scratch worktree of the commit. Then it runs `check`, waits for the
"Workers Builds: gshaw-ca" check run on the commit and runs `verify`. `mise run
deploy-status` is `site status gshaw-ca`. It never pushes. The wider rule and the list of sites are in
[Workshop's deploy note](https://github.com/gshaw/Workshop/blob/main/Tooling/deploy.md).

Bunter deploys with `mise run deploy` after the merge, from a clean `main` or a detached
worktree of `origin/main`.

GitHub Actions runs `mise run -c check` on pushes and PRs; it doesn't block Cloudflare.

Suppress a check inline, with a reason, in the file that provoked it
(`<!-- cspell:ignore word -->`). Move a word to `cspell.config.yaml` only once a second file
needs it.

## Layout

- `content/_index.md` — homepage. `{{< cards apps >}}` lists `data/apps.yml`;
  `{{< cards links >}}` lists the `links:` in the page's own front matter.
- `content/books/_index.md` → `/books/`. `{{< books >}}` lists `data/books.yml`
  (hand-curated favorites, each with a Goodreads `id` used for both the cover image in
  `static/books/` and the outbound link), newest `date` first. A book's `notes:` is the
  path of a notes page about it (`/books/passionate-marriage`), linked as "Read my notes →" on its card; the
  build fails if no page is there. Notes pages are files in `content/books/`.
- `content/recipes/` — one file per recipe. `/recipes/` lists every file there; there is
  no index to update. Photos are in `static/recipes/`. See "Adding a recipe" below.
- `content/resume.md` → `/resume/`.
- `static/` is published as it is: CSS, icons, book covers, recipe photos, and the images
  in `aedsim/`, `birdsnearme/`, `littlefaker/`, `qr/` and `onnav/` used elsewhere.
  `static/_redirects` sends `/landnav/`, `/idefibrillate/` and `/littlefaker/` to the apps'
  own sites with a 301, and the old `/pm/` to its notes page under `/books/`.
- `layouts/`: `baseof.html` is the page shell; `_partials/head.html` builds the
  description, canonical and Open Graph tags from `description`/`summary`. `og:image` is
  the page's `ogimage` or a recipe's picture, placeholder or not; a page with neither gets
  none, so iMessage shows its compact card. A page's `icon` replaces the
  `apple-touch-icon` that compact card shows. `404.html` is the not-found page.
- `public/` is build output and `resources/` Hugo's image cache; both are gitignored.

Hugo doesn't run template code inside Markdown files: a loop over data goes in a
shortcode in `layouts/_shortcodes/`, called from the page.

### Hugo gotchas

Each of these cost time on 2026-10-01, the day the site moved to Hugo.

- **`sort` skips silently on a nil value.** One book without a `date:` left the whole list
  unsorted, with no error. `books.html` sorts the dated books and appends the rest.
- **An empty `define` doesn't override a block.** `{{ define "header" }}{{ end }}`
  is ignored and the default renders. Put a comment in it.
- **Raw HTML ends at a blank line.** A blank line inside a `<div>` in Markdown wraps what
  follows in a `<p>`. Keep raw HTML blocks free of blank lines.
- **A link with spaces needs angle brackets**: `[text](<mailto:x?subject=A B>)`.

## Adding a recipe

Create one file in `content/recipes/`. Nothing else needs editing: `/recipes/` lists every
file in that folder.

```markdown
---
title: Quick-Glazed Carrots
summary: Tender carrots simmered until glossy, then finished with lemon and herbs.
tags:
  - side
  - vegetarian
takes: 25 minutes
makes: 4 servings
picture:
  title: Pottery by Jesse Weise
  filename: pottery.jpg
  placeholder: true
---

### Ingredients

- 1 lb carrots, cut into coins or sticks
- 1 tablespoon extra-virgin olive oil

### Steps

1. Put the carrots and oil in a small saucepan with the liquid and bring to a boil.

2. Cover, lower the heat, and simmer until tender.

### Variations

- Orange and Ginger: add grated fresh ginger at the start and use orange juice as the liquid.

Source: [How to Cook Everything, Mark Bittman](https://www.goodreads.com/book/show/202814)
```

Field notes:

- `takes` and `makes` are free text, rendered as-is in the line beneath the title alongside
  the tags. Nothing parses them.
- `picture.filename` is an image in `static/recipes/`; `picture.title` is its alt text and
  caption. The layouts resize it to WebP. `placeholder: true` means there's no real photo
  of the dish yet: the recipe page and its index card skip the picture, but `og:image`
  still uses it, so a shared recipe always shows a picture.
- `### Variations` and the trailing `Source:` line are conventions across the existing
  recipes, not requirements.

### Recipe checklists

`layouts/recipes/page.html` runs a script that turns the lists under the `### Ingredients`
and `### Steps` headings into tappable checklists, for cooking from a phone. It matches
the headings' ids, `ingredients` and `steps`, so renaming them silently disables the
feature, with no build error.

## Deliberate decisions — don't "fix" these

Each of these looks like an oversight and isn't. Leave them alone unless asked directly.

- **No `robots.txt`.** A missing robots.txt already means unrestricted crawling, so an
  allow-all file would add nothing. The site is intentionally open to search and AI crawlers.
- **No `sitemap.xml`.** At roughly 30 well-linked pages, a sitemap adds no discoverability
  and would be one more thing to keep in sync.
- **No blog and no feed** (2026-11-22). The writing here is small pages like the book
  notes, not dated posts, so `/articles/` and `/feed.xml` were removed. A feed can come
  back once there are new pages worth announcing.
