# CLAUDE.md — Awesome Mac

A community-curated list of high-quality macOS applications, maintained in four languages (English, Chinese, Japanese, Korean) and published as a static website, npm package, and Docker image.

**Upstream:** [jaywcjlove/awesome-mac](https://github.com/jaywcjlove/awesome-mac)
**Website:** https://jaywcjlove.github.io/awesome-mac

## Repository layout

```
README.md / README-zh.md / README-ja.md / README-ko.md   # Main app listings (4 languages)
command-line-apps.md / command-line-apps-*.md              # CLI tool listings
editor-plugin.md / editor-plugin-*.md                     # Editor plugin listings
build/ast.mjs          # Parses READMEs into JSON (dist/awesome-mac*.json)
build/feed.mjs         # Generates RSS feeds from git history (feed/*.xml)
dist/                  # Generated site output (gitignored)
feed/                  # RSS feed XML + Markdown (XML is auto-committed by CI)
docs/                  # CONTRIBUTING.md, CODE-OF-CONDUCT.md, PR template
.github/workflows/ci.yml  # CI/CD: build → deploy → npm publish → Docker push
idoc.yml               # Static site generator config
```

## Build and development

**Requirements:** Node.js 24

```bash
npm install            # Install dependencies
npm run build          # Generate static HTML site into dist/ (uses idoc)
npm run create:ast     # Parse READMEs into JSON files in dist/
npm run feed           # Generate RSS XML feeds from git history into feed/
npm start              # Runs build + create:ast together
npm run doc            # Dev server with live reload (idoc --watch)
```

**Key dependencies:** `idoc` (static site generator), `remark` + `remark-gfm` (Markdown AST parsing), `fs-extra`, `to-vfile`.

## CI/CD pipeline

Runs on push to `master` via GitHub Actions (`.github/workflows/ci.yml`):

1. `npm install` → `npm run build` → `npm run create:ast` → `npm run feed`
2. Auto-commits updated RSS feed XML files with `[skip ci]`
3. Deploys static site to GitHub Pages
4. Creates a git tag from `package.json` version, generates changelog, creates GitHub Release
5. Publishes to npm (`awesome-mac`) with provenance
6. Builds and pushes Docker image (`wcjiang/awesome-mac`)

There is also a legacy `.travis.yml` that runs `awesome_bot` for broken link checking.

## Entry format

Every app entry follows this pattern:

```markdown
* [App Name](https://app-url.com/) - One-sentence description. [![Open-Source Software][OSS Icon]](https://github.com/repo) ![Freeware][Freeware Icon] [![App Store][app-store Icon]](https://apps.apple.com/...)
```

Icon reference definitions are at the bottom of each README:
- `[OSS Icon]` — open-source software (links to repo)
- `[Freeware Icon]` — free to use
- `[app-store Icon]` — available on App Store
- `[Native Icon]` — native macOS app
- `[awesome-list Icon]` — links to another awesome list

## Content conventions

- **One-sentence descriptions** — brief, concrete, no marketing language
- **Alphabetical ordering** within each section
- **AP-style title-casing** for app names: `[App Name](link)`
- **`<!--start-->` / `<!--end-->` markers** delimit the parseable listing section (used by `build/ast.mjs`)
- **`<!--idoc:ignore:start-->` / `<!--idoc:ignore:end-->` markers** exclude the TOC from idoc processing
- **Strikethrough** (`~~url~~`) marks blocklisted piracy sites
- Categories use `##` headers; subcategories use `###`

## Multilingual sync

When adding or updating an entry, apply the change across all four language files:
- `README.md` (English)
- `README-zh.md` (Chinese)
- `README-ja.md` (Japanese)
- `README-ko.md` (Korean)

Each language file may have slightly different subsection structures — match the local section used in each document rather than assuming identical structure.

## Adding a new app

1. Identify the best category by searching existing READMEs for comparable apps.
2. Read the local context around the target section in each language file.
3. Add the entry in alphabetical order within the section.
4. Keep the description to one sentence — explain what the app does concisely.
5. Add appropriate icon markers (OSS, Freeware, App Store) matching the style of neighboring entries.
6. Sync the entry into all four language files.
7. Verify with `git diff` that only intended changes were made and the entry appears exactly once per file.

## Description style

Preferred patterns:
- "Open-source HTTP(S) debugging proxy for intercepting, inspecting, modifying, and replaying requests."
- "Open-source screen recorder and editor for polished demos, tutorials, and product videos."
- "Open-source tool for switching Git identities and managing SSH keys."

Avoid: feature lists, marketing phrasing, or stating "macOS app" unless necessary.

## Scope boundaries

- The main listing files are `README.md`, `README-zh.md`, `README-ja.md`, `README-ko.md`.
- `command-line-apps*.md` and `editor-plugin*.md` are separate companion documents.
- Curation edits should be narrowly scoped — don't rewrite neighboring entries or restructure unrelated content.
- The `build/` scripts, `feed/` output, and `dist/` directory are generated artifacts — don't edit them manually.

## Git conventions

- Default branch: `master`
- Commit messages for app additions: `Add AppName to CategoryName (#issue)`
- RSS feed auto-commits use: `chore: update RSS feeds [skip ci]`
- One PR per suggestion; search for duplicates first

## Issue templates

Located in `.github/ISSUE_TEMPLATE/`:
- `NEW_ADDITION_TO_LIST.yml` — suggest a new app
- `REMOVE_ITEM_FROM_LIST.yml` — request removal
- `bug_report.yml` — report a bug
- `feature_request.yml` — request a feature

PR template: `docs/PULL_REQUEST_TEMPLATE.md`
