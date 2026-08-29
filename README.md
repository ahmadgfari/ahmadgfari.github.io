# ahmadgfari.github.io

Personal capability page and portfolio. Single static HTML file, no build step.

## Files

- `index.html` - the entire page (inline CSS and JS)
- `assets/` - project imagery, copied from the live sites so the page has no third-party image dependency

## Deploy to GitHub Pages

1. Create a public repo named `ahmadgfari.github.io` (replace with your GitHub username).
2. Push these files to the `main` branch.
3. Repo -> Settings -> Pages -> Source: `Deploy from a branch`, Branch: `main`, folder: `/ (root)`.
4. The site is live at `https://<username>.github.io/` within a minute or two.

If the repo name is anything other than `<username>.github.io`, the site is served from
`https://<username>.github.io/<repo>/` instead. Update the `canonical` and `og:*` URLs in
`index.html` to match, or the social preview will point at the wrong address.

## Custom domain

Add a file named `CNAME` at the repo root containing only the domain, e.g. `ahmadghifari.com`,
then point a `CNAME` DNS record at `<username>.github.io`. Enable "Enforce HTTPS" in Pages settings
once the certificate is issued.

## Before you push

`CV_Ahmad_Ghifari_2026_Jun.pdf` sits in this directory. If it is committed, GitHub Pages
serves it publicly at `/CV_Ahmad_Ghifari_2026_Jun.pdf`, phone number included. The page itself
deliberately lists only email and LinkedIn. To keep it that way:

    echo 'CV_Ahmad_Ghifari_2026_Jun.pdf' > .gitignore

or move the PDF outside the repo.
