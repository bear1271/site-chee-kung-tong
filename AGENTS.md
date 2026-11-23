# Repository maintenance

This repository maintains the public research catalogue and its reproducible static release.

- Treat `site/candidate/` as editable interface source and `site/dist/` as the published output. Rebuild with `npm run build` and verify with `npm run check`.
- Preserve archival wording, original character forms, source categories, and stable record IDs. Keep source evidence distinct from interpretations and mark uncertainty explicitly.
- Keep source workbooks, unpublished images, database snapshots, historical working files, credentials, and internal notes outside the tracked public release. Never force-add ignored local materials. Review the staged diff for disclosure and data rights before publishing.
- Run `npm ci`, `npx playwright install chromium`, and `npm test` before release. For changes to historical-place data or schemas, also run the Python validation and tests described in `README.md`.
- Keep data attribution and licensing in `DATA-RIGHTS.md` and `THIRD_PARTY_NOTICES.md` accurate. Do not expand the public data release without confirming permission.
- Avoid unrelated changes to data, dependencies, or generated files. Use `git status` and review the diff before committing.
