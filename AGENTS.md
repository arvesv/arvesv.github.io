# AGENTS.md

## Git & Commit Guidelines

- **Default branch**: `master` (pushes to `master` trigger deployment to GitHub Pages).
- **Co-author trailer**: All commits created or assisted by Antigravity **must** include the co-author trailer:
  ```text
  Co-authored-by: Antigravity <antigravity@users.noreply.github.com>
  ```

## Project Overview

Personal blog (**Arve's Playground**, `https://www.arvesv.com/`) built with **Hugo Extended** and the **[PaperMod](https://github.com/adityatelange/hugo-PaperMod)** theme (tracked as a Git submodule in `themes/PaperMod`).

### Key Files & Directories

- `hugo.yaml`: Main Hugo configuration (`baseURL`, `params.socialIcons`, `params.mainSections`, menu items, and PaperMod flags).
- `content/posts/`: Blog posts. Newer posts are organized by year (e.g., `content/posts/2026/<slug>.md`).
- `content/*.md`: Standalone top-level pages (`about.md`, `archives.md`, `search.md`, `important-concepts-in-computing.md`).
- `layouts/`: Theme template overrides:
  - `layouts/list.html`: Overrides PaperMod's list layout so post card excerpts prefer explicit `summary` or `description` over auto-generated body summaries.
  - `layouts/_partials/templates/stylesheet.html`: Overrides PaperMod's cached stylesheet partial to inline the minified stylesheet and avoid a render-blocking CSS request.
  - `layouts/_partials/footer.html`: Custom footer partial showing the short Git commit SHA, UTC deploy timestamp, and cookie settings link.
  - `layouts/_partials/extend_footer.html`: GDPR cookie consent banner controlling PostHog analytics initialization.
  - `layouts/_partials/extend_head.html`: Injects custom `<head>` scripts (PostHog analytics, gated on cookie consent).
  - `layouts/_partials/home_info.html`: Custom PaperMod home intro card with the Cloudflare D1 page-view counter (`/api/counter`).
  - `layouts/_partials/comments.html`: Giscus comments widget with automatic light/dark theme syncing for PaperMod.
- `assets/css/extended/custom.css`: Custom PaperMod CSS extensions (bundled and inlined via `layouts/_partials/templates/stylesheet.html`), including distinct summary styling for `.post-single .post-description`.
- `cloudflare/`: Cloudflare Worker (`worker.js`), `wrangler.toml`, D1 database schema (`schema.sql`), and deployment guide (`README.md`) for `/api/counter`.
- `static/`: Static assets served at the site root (`images/`, favicons, `CNAME`).
- `.github/workflows/deploy.yml`: GitHub Actions workflow that installs the pinned Hugo Extended release (`HUGO_VERSION`), builds with `hugo --gc --minify`, and deploys to GitHub Pages.

## Content & Authoring Conventions

1. **Use Root-Relative Internal Links**:
   - Always link to other posts using root-relative paths with trailing slashes (e.g., `[link text](/posts/2026/moreai/)` or `[link text](/posts/specialitnetwork/)`), not relative paths like `../moreai`.
   - Why: `ShowFullTextinRSS: true` embeds post HTML directly into `/index.xml`, where relative links resolve against the site root and 404 in RSS readers.

2. **Avoid Duplicate `<h1>` Headings**:
   - PaperMod renders the frontmatter `title` as the page's `<h1>`.
   - Start markdown section headings at `##` (`<h2>`) or `###` (`<h3>`).

3. **Standalone Pages vs. Blog Posts**:
   - `params.mainSections` is restricted to `["posts"]`.
   - When adding or editing top-level standalone pages in `content/`, disable blog chrome and RSS indexing in frontmatter as needed:
     ```yaml
     ---
     title: "Page Title"
     comments: false
     ShowToc: false
     ShowReadingTime: false
     disableShare: true
     ShowBreadCrumbs: false
     hiddenInRss: true
     hiddenInHomeList: true
     ---
     ```

4. **Images & Static Assets**:
   - Place images in `static/images/` and reference them with root-relative paths (e.g., `![Alt text](/images/example.jpg)`).

5. **GitHub Actions Security**:
   - Reference third-party GitHub Actions in `.github/workflows/deploy.yml` by full semver tag and keep `.github/workflows/actions.lock` in sync via `gh actions-lock`.

## Local Development & Verification

- Clone/update submodules if `themes/PaperMod` is empty:
  ```bash
  git submodule update --init --recursive
  ```
- Preview locally (requires `hugo` extended):
  ```bash
  hugo server -D
  ```
- Production test build:
  ```bash
  hugo --gc --minify
  ```
