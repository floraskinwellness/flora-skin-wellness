# Flora Skin Wellness website

One-page static site on GitHub Pages, custom domain www.floraskinwellness.com (keep the `CNAME` file).

## Branches and previews

- `.github/workflows/pages.yml` builds one Pages site from two branches:
  - `main` -> `/` (live).
  - `staging` -> `/<STAGING_PATH>/` (repo secret; `/staging/` if unset). Every staging page gets noindex, a "PREVIEW" pill, and root-relative links rewritten into the folder. CNAME, robots.txt and sitemap.xml are left out of it.
- Work on `staging` first so Jay can check the preview, then open a PR from `staging` (or a branch matching it) into `main`. Changes reach `main` only through a PR Jay approves.
- If several changes are in flight, `staging` shows whatever was pushed last. Say which change the preview shows.
