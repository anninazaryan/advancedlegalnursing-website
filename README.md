# advancedlegalnursing.com

Website for **Advanced Legal Nursing**, nurse observers who attend defense medical exams (DMEs, also called IMEs) with the plaintiff in personal injury cases.

Plain HTML and CSS, no build step and no dependencies. Any static host can serve this folder as-is.

| File | What it is |
| --- | --- |
| `index.html` | Home page |
| `contact.html` | "Schedule an observer" form. It opens the visitor's email app with the details filled in, so no server is needed. |
| `404.html` | Page-not-found |
| `assets/styles.css` | All styling. Colors and fonts are set at the top. |
| `assets/site.js` | Mobile menu and the email-compose form |
| `CNAME`, `.nojekyll` | Used by GitHub Pages for the custom domain |
| `robots.txt`, `sitemap.xml` | For search engines |

## Preview on your computer

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Contact details

The phone number `(818) 930-3931` and email `anni@dmenurse.com` appear in `index.html`, `contact.html`, and `404.html`. The form's destination address is set in the `data-to` attribute in `contact.html`.

If you add `advancedlegalnursing.com` as an alias domain in Google Workspace (see the dmenurse-website README), search and replace `anni@dmenurse.com` with `anni@advancedlegalnursing.com` across these files.

## Put the site live

### Option A: GitHub Pages (free if the repo is public)

1. Repo **Settings → General → Change visibility → Public** (skip this on a paid GitHub plan).
2. **Settings → Pages → Source: Deploy from a branch → `main` / root → Save.**
3. In **GoDaddy → My Products → advancedlegalnursing.com → DNS**:
   - Delete any existing `A` record for `@` and any `CNAME` for `www`.
   - Add four `A` records, Name `@`, pointing to:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Add a `CNAME` record, Name `www`, Value `anninazaryan.github.io`
4. Once DNS checks pass, tick **Enforce HTTPS** in **Settings → Pages**.

### Option B: Netlify or Cloudflare Pages (free, works with a private repo)

Import this repo, leave the build command empty, and set the publish directory to `/`. Then add the custom domain and create the DNS records the host gives you in GoDaddy.

## Before launch: details only you can confirm

The copy avoids any claim that couldn't be verified: no years of experience, certifications, testimonials, statistics, or turnaround promises. Review and fill in:

- [ ] **About you.** Name, RN license, and DME/IME experience. A short bio and photo help.
- [ ] **Services.** Confirm audio recording, meeting the client in the lobby, and testimony availability. Remove anything you don't offer.
- [ ] **Service area.** Currently "Los Angeles and Southern California." Adjust to the counties you cover.
- [ ] **Exams you attend.** The list covers orthopedic, neurological, neurosurgical, PM&R, pain management, and psychological exams (call first). Trim it to what you take.
- [ ] **Legal summary.** Have an attorney you work with read the CCP § 2032.510 paragraph near the bottom of the home page.
- [ ] **Google Business Profile.** Create one so the business shows up in Maps and local search.
