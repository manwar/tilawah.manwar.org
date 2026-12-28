# Tilawah website

Promotional site for **Tilawah**, an Android app that plays a chosen surah of the
Quran at a set time, daily or weekly, or on demand.

Live at <https://tilawah.manwar.org>

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page: features, how it works, surah list |
| `privacy.html` | Privacy policy for the app and this site |
| `style.css` | Shared styles for both pages |
| `images/` | App screenshots |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Serves the files as they are, without Jekyll |

The site is plain HTML and CSS, with a little inline JavaScript for the
back-to-top button. There is no build step.

## Preview locally

Open `index.html` in a browser.

## Publish

GitHub Pages serves the `main` branch from the repository root, so pushing
publishes:

```sh
git add .
git commit -m "Describe the change"
git push
```

## Hosting

- **GitHub:** Settings > Pages, deploy from `main`, `/ (root)`, custom domain
  `tilawah.manwar.org`, Enforce HTTPS.
- **Cloudflare DNS:** `CNAME` record `tilawah` pointing to `manwar.github.io`,
  set to **DNS only**.

## Keeping it up to date

- **Surahs:** match the list in `index.html` to those shipped in the app.
- **Screenshots:** replace the files in `images/`, keeping the same names. Phone
  shots (`phone-*`) are 540 x 1212 and tablet shots (`tablet-*`) 1280 x 800; for
  another size, update `width` and `height` in `index.html`.
- **Privacy policy:** update `privacy.html` and its date whenever the app's
  handling of data changes.
- **Release:** remove the "Join the test" section and point the top button at the
  Google Play listing.
