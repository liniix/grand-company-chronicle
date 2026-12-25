# Grand Company Chronicle

This is a static GitHub Pages site. The published checklist is read-only and loads its state from `progress.json` in the same repository. There is no database account or sign-in for readers.

## Publish the page

1. Put these files in a GitHub repository: `grand_company.html`, `progress.json`, and `.github/workflows/pages.yml`.
2. Push the files to the repository's `main` branch.
3. In **Settings → Pages → Build and deployment**, select **GitHub Actions**.
4. After the workflow succeeds, open the Pages site URL ending in `/grand_company.html`.

The workflow republishes the static files after every push to `main`. The GitHub repository is the source of truth. Anyone can read the published progress; only someone with write access to the repository can publish a change.

## Update checklist progress

1. Open the published page with `?edit=1` appended, for example `https://YOUR-NAME.github.io/YOUR-REPOSITORY/grand_company.html?edit=1`.
2. Check or uncheck boxes. Edit mode saves a draft in that browser only; it does not change the live page.
3. Choose **Download progress.json**. This downloads a replacement data file.
4. Replace the repository's existing `progress.json` with the downloaded file, then commit and push that change.
5. Wait for the Pages workflow to finish and reload the ordinary page URL without `?edit=1`.

The edit-mode URL is not a password or security control. Anyone can make a private draft in their own browser, but drafts have no effect on the public page. The published state changes only when a `progress.json` update is pushed to the repository.

## Existing browser progress

The old version stored progress in `localStorage` under `grand-company-chronicle-v3`. That data remains in the browser where it was created. Open the old page in edit mode, if the old local data is still there, and export progress before switching versions; otherwise the initial `progress.json` starts with no completed tasks.

## Local preview

Browsers may block `fetch()` from a `file://` URL. Preview from a local static web server, or use the published GitHub Pages URL. For the normal public page, do not include `?edit=1`.
