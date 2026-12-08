# Amir Reza Naderi Yaghouti: academic CV website

A static, single-page CV site. It uses plain HTML, CSS and a little JavaScript, has no build step, and works on GitHub Pages.

## Structure

| Path | What it is |
|------|------------|
| `index.html` | English page. Edit About, Experience, Education, Skills and Contact here directly. |
| `de/index.html` | German page (same structure). When you change `index.html`, make the same change here. |
| `data/site.json` | The site's public address, used for Google (canonical links, sitemap). |
| `sitemap.xml`, `robots.txt` | Generated for search engines. Don't edit by hand. |
| `publications/<title>/` | One generated page per published paper, with the `citation_*` tags Google Scholar reads and schema.org data. Don't edit by hand. An optional `"abstract"` field in `data/publications.json` adds an abstract to the page; `"slug"` changes its address. |
| `assets/img/og-image.png` | The 1200×630 preview image shown when the site is shared on LinkedIn, X or WhatsApp. |
| `404.html` | Shown for addresses that don't exist (also old links from the domain's previous owner); not indexed by Google. |
| `assets/img/profile.jpg` | Your photo (portrait orientation, about 800×1000 px). |
| `favicon.*`, `apple-touch-icon.png`, `icon-512.png`, `site.webmanifest` | The site icon (navy "AN" monogram) shown in browser tabs and next to the site in Google results. |
| `assets/cv/Amir-Reza-Naderi-Yaghouti-CV.pdf` | The CV behind the **Download CV** buttons. Replace the file, keeping the same name, to update it. |
| `data/publications.json` | Publications list, synced from Google Scholar. Optional per paper: `"doi"` adds a DOI button, `"status": "under_review"` marks it as under review, and `"topics"` (e.g. `["liver", "classification"]`) overrides the automatic topic tags used by the publication filter. |
| `data/news.json` | News items. Add your own entries at the top; paper announcements are added automatically. |
| `scripts/update_site.py` | Fetches Google Scholar and renders the publications, news and metrics into `index.html`. |
| `.github/workflows/update-publications.yml` | Runs the script four times a day (Google Scholar often blocks single attempts), and when you click **Run workflow**. |

The sections between `<!-- AUTO:... -->` markers in `index.html` are generated. Don't edit them by hand.

## How automatic publications work

1. Four times a day a GitHub Action opens your Google Scholar profile (`WmUoRTsAAAAJ`).
2. Any paper that isn't already in `data/publications.json` is added. A **"New paper"** item is also added to the top of `data/news.json`.
3. Citation count, h-index and i10-index are refreshed.
4. The action commits the changes, and GitHub Pages republishes the site.

The first sync imports your existing papers without creating News items, so older papers don't flood the News section.

Google Scholar sometimes blocks automated requests from GitHub's servers. If the Action log shows `could not fetch Google Scholar`, the site keeps its current data. To make syncing reliable:

1. Create a free account at [serpapi.com](https://serpapi.com) (250 searches/month; four runs a day use about 120).
2. In the repo, go to **Settings → Secrets and variables → Actions** and add a secret named `SERPAPI_KEY`.

## Visitor counter and email reports

Visits are counted with [GoatCounter](https://www.goatcounter.com) (no cookies, no personal data; country, page and referrer only). The site code is `goatcounter` in `data/site.json`; the dashboard is at `https://<code>.goatcounter.com`.

`.github/workflows/visit-report.yml` checks every 30 minutes and emails a report each time the site passes another 10 visits, with the countries of the new visitors. It needs these repository secrets (**Settings → Secrets and variables → Actions**):

| Secret | Value |
|--------|-------|
| `GOATCOUNTER_TOKEN` | GoatCounter API token with *Read statistics* permission |
| `MAIL_USERNAME` | The Gmail address that sends the report |
| `MAIL_PASSWORD` | A Gmail *app password* (https://myaccount.google.com/apppasswords), not the normal password |
| `MAIL_TO` | Optional: where to send the report (defaults to `MAIL_USERNAME`) |

## Adding a news item by hand

Add an entry to the top of `data/news.json`:

```json
{ "date": "2026-09", "text": "Presented my work at ARVO 2026.", "link": "https://..." }
```

`date` can be `YYYY-MM` or `YYYY`, and `link` is optional. `type` (`talk`, `poster`, `paper`, `milestone` or `review`) adds a small label. Add `"text_de"` for the German page; without it, the English text is shown there too. When you push, the Action re-renders the page. You can also run it locally:

```bash
python3 scripts/update_site.py          # re-render only
python3 scripts/update_site.py --fetch  # fetch Scholar, then re-render
```

## Publishing on GitHub Pages

1. Go to **Settings → Pages → Build and deployment**.
2. Under **Source**, choose **Deploy from a branch**. Pick the repository's default branch and **/ (root)**, then save.
3. After about a minute the site is live at `https://amirnaderi.com/` (custom domain from `CNAME`).

## Languages

The English page is at `/` and the German page at `/de/`. The **DE / EN** button in the header switches between them and remembers the choice, so returning visitors land on their language. Each language is a real page, so Google indexes both and shows German searchers the German version (`hreflang` tags).

## Google (SEO)

Each page includes:
- a title and description with both **Amir Reza Naderi Yaghouti** and **Amir Naderi**
- `schema.org` Person data (name variants, affiliations, profiles, papers), which Google uses to understand who the page is about
- canonical and `hreflang` links, Open Graph and Twitter preview tags, plus `sitemap.xml` and `robots.txt`
- `rel="me"` on the profile links (LinkedIn, Scholar, ORCID, ResearchGate, GitHub), which marks them as the same person
- a page per paper (see `publications/`), so searches for a paper title together with your name can lead to your site

These steps help most after the site is live:
1. **Google Search Console:** open https://search.google.com/search-console, add the site URL as a *URL prefix* property, and verify it with the *HTML tag* method. Put that tag in the `<head>` of `index.html`, or ask Claude to. Then submit `sitemap.xml` under **Sitemaps** and click **Request indexing**.
2. **Link to the site from your profiles.** Add it to your LinkedIn contact info, GitHub profile, Google Scholar homepage field and ResearchGate. Links from these high-authority sites are the biggest ranking signal for a personal name.
3. The site uses the custom domain **amirnaderi.com** (see `CNAME`). If the domain ever changes, update `data/site.json` and run `python3 scripts/update_site.py`.

## Local preview

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
