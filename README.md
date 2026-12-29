# Nick Walks Melbourne

Architectural walking tour site for Nick Heydon.

**Live:** https://nickwalksmelbourne.com.au

## Structure

Plain static HTML, no build step. The homepage keeps its styles inline; the tour pages and the hub share `site.css`.

```
.
├── index.html                                    # Homepage (live)
├── melbourne-architecture-walking-tours.html     # Hub page listing every walk
├── melbourne-by-design-walking-tour.html         # Route 01 · Melbourne by Design
├── howard-lawson-walking-tour-melbourne.html     # Route 02 · Howard Lawson
├── garden-of-the-moon-walking-tour-arthurs-seat.html # Route 03 · Garden of the Moon
├── melbourne-lunchtime-walking-tour.html         # Hidden · Nick’s City Hour
├── building-creative-melbourne-walking-tour.html # Hidden · Building Creative Melbourne
├── south-yarra-architecture-walking-tour.html    # Hidden · Train & Walk
├── site.css                                      # Shared styles for the hub and tour pages
├── sitemap.xml / robots.txt                      # Crawl config (submit sitemap in Search Console)
├── favicon.svg, favicon-32.png, apple-touch-icon.png
├── logo.png                                      # Wordmark used in Organization schema
├── og-image.png                                  # Social share image
├── concept-{1..4}/index.html                     # Design drafts, noindexed
├── vercel.json                                   # Clean URLs, no trailing slash
├── image9.jpeg                                   # Portrait — Nick with a group in South Yarra
├── preferredphoto1.jpg                           # Closing quote — Nick + Tudor house
├── city.jpg                                      # Former FIELD strip photo, Nick outside Parliament House (strip removed 30 Nov 2026, no longer used)
├── preferredphoto2.jpg                           # Previous FIELD strip photo (no longer used)
├── *.webp                                        # Optimised copies used on the tour pages
└── design{1,2,3,4}.js                            # Original React design refs (unused, archive)
```

Clean URLs mean `melbourne-lunchtime-walking-tour.html` is served at `/melbourne-lunchtime-walking-tour`. Locally with `python3 -m http.server` you need the `.html`.

The concept drafts diverged from the homepage in August 2026 and are no longer kept in sync. They carry a `noindex` meta tag so Google does not treat them as duplicates.

## SEO and AI search

Implemented September 2026 from the NWM Website SEO / AI Search Brief:

- Homepage title, meta description and a visible H1 ("Architecture Walking Tours of Melbourne") alongside the "Fall in love with Melbourne" brand line. The big wordmark is a `div`, so each page has one H1.
- One permanent page per walk with unique copy, meeting point, practical details, a short FAQ and a booking CTA. Meeting points come from the TryBooking event pages.
- A hub page at `/melbourne-architecture-walking-tours` linking every walk.
- Canonical URLs, Open Graph tags, favicon, `sitemap.xml`, `robots.txt`.
- JSON-LD: `LocalBusiness` + `WebSite` on the homepage, `TouristTrip` + `FAQPage` + `BreadcrumbList` on each tour page, `CollectionPage` + `ItemList` + `FAQPage` on the hub.
- Internal links: homepage walk cards link to their pages, a footer nav on every page, and a "More walks" block on each tour page.

After each deploy that changes these pages: validate with Google's Rich Results Test, then in Search Console submit `sitemap.xml` and request indexing of the changed URLs.

Things Nick should confirm on the tour pages: the private/corporate walk offer, the "Names that come up" lists (taken from the route loop graphics), and the short Howard Lawson biography.

## The walks

| # | Title | Subhead | Duration / Price | TryBooking |
|---|---|---|---|---|
| 01 | Melbourne by Design | See Melbourne differently. | 2 hr / $95 with a drink, CBD | [event/1696298](https://www.trybooking.com/au/event/1696298) |
| 02 | Howard Lawson | Glamour by the Yarra | 2.5 hr / $60 | [events/landing/1597379](https://www.trybooking.com/events/landing/1597379) |
| 03 | Garden of the Moon | Australia’s weirdest beach resort | 2 hr / $60, limited release, Arthurs Seat | [DSBPC](https://www.trybooking.com/DSBPC) |
| Hidden | Nick’s City Hour | Get out. Bring your people. See the city differently. | 60 min / $40 | [DPCPF](https://www.trybooking.com/DPCPF) |
| Hidden | Building Creative Melbourne | How architecture, art and big ideas shaped our city | 2 hr / $60 | [DOMNY](https://www.trybooking.com/DOMNY) |
| Hidden | Train & Walk | South Yarra to Anzac Station | 2 hr / $60 | [DMWYX](https://www.trybooking.com/DMWYX) |

Building Creative Melbourne and Train & Walk were hidden on 30 November 2026. Their homepage cards sit inside an HTML comment in `index.html`, and their tour pages still exist at their URLs, but nothing links to them and they are out of `sitemap.xml`. To bring one back, uncomment its card, add it to the hub, the More walks cards and the footer nav on each page, and put it back in the sitemap.

Nick’s City Hour was hidden on 29 December 2026, when Melbourne by Design was added. The same day the walks were reordered to Melbourne by Design (01), Howard Lawson (02) and Garden of the Moon (03). Nick plans to start it up again. Its homepage card sits in its own HTML comment in `index.html`, directly under the three live cards, and its page is still at `/melbourne-lunchtime-walking-tour` with nothing linking to it. Bringing it back takes the same steps as above, plus the hub copy that mentions it (the meta description, the ItemList, the FAQ answers, the Which walk list and the price range), and `priceRange` in the homepage JSON-LD. `git show fca586c` has every page as it was with City Hour live.

The Melbourne by Design details (meeting point at Gordon Reserve, finish in the Collins Street precinct, groups of 20, drink included) come from its TryBooking page. Its photo is `melbourne-by-design-atrium.webp`, converted from `seemelbournedifferently.png`.

The CBD Espresso & Architecture walk was dropped from the site on 8 September 2026 and has no page. The brief suggested `/melbourne-cbd-architecture-walking-tour/` for it; add that page if the walk comes back.

## Branches

`main` is production, and Vercel deploys it on every push. The SEO and AI search work (tour pages, hub page, schema, `sitemap.xml`, `robots.txt`) was built on `seo-ai-search` and merged into `main` on 30 November 2026, so make every change on `main` from now on.

## Analytics and Search Console

- **Google Analytics 4**, measurement ID `G-BQDYD9R6VF`. The gtag snippet sits at the top of `<head>` on every live page (added 14 October 2026). The concept drafts are not tagged. Any new page needs the same snippet.
- **Google Search Console**, Domain property for `nickwalksmelbourne.com.au`, verified with a DNS TXT record. DNS is at GoDaddy (`ns75/ns76.domaincontrol.com`), which is also the registrar.
- The domain has two `google-site-verification` TXT records: `sYNWEoPQ…`, which was already there, and `JjuJE-HE…`, added in October 2026 for Search Console. Leave both in place. The older one may belong to Google Workspace, since the SPF record points at Google mail.
- Submit `https://nickwalksmelbourne.com.au/sitemap.xml` under Sitemaps in Search Console. It went live when `seo-ai-search` was merged on 30 November 2026.

## Type & palette (Concept 3 / live)

- Display: Inter 500 (`--display`)
- Body: Instrument Serif (`--serif`)
- Mono / metadata: JetBrains Mono (`--mono`)
- Page: `#fdfcf8` warm off-white
- Ink: `#1c1c1c`
- Lime highlight: `#e9f0a6` (used for em / book buttons / portrait pill)

## Newsletter (planned)

Research findings from July 2026. No signup form on the site yet.

The form itself is just styled HTML that POSTs to a provider endpoint, so any of these work without adding a build step. The decision is the sending platform:

| Provider | Free tier | Verdict |
|---|---|---|
| MailerLite | 1,000 subs, 12k emails/mo | **Recommended.** Easiest editor for a non-technical sender, no meaningful feature cuts on free, cheap beyond it |
| Kit (ex-ConvertKit) | 10,000 subs | Close second. Bigger free ceiling, good plain-HTML embeds, pushier about upgrades |
| Buttondown | 100 subs | Simplest and most tasteful, but the free ceiling arrives fast |
| Mailchimp | 500 subs, 1k emails/mo | Stingy free tier, bloated editor. Skip |
| Substack | Unlimited | Wrong shape: a publishing destination, not operational email. Embeds via clunky iframe. Skip |

Implementation plan when ready:

- Nick creates the account; the site needs only the form ID / endpoint URL
- Build the signup block in our own HTML/CSS (lime highlight, JetBrains Mono labels) rather than the provider's widget
- Add to `index.html`, plus the tour pages and hub once they are live
- Seed the list from TryBooking booking exports (attendee emails; add a consent checkbox at booking ideally). Providers handle unsubscribe links and Australian spam-act compliance

## Contact

- Email: nick@risefilms.com.au (footer mailto link)
- Instagram: [@nickwalksmelbourne](https://instagram.com/nickwalksmelbourne)

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy

GitHub: https://github.com/m37daveking/nickwalksmelbourne

The Vercel project is linked to the GitHub repo, so pushing to `main` auto-deploys to production (confirmed working 1 Aug 2026). No manual deploy step needed, though the CLI still works if required:

```sh
npx vercel@latest deploy --prod --yes
```

The custom domain `nickwalksmelbourne.com.au` is aliased to the latest production deployment under the `dave-7597` Vercel account.
