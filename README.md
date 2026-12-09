# Agency website

A static site: one main page, plus Notes, About, Privacy and a "page not found" page. No build step and no dependencies: plain HTML, CSS and JavaScript.

## Live site

https://aezmo.com

It is hosted on Vercel, in the project `tech-fintech-creators`. The GitHub repo is connected to that project, so every push to `main` redeploys the site. To deploy by hand from this folder, run `vercel deploy --prod`.

The domain is registered at GoDaddy, which also runs its DNS: two A records for `@` (216.198.79.1 and 64.29.17.1), a CNAME for `www` pointing at Vercel, and a TXT record for `@` that starts `google-site-verification=`. That TXT record proves to Google Search Console that the domain is yours: do not delete it. `www.aezmo.com` and the old Vercel addresses (`tech-fintech-creators.vercel.app`, `ai-creator-management.vercel.app`) forward to https://aezmo.com. Those rules are in `vercel.json`.

## View it locally

Double-click `index.html`, or serve the folder with any static server. Fonts load from Google Fonts, so you need to be online.

## Files

| File | What it holds |
|---|---|
| `index.html` | All structure and wording. Each section starts with a comment such as `<!-- 03 Management -->`. |
| `about.html` | The About page, at aezmo.com/about. Its navigation and footer are copies of the ones in `index.html`, so change both. |
| `assets/css/styles.css` | All styling. Colours, fonts and spacing are variables at the top. |
| `assets/js/main.js` | Motion and behaviour: the hero figure, scroll effects, menu, accordions, form. |
| `assets/js/site.config.js` | **The agency name, contact details and form address.** |
| `assets/js/posts.js` | **The posts shown in the Work section.** Empty for now, so that section is not on the page. |
| `assets/img/favicon.svg` | Browser-tab icon (the placeholder mark). |
| `assets/img/og.png` | The picture shown when a link to the site is shared (1200 × 630). |
| `assets/img/logo.png` | The mark on a black square (512 × 512). The site data names it as Aezmo's logo. |
| `notes/index.html` | The list of notes, at aezmo.com/notes. |
| `notes/sponsored-post-contract-x.html` | The first note, at aezmo.com/notes/sponsored-post-contract-x. Each note is one file in `notes/`. |
| `notes/finance-creators-paid-partnerships-x.html` | The second note, at aezmo.com/notes/finance-creators-paid-partnerships-x. |
| `404.html` | The "page not found" page. Vercel shows it for any address that does not exist. |
| `robots.txt` | Tells search engines and AI assistants what they may read. |
| `sitemap.xml` | The list of pages for search engines. |
| `BingSiteAuth.xml` | Proves to Bing Webmaster Tools that the site is yours. Do not delete it. |
| `api/cal-tomorrow.js` | The nightly Cal.com job (see "Booking rules" below). |
| `vercel.json` | Clean URLs, one address per page (an address ending in `/` forwards to the one without it), the redirects to aezmo.com, and the nightly job's schedule. |

## The About page (hidden for now)

Hidden since 8 December 2026. To bring it back, remove `hidden data-about-link` from the three About links in `index.html`, and remove the `/about` line from `redirects` in `vercel.json`. Then add `https://aezmo.com/about` to `sitemap.xml`.

## Notes (aezmo.com/notes)

Short answers to the questions creators and brands ask about paid work on X. Started on 9 December 2026. Two notes so far. `notes/index.html` is the list. Each note is its own file in `notes/`, served without `.html`. The home page links to the list from its footer.

The rules for every note:

- One question per page, and the question is the title.
- The answer comes first, in two or three sentences of plain text. Never inside a tab, an expandable row, a PDF or an image.
- Every fact links to its source. A line with no link is Aezmo's own position, and the page says so.
- The page shows who wrote it, the day it was published and the day its sources were last checked.
- No invented numbers, clients or results.

To add a note:

1. Copy `notes/sponsored-post-contract-x.html` and rename it. The file name becomes the address. Keep both classes on the headline.
2. Change the title, the description, the `og:` lines, the canonical address and the site data in the `<head>`. The headline, the dates and the author in the site data must match the ones on the page.
3. Add the note to the top of the list in `notes/index.html`: on the page, and in that page's site data, where the positions count from 1.
4. If the note's list of sections does not have ten items, set `--toc-rows` on that list to half the number of items, rounded up. It keeps the two columns even.
5. Link the note from a related one, in the closing block of each.
6. Add its address to `sitemap.xml`.

When you re-read a note's sources, change "Sources last checked" on the page. Change `dateModified`, `article:modified_time` and the sitemap's `lastmod` only when the text itself changed.

Links and files in `notes/` start with `/`, for example `/assets/css/styles.css`, because the pages sit one folder down. Their styles are the "Notes" block in `styles.css`, which builds on the privacy page's layout.

## Set the name

The name is **Aezmo**. It is written in two places, and they must agree:

- `name` in `assets/js/site.config.js`. The script writes it into the header, the footer and the browser tab. If `name` is empty, the header shows the mark and "Tech & Fintech Creators" instead.
- The HTML itself, so that search engines, AI assistants and link previews read the name without running JavaScript: the `<title>`, the description, `og:site_name`, `og:title`, `og:description` and the site data in the `<head>` of `index.html`; the header and footer of `index.html` and `about.html`; the first line under the headline; and `privacy.html` and `404.html`.

If the name ever changes, search this folder for "Aezmo" and change every one, then redraw `og.png`.

## Search engines and AI assistants

The site says the same thing about itself everywhere: "Aezmo is a management and representation agency for technology and fintech creators on X." That sentence is the description, the first line under the headline, and the description in the site data. Keep them the same.

- **`robots.txt`** lets every crawler read the site, search engines and AI assistants alike. It only keeps them out of `/api/`, and it points to the sitemap.
- **`sitemap.xml`** lists the home page, the Notes pages and the privacy page. Add a page here when you add one, and change its `lastmod` date when its content really changes.
- **Site data.** The `<script type="application/ld+json">` block in the `<head>` of `index.html` tells search engines what Aezmo is (an Organization) and what the site is called (a WebSite). It holds only what is true. It names one person, Nasir Kirmani, as someone who works at Aezmo (`employee`), with links to nasirk.com, X and LinkedIn, and gives no title. It has no email or address yet. When Aezmo has a page of its own on another site, such as a LinkedIn company page, add that page to the Organization as `sameAs`.
- **The X profile.** Aezmo's official profile on X is @nasirkirmanii. It is written in three places, and they must agree: `xHandle` in `site.config.js`, the "On X" link in section 08 of `index.html` (there so the link exists without JavaScript), and the site data.
- **Link preview.** `og:image` and `twitter:image` point to `assets/img/og.png`, and `twitter:card` asks X for the large card. Its source, `og-image.html`, is kept outside this repo; it is drawn at 1200 × 630. Sites keep a copy of a preview, so a change can take days to show on links shared before.
- **The 404 page** has `noindex`, and its links and files start with `/`, because it is shown at whatever address was not found.

The Work section and the form's preview-mode note are built by the script only when they are needed, so the page's source carries no text that visitors cannot see.

## Connect the form

The form sends to Formspree, to the form "Aezmo applications". Its address is `formEndpoint` in `site.config.js`. Each call request, from a creator or a brand, is emailed to the inbox on the Formspree account and kept in the Formspree dashboard. Spam is caught by a hidden trap field on the page and by Formspree's Formshield filter; Formspree's CAPTCHA is off, because the form sends in the background and can't show one.

If `formEndpoint` is ever emptied, the form falls back to **preview mode**: it validates, shows the confirmation, says plainly that nothing was sent, and sends nothing.

## Booking rules (Cal.com)

The calendar in "Book a call" is Cal.com (`aezmo/intro-call` and `aezmo/partnership-call`). Bookings follow these rules, in India time:

- **Today:** nothing. Both links have a 24-hour minimum notice in Cal.com.
- **Tomorrow:** one slot only, at 10:00 PM.
- **Every later day:** the normal weekly hours. Sunday is always off.

Cal.com has no setting for "tomorrow only", so `api/cal-tomorrow.js` does it. Vercel runs it every night between 10:30 and 11:30 PM India time (`crons` in `vercel.json`). It gives the next day a Cal.com date override of 10:00 to 10:30 PM, using the Cal.com API with the key in the Vercel environment variable `CAL_API_KEY`. It never touches a date that already has an override of your own (a day off, other hours), and it skips Sundays. Opening https://aezmo.com/api/cal-tomorrow runs it by hand; running it twice changes nothing. Its log is in Vercel under the project's Logs.

If the calls ever stop being 30 minutes long, change `SLOT` in `api/cal-tomorrow.js` so the window still holds exactly one call.

## The Work section (a wall of posts)

A grid of post cards: who posted, the opening words, a still from the post, and its figures. Each card opens the real post on X.

It is **switched off until `assets/js/posts.js` lists at least one post**. With the list empty, the section and its "Work" links are not on the page at all, and the other sections keep their numbers. The section is not written in `index.html`: `wall()` in `assets/js/main.js` builds it and its three links when there are posts.

To see the layout before you have posts, add `?wall=sample` to the address, for example `https://aezmo.com/?wall=sample#work`. That shows placeholder cards, each labelled "Sample".

To switch it on:

1. Add each post to `items` in `posts.js`. The file explains every field.
2. Put pictures in `assets/posts/` (the folder does not exist yet). Stills are cropped to 16:9 and shown in black and white.
3. Set `asOf` to the date you copied the figures. The page prints it under the wall.

Rules worth keeping:

- Show only posts you may show: your own, or posts by people you represent who have agreed in writing. A post on this page reads as "this person is our client".
- Copy figures from the post itself. Do not round up, and update `asOf` when you refresh them.
- The line under the heading says the posts are from people you represent. If you show your own posts instead, change that line in `wall()` in `assets/js/main.js`.

## Before launch

- [x] Agency name: Aezmo
- [ ] Legal name for the footer, once the company is registered (until then it shows "Aezmo")
- [x] X handle in `site.config.js`, in the page and in the site data (9 Dec 2026)
- [ ] Contact email `hello@aezmo.com`. The domain cannot receive mail yet. Once the mailbox works: set `email` in `site.config.js`, write the address into the Email line of section 08 and the privacy page, and add `email` to the Organization in the site data
- [x] Form connected to Formspree and tested (the test landed in Formspree's Spam folder; check it now and then)
- [x] A privacy notice page (`privacy.html`, served at /privacy), linked under the form and in the footer. Keep its promises: delete call requests after 12 months unless you work together, and answer data requests within a month. Update it if you add a tool that handles visitor data.
- [x] Commercial terms in the Questions section confirmed (16 Nov 2026): commission-based pay and exclusive representation
- [x] A share image (`og:image`) for social previews: `assets/img/og.png` (9 Dec 2026)
- [x] Google Search Console: aezmo.com added as a Domain property, verified by the TXT record, and `sitemap.xml` submitted (9 Dec 2026)
- [x] Bing Webmaster Tools: aezmo.com added by hand, verified by `BingSiteAuth.xml`, and `sitemap.xml` submitted (9 Dec 2026)
- [ ] The final logo. The current mark is a placeholder; have the final one checked against existing trademarks.
- [ ] Tested on a real iPhone, an Android phone, Safari and Firefox
- [x] Hosting (Vercel, 16 Nov 2026)
- [x] Your own domain: aezmo.com

## What the site does without JavaScript

Everything is readable, the name included. Motion, the mobile menu and form checking are added only when JavaScript runs. The Work section, when it has posts, needs JavaScript.
