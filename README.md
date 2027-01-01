# backlogue-site

Homepage and legal pages for the Backlogue Android app, served by GitHub Pages from `main` (root).

- `/` homepage, styled by `assets/home.css` on top of `assets/site.css`
- `/privacy/` privacy policy
- `/delete-data/` how to delete your data
- `/terms/` terms of service
- `/credits/` credits for every service the app uses (the app's Data sources screen links here)

Plain HTML and CSS, no build step, no scripts, no tracking. Fonts (Inter, Sora) are self-hosted under the SIL Open Font License (see `assets/fonts/`).

To edit a page, change its `index.html` and push to `main`. Update the effective date at the top when the wording changes.

Homepage pictures (`assets/home/`) are real app screens from `store-screenshots/` in the app repo, without captions, saved as 740 px wide WebP. On launch day, swap the two "Coming Soon to Google Play" lines in `index.html` for the link in the comment under each.
