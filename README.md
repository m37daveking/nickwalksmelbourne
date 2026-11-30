# Nick Walks Melbourne

Architectural walking tour site for Nick Heydon.

**Live:** https://nickwalksmelbourne.com.au

## Structure

Plain static HTML, no build step. `index.html` is the live site; the four concept folders are design drafts.

```
.
├── index.html              # Homepage (live)
├── concept-1/index.html    # Editorial draft (Outfit, bold colour)
├── concept-2/index.html    # Field Notes draft (sage panels, dossier)
├── concept-3/index.html    # Terrain — the concept the live homepage grew out of
├── concept-4/index.html    # Quiet draft (Insel Hombroich-inspired)
├── vercel.json             # Clean URLs, no trailing slash
├── preferredphoto1.jpg     # Closing quote — Nick + Tudor house
├── city.jpg                # FIELD strip — Nick with a group outside Parliament House
├── preferredphoto2.jpg     # Previous FIELD strip photo (no longer used)
├── image9.jpeg             # Top portrait — Nick with a group in South Yarra
└── design{1,2,3,4}.js      # Original React design refs (unused, kept for archive)
```

The concept drafts are no longer kept in sync with the homepage. Change `index.html` only.

## The walks

| # | Title | Subhead | Duration / Price | TryBooking |
|---|---|---|---|---|
| 01 | Garden of the Moon | Australia’s weirdest beach resort | 2 hr / $60, limited release, Arthurs Seat | [DSBPC](https://www.trybooking.com/DSBPC) |
| 02 | Howard Lawson | Glamour by the Yarra | 2.5 hr / $60 | [events/landing/1597379](https://www.trybooking.com/events/landing/1597379) |
| 03 | Nick’s City Hour | Get out. Bring your people. See the city differently. | 60 min / $40 | [DPCPF](https://www.trybooking.com/DPCPF) |
| Hidden | Building Creative Melbourne | How architecture, art and big ideas shaped our city | 2 hr / $60 | [DOMNY](https://www.trybooking.com/DOMNY) |
| Hidden | Train & Walk | South Yarra to Anzac Station | 2 hr / $60 | [DMWYX](https://www.trybooking.com/DMWYX) |

Building Creative Melbourne and Train & Walk were hidden from the homepage on 30 November 2026. Their cards are still in `index.html` inside an HTML comment, so uncomment them to bring them back.

The CBD Espresso & Architecture walk was dropped from the site on 8 September 2026.

## Branches

- `main` is production. Vercel deploys it on every push. It has the homepage only.
- `seo-ai-search` holds the SEO and AI search work (tour pages, hub page, schema, `sitemap.xml`, `robots.txt`) and has not been merged yet.

Since October 2026, content changes (Nick's City Hour, the Parliament photo, Google Analytics) have been made on both branches, so they should merge cleanly. Until `seo-ai-search` is merged, make any homepage change on both.

## Analytics and Search Console

- **Google Analytics 4**, measurement ID `G-BQDYD9R6VF`. The gtag snippet sits at the top of `<head>` on every live page (added 14 October 2026). The concept drafts are not tagged. Any new page needs the same snippet.
- **Google Search Console**, Domain property for `nickwalksmelbourne.com.au`, verified with a DNS TXT record. DNS is at GoDaddy (`ns75/ns76.domaincontrol.com`), which is also the registrar.
- The domain has two `google-site-verification` TXT records: `sYNWEoPQ…`, which was already there, and `JjuJE-HE…`, added in October 2026 for Search Console. Leave both in place. The older one may belong to Google Workspace, since the SPF record points at Google mail.
- Submit `https://nickwalksmelbourne.com.au/sitemap.xml` under Sitemaps in Search Console once `seo-ai-search` is merged. Until then the sitemap does not exist on the live site.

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
