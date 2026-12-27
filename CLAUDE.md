# wfjm.github.io: Retro Computing Corner

Personal website, a Jekyll site hosted on GitHub Pages. Content is hand-written
HTML with Liquid. Every push to `master` goes live at https://wfjm.github.io/.

## Ground rules
- Never change the git state unless asked. This covers everything beyond
  editing files: `add`, `commit`, `push`, `stash`, `reset`, `checkout`, `mv`,
  `rm`, branches, tags. Read-only commands such as `status`, `diff` and `log`
  are fine.
- Don't edit existing posts in `_posts/` unless explicitly asked.
- `my.changedate`: set it to today's date when the content changes. Leave it
  alone for spelling, grammar and link fixes.
- Don't edit `tools/`, it holds third-party code (jQuery, Font Awesome).
- `about/hist_*.html` are local drafts ignored by git. Don't link to them.

## Build and check
```
bundle exec jekyll serve            # preview on http://localhost:4000/
bundle exec jekyll build -d <dir>   # build only, <dir> outside the repo
```
- The `github-pages` gem provides the same Jekyll 3.10 and Liquid 4 as the live
  site. Don't use Jekyll 4 features.
- With `JEKYLL_ENV=production` also set `PAGES_REPO_NWO=wfjm/wfjm.github.io`.
- `GitHub Metadata` warnings, also 403 rate limit ones, are harmless. They only
  leave `site.github` data empty (`404.html`, `debug/`).
- Build after each change to layouts, includes, `_config.yml` or front matter.
- Files and directories that must not be published go into `exclude` in
  `_config.yml`. Keep `Gemfile` and `Gemfile.lock` in that list.

## Structure
- `home/<project>/`: project pages for w11, 211bsd, ouxr, mvs
- `_posts/<category>/`: blog posts, `blogs/<category>/`: their index pages
- `_config.yml`: layout and post category by path, base URLs under `site.my`
- `_data/navbar.yml`: the sidebar and the order of the prev/next buttons
- `debug/`, `tests/`: Jekyll helper pages, published on purpose

## Conventions
- Custom front matter goes under `my:`. Larger tables are kept there as data
  and rendered with a Liquid loop, see `home/w11/proj/releases.html`.
- Links: use the base URLs in `site.my.*` (`w11.blob`, `bitsaver.pdp11`, ...)
  and root-relative paths (`/home/w11/`) within the site.
- Dead links: use `wbm-link.html` with a Wayback Machine snapshot.
- Figures: use `figbox-right.html`, picture files are under `downloads/`.
- Section headings on project pages have an id, as in `<h2 id="h_Releases">`.
- Later additions to a post go into a `<div class="notebox">` that starts with
  the date in bold.
- Keep lines at about 80 characters and follow the style of the file.

## Checklists
- New page: front matter with `title` and `my.changedate`, plus an entry in
  `_data/navbar.yml`.
- New post: `_posts/<category>/YYYY-MM-DD-title.html` with `title` and `tags`.
  Layout, category and URL come from `_config.yml`.
- New w11 release, both files are in `home/w11/proj/`:
  - `releases.html`: add the entry on top of `releases`, update `future`.
    `typ` is `ma` (major), `mi` (minor) or `no`, `com` is the full commit hash.
  - `statistics.html`: add the entry on top of `stat`. `tot` is files and lines
    at the tag, `dif` is `git diff --shortstat <previous tag> <tag>`, `vhd` and
    `lan` are lines per VHDL area and language, in table column order. The VHDL
    sum is in both, last in `vhd` and first in `lan`.
