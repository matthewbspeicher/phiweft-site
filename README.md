# PhiWeft site

The PhiWeft one-page site. Plain static files: HTML, one stylesheet, no JavaScript, no build step, no backend, no form, no tracking. (The page head holds one `application/ld+json` block; that is structured data for search engines, not a script that runs.)

**Status: live at https://phiweft.com since 2026-11-25, served by GitHub Pages from this public repository. First published 2026-11-23.**

## Layout

```
public/            everything a web server needs; copy this folder as-is
  index.html       the page and its copy
  404.html         shown for any address that does not exist
  css/site.css     all styles (palette and spacing tokens at the top; dark-mode values right below them)
  fonts/           Archivo variable font (Latin, Latin Extended) and its license
  img/             logo mark used in the header (plus a brightened copy for dark mode), and the 1200x630 image used in link previews
  favicon-32.png, apple-touch-icon.png   browser and home-screen icons
  phiweft-readiness-review.pdf   one-page scope, linked from the readiness review section
  robots.txt       allows crawlers and points to the sitemap
  sitemap.xml      lists the one page for search engines
README.md          this file (not served)
brand/logo/        logo PNGs on a transparent background, and the original image (not served)
brand/one-pager/   source page for the readiness review PDF (not served)
brand/linkedin/    LinkedIn cover images, their source pages, and a brightened mark for navy backgrounds (not served)
.github/workflows/pages.yml   manual-only publish to GitHub Pages
```

Links inside `index.html` are relative. The canonical link, the link-preview tags, the sitemap and `404.html` use `https://phiweft.com/` or root-relative paths, so those assume the site is served from the root of that domain.

The page makes no third-party requests. The Archivo typeface is self-hosted in `public/fonts/` under the SIL Open Font License (`public/fonts/OFL.txt`); the files came from Google Fonts (Archivo v25).

## Rebuilding the one-page PDF

The PDF repeats copy from `public/index.html`. If the readiness review wording changes, edit `brand/one-pager/readiness-review.html` to match and rebuild it with Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer --allow-file-access-from-files --print-to-pdf=public/phiweft-readiness-review.pdf "file://$PWD/brand/one-pager/readiness-review.html"
```

## Rebuilding the LinkedIn covers

The two covers in `brand/linkedin/` were uploaded to LinkedIn on 2026-11-30: `cover-profile.html` (1584x396) for the owner's profile and `cover-page.html` (1128x191) for the PhiWeft page. Each PNG is exported at twice that size. To rebuild one after editing its source page, run this from `brand/linkedin/`, changing the size and file names for the page cover:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --allow-file-access-from-files --force-device-scale-factor=2 --window-size=1584,396 --screenshot=phiweft-linkedin-cover-profile.png "file://$PWD/cover-profile.html"
```

## Preview locally

```bash
python3 -m http.server 4173 --bind 127.0.0.1 --directory public
```

Then open http://localhost:4173. The server listens on this machine only.

## Hosting: GitHub Pages

The site is published to GitHub Pages from the `public/` folder. The repository was made public on 2026-11-23, so the plan question below no longer applies; it is kept for the record.

### Two things that were open before publishing

**1. The GitHub plan allows Pages from this private repository.**

GitHub's documentation says that if the account owning the repository is on GitHub Free, the repository must be public to use Pages, and it lists Pages in private repositories under GitHub Pro. The plan of the account that owns this repository has not been confirmed. To check:

- Sign in as the repository owner and look at the current plan in the account's billing settings (expected at https://github.com/settings/billing; that address was not checked against the docs).
- Or open the repository's Settings, then Pages. If the "Build and deployment" options are not offered there, the plan does not cover it.

Sources: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site and https://docs.github.com/en/get-started/learning-about-github/githubs-plans

If the plan does not cover it, that is a blocker: decide between upgrading the plan and making the repository public. Do not change visibility as a side effect of publishing.

**2. The site fits GitHub's rules for Pages.**

Read https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits. The relevant rule says Pages may not be used as free hosting to run an online business, an e-commerce site, or a site primarily directed at commercial transactions or software as a service. This site is a one-page brochure with an email link: no sales, payments, accounts or hosted software. That reading suggests it fits, but the page does not mention brochure or consulting sites either way, so the call is the owner's. GitHub Support can confirm in writing if wanted. The size and traffic limits (1 GB site, 100 GB a month) are far above what this site uses.

### Publishing steps

1. In the repository settings, set Pages to build from GitHub Actions.
2. Run the "Publish to GitHub Pages" workflow by hand (`.github/workflows/pages.yml`). It only ever runs manually (first run 2026-11-23; run it again after each change to `public/`), and it refuses to publish if it finds draft markers in the page or a blanket `Disallow` in `robots.txt`.
3. Custom domain: `phiweft.com` is set in the Pages settings (not as a `CNAME` file, because the site deploys from GitHub Actions). See "Domain and DNS" below.
4. Load the live site and check the page, the fonts and the contact link.

## Launch checklist

- [x] Contact method: `matthew@phiweft.com` as a `mailto:` link. Mailbox verified by the owner: sending and replying tested in both directions.
- [x] Footer: `© 2026 PhiWeft, LLC`. No address, EIN or filing number.
- [x] Draft banner removed, "(draft)" removed from the page title.
- [x] `noindex` meta tag removed and `robots.txt` set to allow crawlers.
- [x] Example section is labeled as an illustrative scope, not past PhiWeft work. No client names, logos or third-party product material.
- [x] Owner sign-off on the copy, including the founder bio and service claims (approved 2026-11-23).
- [x] GitHub plan: no longer needed. The owner made the repository public on 2026-11-23.
- [x] GitHub Pages usage rules (see above): the owner chose to publish on 2026-11-23.
- [x] Published and checked live: page, stylesheet, fonts, icons and logo all load; nothing outside `public/` is served.
- [x] Domain and DNS: `phiweft.com` connected on 2026-11-25 with HTTPS enforced (see below).
- [x] Owner sign-off on the added content (2026-11-30): the "Works with" list, the sample record, "How an engagement works", the time-zone line in the bio and the one-page PDF.
- [x] Google Search Console (2026-11-30): `phiweft.com` added as a Domain property under the owner's Google account and verified by DNS. `sitemap.xml` submitted and read successfully, and indexing requested for the home page.
- [x] Test email at `matthew@phiweft.com` after the DNS change: the owner confirmed on 2026-11-30 that sending and replying both work.

## Domain and DNS

`phiweft.com` is registered at Porkbun and uses Porkbun's nameservers. Set up on 2026-11-25:

- The domain is verified for GitHub Pages on the owner's GitHub account. The `_github-pages-challenge-matthewbspeicher` TXT record must stay in DNS, or the verification lapses.
- Website records: four `A` records on the bare domain (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and a `CNAME` for `www` to `matthewbspeicher.github.io`.
- Removed: Porkbun's parking records, an `ALIAS` on the bare domain and a wildcard `CNAME` (`*.phiweft.com`), both to `uixie.porkbun.com`. Do not add a wildcard pointing at GitHub Pages; GitHub warns it lets others claim subdomains.
- Left untouched: the Zoho mail records (three `MX`, the SPF and `zoho-verification` `TXT` records, the `zmail._domainkey` DKIM record) and two `_acme-challenge` `TXT` records that were already there.
- Added 2026-11-30: a DMARC record, `_dmarc` `TXT` `v=DMARC1; p=none;`. It is monitor-only and has no reporting address.
- Added 2026-11-30: a `google-site-verification` `TXT` record on the bare domain. It proves ownership to Google Search Console and must stay in DNS, or the verification lapses.
- GitHub issues and renews the certificate (covers `phiweft.com` and `www.phiweft.com`). "Enforce HTTPS" is on.
- `www.phiweft.com` and the old `matthewbspeicher.github.io/phiweft-site/` address both redirect to `https://phiweft.com/`.
