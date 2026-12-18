# SEO audit – amirnaderi.com

Date: 18 December 2026
Goal: show up on Google page 1 for **"Amir Reza Naderi Yaghouti"** (today: page 3).

How this was done: the claude-seo plugin is switched on in `.claude/settings.json`, but it did not
load in this session (it was never installed). So the audit was done by hand. I downloaded the live pages
(`/`, `/de/`, a paper page, `robots.txt`, `sitemap.xml`, the old Persian URLs and a made-up URL) and
checked them, and I measured page speed in a headless browser set up to act like a slow phone.
Google's own PageSpeed tool could not be used (its free daily limit was used up), and the ORCID and
GitHub profile pages could not be reached from this machine.

---

## Summary in one paragraph

The website itself is in very good shape. The title, headings, structured data ("schema"), language
links, sitemap and speed are all done well. **The main reason you are on page 3 is not the code.** It is
(1) the domain's history: Google still links this address with the previous owner's Persian
marketing pages, and (2) not enough trusted websites point to amirnaderi.com and say "this is Amir Reza
Naderi Yaghouti". Most of the useful work is in the "What only you can do" section below.

---

## What is already fine (no action needed)

| Area | What I found |
|---|---|
| Page title | `Amir Reza Naderi Yaghouti – AI in Medicine Researcher`. Your full name comes first. This is ideal. |
| Main heading (H1) | Exactly your full name. There is one H1 per page. Good. |
| Description | It has your full name, "Amir Naderi", your fellowship and both universities. Good length. |
| Name on the page | Your full name appears 13 times in about 1,500 words. That is natural, not spammy. |
| Structured data (JSON-LD) | A full `Person` entry: other spellings of your name, ORCID, links to Scholar, LinkedIn, ResearchGate, GitHub and Kaggle, both universities, your fellowship and your papers. This is exactly what Google uses to understand who a person is. |
| Paper pages | Each one has Google Scholar `citation_*` tags, `ScholarlyArticle` data, breadcrumbs and a link back home. |
| English / German | `hreflang` links are correct both ways, and there is an `x-default`. The German page has its own title and description. |
| Canonical URLs | Correct on every page that was checked. |
| Sitemap & robots.txt | The sitemap lists all 6 pages, with language links and the profile photo. robots.txt allows everything except `/scripts/` and `/.claude/`, and it points to the sitemap. |
| `www` | `www.amirnaderi.com` sends visitors to `amirnaderi.com` permanently (301). Good. |
| Old Persian pages | `/academy/`, `/digital-marketing-consultant/` and any other unknown URL now give a real **404** with `noindex`. This is the correct signal. Google will drop them over time. |
| Speed (Core Web Vitals) | On a simulated slow phone: page shows in about 0.9 s, largest image in about 1.0 s, and no layout jumping (CLS 0). The home page is only about 45 KB. Excellent. |
| Images | They have alt text with your name, set width and height, and lazy loading for the logos. |
| Search Console | The Google verification tag is on the home page. |

---

## What to fix in the code (in order of importance)

None of these are urgent. The site is not being held back by its code. The generated parts live in
`scripts/update_site.py` and `data/*.json`, so make the changes there and not in the HTML.

1. **Paper pages are thin (about 150 words each).** They show only the title, authors and a citation.
   The script already supports an `abstract` field (it adds an "Abstract" section and puts it in the
   schema), but none of the papers in `data/publications.json` has one. Add a 2–4 sentence summary for
   each paper, in your own words. Pasting the publisher's exact abstract is weaker, because Google sees
   it as duplicate content. This gives Google more text that links your name to your research topics.
   *Effort: data only, no code change.*

2. **Add `dateModified` to the `ProfilePage` data** in `render_head()` (use the date the content last
   changed). Google's ProfilePage guidelines recommend it. *Small change.*

3. **Sitemap dates:** every page gets the same `lastmod` date whenever anything on the site changes
   (`write_sitemap_and_robots()`). It is better to give each paper page its own date and change it only
   when that page changes. Google trusts accurate dates more. *Small change, low impact.*

4. **Kaggle** is listed in the schema `sameAs` but is not a visible link on the page. Either show it in
   the contact/links area or remove it from the schema, so the two match. *Tiny change.*

5. Optional: add a short `"description"` line to the `Person` schema (one sentence, like the meta
   description). *Tiny change.*

**Do NOT** block the old Persian URLs in `robots.txt`. If Google cannot visit them, it cannot see that
they are 404, and they would stay in the results longer.

---

## What only you can do (this matters most)

### A. Google Search Console (search.google.com/search-console)

1. **Use a "Domain" property** for `amirnaderi.com`, verified through your domain registrar's DNS. The
   meta tag is already there for a URL-prefix property. A Domain property also covers `http://` and
   `www.`
2. **Sitemaps:** submit `https://amirnaderi.com/sitemap.xml` and check that it says "Success".
3. **URL Inspection:** inspect `https://amirnaderi.com/` and `https://amirnaderi.com/de/`, then click
   **Request indexing**. Do the same for the 4 paper pages.
4. **Removals → New request → "Remove all URLs with this prefix"** for each old Persian section you know
   about (for example `https://amirnaderi.com/academy/` and
   `https://amirnaderi.com/digital-marketing-consultant/`). To find the rest, search Google for
   `site:amirnaderi.com`, and check *Pages → Not found (404)* in Search Console. The removal lasts about 6
   months. By then Google will have dropped the 404 pages for good.
5. **Check "Manual actions" and "Security issues"**, since the domain had a previous owner. Both should
   say "No issues detected". If there is a manual action, ask for a review and explain that the domain
   has a new owner.
6. In **Links**, look at which websites link to you. If you see spammy Persian marketing sites from the
   previous owner, you can usually ignore them. Use the Disavow tool only if there is a manual action.

### B. GitHub Pages setting

- **Turn on "Enforce HTTPS"** (repository → Settings → Pages). Right now `http://amirnaderi.com/` shows the
  page without sending visitors to `https://`. That creates a second copy of the site. Canonical tags
  limit the damage, but this checkbox fixes it properly.

### C. Links from your own profiles (biggest ranking boost for a name)

Google decides who "Amir Reza Naderi Yaghouti" is by looking at trusted profiles that all point to the
same website. Put **`https://amirnaderi.com`** in the website or homepage field of each of these, and use
the full name "Amir Reza Naderi Yaghouti" wherever you can:

- [ ] **Google Scholar** → Edit profile → "Homepage". This is the most important one.
- [ ] **ORCID** → "Websites & social links"
- [ ] **LinkedIn** → Contact info → Website (type: "Personal"). Also add it to your headline or the
      Featured section.
- [ ] **ResearchGate** → Info → Website
- [ ] **GitHub** profile → Website. You could also pin a profile README that links to the site.
- [ ] **Kaggle** profile → Website
- [ ] **EGRET+ project page** (egret-aaa.eu/project-9/): ask them to link your name to amirnaderi.com
- [ ] **OVGU Magdeburg and University of Groningen staff/PhD pages**: ask for a profile page that links
      to your site. University links carry a lot of weight with Google.
- [ ] **Conference pages** (MICCAI/CLINICCAI, EVER, ECVP speaker lists) and co-authors' lab pages
- [ ] Optional: a **Wikidata** entry for yourself, with your ORCID, employers and website. Researchers
      with publications are normally accepted. Google uses Wikidata for its knowledge panels.

### D. Be patient, then check again

- After the steps above, give Google **4–8 weeks**. Then search for your full name in a private/incognito
  window, and look at Search Console → Performance → Queries for "naderi yaghouti".
- Every new paper, talk or news item you add gives Google a reason to visit the site again.

---

## Priority list

| # | Action | Who | Impact |
|---|---|---|---|
| 1 | Add amirnaderi.com as the homepage on Google Scholar, ORCID, LinkedIn, ResearchGate, GitHub | You | High |
| 2 | Search Console: submit the sitemap, request indexing, remove the old Persian URL prefixes, check manual actions | You | High |
| 3 | Get links from university, EGRET+ and conference pages | You | High |
| 4 | Turn on "Enforce HTTPS" in GitHub Pages | You | Medium |
| 5 | Add short summaries (`abstract`) to each paper in `data/publications.json` | You + code | Medium |
| 6 | `dateModified` in the schema, per-page sitemap dates, Kaggle link match | Code | Low |
