# CORAfrica — corafrica.org.ng

Static rebuild of the Children of Rural Africa website. Replaces the WordPress 7.1 + GiveWP
site. Built in the same manner as `Teeej Website/` — hand-written HTML and CSS, no framework,
no build toolchain beyond one Python script.

```
site/            ← the deployable. Upload this directory, nothing else.
  *.html            33 pages (generated — see below)
  styles.css        the whole design system
  script.js         mobile nav and scroll reveals; the site works without JS
  img/              logo SVGs, photography, team/ headshots
  video/            the films, each with a poster frame in img/
  accounts/         the audited statements, 2022-2025, redacted (see Transparency)
  robots.txt        keeps accounts/ out of search results
build.py         ← content + page generator. EDIT THIS, not site/*.html
make_preview.py  ← bundles site/ into one self-contained file for client review
brand/           ← logo masters, the seal rebuild script, the tracer, and the raster sources
docs/            ← brief and responsive spec; the sourced facts and ask list are local only (see Privacy)
design/          ← Claude Design canvas working files
photos/source/   ← raw photo downloads (gitignored)
```

## Building

```bash
python3 build.py
```

Regenerates every page into `site/`. Ten are in the main menu — Home, Who We Are, Our Model, What We Do,
Track Record, Strategic Plan, Transparency, News, Donate, Contact — and twenty-three are not: five
`programme-*.html` pages, sixteen `team-*.html` bio pages, `faq.html` and one news story,
`news-twenty-years.html`. Those are reached by clicking a card or a button, or from the footer in the case of
the questions page. **The menu collapses to a button below 1240px**, not only on phones: eight links do not fit
on one line any narrower. **The generated HTML carries a do-not-edit banner** — the
header, footer and `<head>` are defined once in `build.py`, so a nav change is one edit rather
than nine. Content lives in `build.py` too, near the page it belongs to.

`python3 make_preview.py` bundles everything into a single self-contained
`design/corafrica-site-preview.html` for sharing with the client.

## Design system

Lifted from the Teeej stylesheet, which is the look Fr. Peter approved:

| | |
|---|---|
| Display | Space Grotesk 600, `-0.05em` tracking (`-0.04em` on mobile) |
| Body | Manrope, 15–16px / 1.55 |
| Accent | `#fb600a` — sampled from the CORAfrica logo artwork |
| Surfaces | warm gradients, `#ffffff` → `#fffdf9` → `#f5f2ec` |
| Panels | `3rem` radius, `0 34px 76px rgba(14,18,24,.10)` |
| Buttons | `0.7rem` radius, 700 weight, `translateY(-2px)` on hover |

Breakpoints and every layout transform: [`docs/RESPONSIVE-SPEC.md`](docs/RESPONSIVE-SPEC.md).

## Logo

The current seal (*Children of Rural Africa* above, *Education for Africa's Future* below, the map of
Africa with an open book and a torch) arrived from Fr. Peter only as a 400 × 400 JPEG, on 2026-09-04
(`brand/source/corafrica-seal-2026-09-04.jpeg`). It was rebuilt as a vector on 2026-09-10 by
`brand/tools/rebuild_seal.py`, run from the repo root:

- the rings and dots are constructed from geometry measured off the JPEG;
- the ring lettering is set in Arial Bold on the measured arcs;
- the map is traced, and the book-and-torch emblem is redrawn;
- the result is traced into one path in the old seal's coordinate frame, so it drops straight into
  every lockup.

| File (`brand/`) | What |
|---|---|
| `corafrica-seal.svg`, `-white`, `-orange` | the seal alone; `site/img/favicon.svg` is the black one |
| `corafrica-lockup.svg`, `-white` | seal and wordmark; the site header and footer use the white one |
| `corafrica-logo.svg`, `-white`, `-mono` | the full logo; the italic line under the wordmark now reads *Education for Africa's Future* |

`site/img/` carries copies of the seal and lockup files. If an original `.ai` or `.eps` ever turns
up, prefer it.

## Donations

The full monthly ladder carried over. Seven Stripe Payment Links, recovered from the live
donate page's markup and each one **opened to confirm the amount matches the label**:

| Amount | Link |
|---|---|
| $10 / month | `donate.stripe.com/eVq14p1O83Q66iT71Wcwg00` |
| $25 / month | `donate.stripe.com/7sYdRbeAUcmCgXx3PKcwg01` |
| $50 / month | `donate.stripe.com/dRmbJ39gA86m22D0Dycwg02` |
| $100 / month | `donate.stripe.com/8x29AV9gAbiy5eP71Wcwg03` |
| $250 / month | `donate.stripe.com/fZu4gB1O8dqG22DgCwcwg04` |
| $500 / month | `donate.stripe.com/7sY14pakE4Ua4aLbiccwg05` |
| $1,000 / month | `donate.stripe.com/8x26oJfEY72i36Hcmgcwg06` |
| **Once, any amount** | `buy.stripe.com/cNi4gBfEY4Ua22D860cwg07` |

**One-time giving** is a separate Payment Link on which the donor chooses the amount. Ethan sent it
on 2026-09-10, and it was opened to confirm it reads *One Time Donation* for Children of Rural
Africa. It replaces the old GiveWP embed (`form-id=2804`), which dies with WordPress. `donate.html`
offers it directly under the monthly ladder, with cheques by post as the offline route.

**No per-tier impact copy, by instruction.** Fr. Peter (2026-09-04): every gift goes into one
general fund, so the site does not say what a given dollar buys. A per-project giving page is
planned for later. Every figure on the site is in **US dollars**.

## Placeholders still in the markup

Written in `[SQUARE BRACKETS]` so they cannot ship unnoticed. Grep for them:

```bash
grep -rn "TO BE SUPPLIED\|\[.*NEEDED" site/*.html
```

None as of 2026-09-22. The last was the **email**: `CONTACT_EMAIL` at the top of `build.py` is now
`info@corafrica.org.ng` (Ethan, 2026-09-22) and appears in every footer, plus News, Donate, Contact and the
questions page. Set it back to `None` and the placeholder returns. The phone numbers arrived on 2026-09-14
(`PHONES`).

The full list of what is still open with Fr. Peter is `docs/ASK-FR-PETER.md` (local only).

## ✅ Launched 2026-09-25

The site went live on corafrica.org.ng on 2026-09-25. Every item below is settled.

1. ~~**The new email address.**~~ Settled 2026-09-22: `info@corafrica.org.ng`. The mailbox is on the
   cPanel host and forwards to Jeannine and Ethan.
2. ~~**Jeannine confirms the cheque payee and US address.**~~ Settled 2026-09-22: the US board opened
   **P.O. Box 1039, North Baldwin, NY 11510**, in the name Children of Rural Africa. The EIN, 68-0619454, is
   confirmed (Ethan, 2026-09-10).
3. ~~**Two bios still to come.**~~ Jeannine Goelz's and Ethan Suquet's were written on 2026-09-17. The
   administrative team need a photo only, not a bio (Fr. Peter, 2026-09-14), and every one of them has one.
4. ~~**WordPress comes down.**~~ Ethan exported the GiveWP donation records and the media library first.
   On 2026-09-25 its files were moved, not deleted, out of `public_html` into `~/wordpress-retired-2026-09-25/`
   on the cPanel host, outside the web root. Its database is untouched.
5. ~~**DNS.**~~ Switched 2026-09-25 in the WhoGoHost cPanel Zone Editor, mail first. See *Deploying*.

## Deploying

The site is plain static files — any host works.

**Live:** `.github/workflows/pages.yml` publishes `site/` to GitHub Pages on every push to `main`, and it is
live on <https://corafrica.org.ng> within a minute. The custom domain is set in the repository's Pages
settings, not by a committed `CNAME` file, which an Actions deploy ignores. HTTPS is enforced, and GitHub
renews the certificate itself.

**DNS** is in the WhoGoHost cPanel (Zone Editor; Ethan is the sole controller, Fr. Peter 2026-09-04):

| Record | Points at |
|---|---|
| `corafrica.org.ng` A | GitHub Pages: `185.199.108.153`, `.109.153`, `.110.153`, `.111.153` |
| `www` CNAME | `ethansuquet.github.io` (GitHub redirects it to the bare domain) |
| `mail` A | `176.74.16.235`, the cPanel server |
| MX | `0 mail.corafrica.org.ng` |
| `_cal/carddav(s)._tcp` SRV | `mail.corafrica.org.ng` |

⚠️ **Mail never depends on the bare domain.** Until 2026-09-25 the MX pointed at `corafrica.org.ng` itself and
`mail.` was a CNAME to it, so moving the website would have sent `info@` to GitHub. Both now point at the cPanel
server directly, and cPanel's mail routing is pinned to *Local Mail Exchanger*. Keep it that way: never point the
MX, or any record mail uses, back at the bare domain. Email apps should use `mail.corafrica.org.ng` as the server.

`public_html` on the cPanel host now holds only a holding page (`index.html` and an `.htaccess`) for visitors whose
DNS still cached the old address during the switch. It can go once that has passed. Keep `.well-known/`: cPanel's
AutoSSL uses it to renew the certificate for `mail.` and `webmail.`.

Repo: <https://github.com/EthanSuquet/corafrica-website> (public).

## Privacy

⛔ **This repository is public.** `docs/CONTENT-FACTS.md`, `docs/ASK-FR-PETER.md` and
`docs/source/` are gitignored and exist only on Ethan's machine: they quote Fr. Peter's private
answers and details from the audited accounts that he asked never to be published. Never
force-add them, and keep a private backup — git is not backing them up. The history was rewritten
on 2026-09-10 to remove an earlier commit that included them.

The WhatsApp thread the photos came from also carries trustees' dates of birth, national ID
numbers, phone numbers and home addresses. None of it belongs on the site or in this repository.

## Photography

Most photos now come from Fr. Peter's own set (WhatsApp, 2026-09-06). The originals are in
`photos/source/whatsapp-2026-09/` (gitignored), cropped to 900 × 675 for cards and 1400 × 560 for
heroes in `site/img/`. They are WhatsApp-compressed, at most 1280px wide: fine for cards and
borderline for a full-width hero, so ask for originals of any that become permanent. A few older
images from the WordPress library remain (`hero`, `hands`, `clinic`, `farm`, `empower`, `school`).

**The sharpest image goes in the most prominent slot** (Fr. Peter, via Ethan, 2026-09-14). Page heroes are
1400 × 560 and were re-cut on 2026-09-14 from the best source available, rather than being upscaled from the
900 × 675 card crops: the home, Our Model, What We Do and Strategic Plan heroes all changed, and each
programme page got one of its own. Sources cap at 1280px (WhatsApp) or 1920px (the old WordPress library), so
a hero is at most a 9% upscale. Measure candidates before choosing — resolution alone is misleading, since the
widest file on disk was also one of the softest, and it was the old home hero.

Headshots live in `site/img/team/` (168 × 168, plus a larger `-lg` version for the bio pages) and are
wired by name in `HEADSHOTS` in `build.py`; anyone without one shows their initials. **Only add a
headshot once you are certain who is in it.** All sixteen people on the boards and the team have one; Michael Paluda's came with his bio (2026-10-01). Thirteen
were matched on 2026-09-10 against Fr. Peter's messages of 2026-09-06: each board photo sits between
that trustee's name and their details, and each admin-team photo is followed by its "Name (Role)"
caption. Olurotimi Padonu's comes from `rotimi.docx`, and Ethan supplied his own. **Blessing Ana's was
corrected on 2026-09-14**, when Fr. Peter identified the portrait we held as unnamed: the photo the caption
match had put under her name is someone else, and is no longer on the site.

**The same rule holds for a caption.** The man in the phone-shop photograph on the empowerment page was named as
Thomas Nsing on 2026-09-18. He was unnamed again on 2026-09-23, when Thomas's own film arrived: its opening line
names Thomas, he does not look like the man in the shop, and the shop is Achu Owalu's. The question is with Fr. Peter.

## Video

Four films, in `site/video/` with a poster frame each in `site/img/`, all placed by `clip()` in `build.py`. Each
is re-encoded to H.264 with `+faststart`, at 10 MB or under, since the site is read on rural connections. A
**clip Fr. Peter wants "without voice"** has its audio track stripped (`ffmpeg -an`) as well as the `muted`
attribute: the school film on the Strategic Plan is one. **iPhone footage is HDR** (HLG, BT.2020), and
Homebrew's ffmpeg has no `zscale` to tone-map it, so a straight encode comes out washed out. Convert it to SDR
with macOS's own `avconvert -p Preset1920x1080` first, then encode. Thomas Nsing's film went that way.

## People

The **Boards of Trustees** are on Who We Are, and the **administrative team** is on Contact (Fr. Peter,
2026-09-23; until then both were on Contact). Both lists are exactly as he wrote them on 2026-09-04 (`BOARD_NG`,
`BOARD_US` and `ADMIN` in `build.py`, defined ahead of every page since two pages use them). **Titles follow that
written answer, even where a later message or a bio words them differently** (Ethan, 2026-09-10).

Anyone with an entry in `BIOS` gets a page of their own, `team-<name>.html`, and their card becomes a link to
it. The page leads back to the boards if its person sits on one, and to the team if not. Those pages are in no menu: clicking the card is the only way in. **The administrative
team need a photo only, not a bio** (Fr. Peter, 2026-09-14); the two trustees still owed are listed in
`docs/ASK-FR-PETER.md`. Add a bio to `BIOS` and the page and link appear on the next build.

## Programmes and questions

The five programmes Fr. Peter asked us to promote on 2026-09-14 — HELP-A-KID, economic empowerment, school
clinics, school demonstration farms and VASAC — each have a `programme-*.html` page, built by
`programme_page()` from `PROGRAMMES` in `build.py`. As with the bio pages they are in no menu: the card on
Home or What We Do is the only way in. That is deliberate — it keeps the long-form detail off the pages people
actually navigate.

`faq.html` carries nine of the twenty questions in his `FAQs.docx`, chosen for a donor reading the site cold.
The five questions that explain a programme are left out, because the programme pages answer them; so are the
internal fundraising talking points. It is linked from the footer, from Donate and from What We Do, not from
the main menu, which follows the page list he sent.

**The skills-centre page describes a centre still to be built.** Every skills section CORAfrica built has been
handed on with its school, and there is no Ogoja centre to fund: everything in Ogoja has passed to the diocese
(Fr. Peter, 2026-09-22). The US $320,000 is the cost of one centre, not an appeal for a particular one.

## Transparency

`transparency.html` is the page CORAfrica's financial consultant wrote, *Transparency & Accountability*,
published at Fr. Peter's request on 2026-09-23: 2025 spending line by line, what it built, the 2025 deficit, and a
four-year record. **It is in the main menu** (Ethan, 2026-09-23: "make sure every part of the site has an intuitive
way to reach it"), and linked wherever money is mentioned: the giving panel at the foot of most pages, Donate's
hero and its 2025 split, the 92.6% on Home, the plan's "Why CORAfrica", the questions page's costs, and every
footer. **It opens with the Accountability section** that used to end Who We Are (Fr. Peter, 2026-09-23):
registration in both countries, the auditor, and the two boards. Naira figures carry US dollars at the 2025
statements' rate, ₦1,576.40 to $1 (`RATE_2025`).

**The audited statements for 2022 to 2025 are linked at the foot of the page**, in `site/accounts/`, since Fr. Peter
sent them on 2026-09-24: *"Pls link them to the website but don't put them out openly."* ⛔ **Only redacted copies
ever go in `site/`.** Every year's note 7 names the principal donor, whom he asked never to be named (2026-09-04), so
that name is blacked out, and each page is flattened to an image so that no text layer can still carry it: check with
`pdftotext`, which must return nothing. "Not openly" means they are linked from that one table and nowhere else,
never shown on a page, `rel="nofollow"`, and `/accounts/` is disallowed in `robots.txt`. Anyone with the link can
still open them, and they are in this public repository. The unredacted sources stay in Ethan's Downloads. A 2021
statement sent with them is not published: it is outside the years he named, by another auditor, and prints the
charity's bank account numbers. **When the 2026 statements arrive**, redact the same way, add the file, and put the
year at the front of `ACCOUNTS` in `build.py`.

## News

`news.html` leads with CORAfrica's own story of its twentieth anniversary (5 August 2026, Abuja, and New York
and Pennsylvania), which Fr. Peter sent on 2026-09-22 asking for it to go "strategically somewhere". It has a
page of its own, `news-twenty-years.html`, built from `ANNIVERSARY` in `build.py`, and Home carries it straight
after the twenty-year figures. The press list follows. The story was copy-edited to the rules below; the
departures are listed at the top of its block in `build.py`.

## Content sourcing

Every claim on the site traces to `docs/CONTENT-FACTS.md` (local only), which lists each fact
against its source: Fr. Peter's docx and his written answers of 2026-09-04, the Strategic Plan
2026–2030, the audited 2025 accounts, the 2023 Organizational Profile, and press from
CrossRiverWatch (2014) to Vanguard and ThisDay (2026). Nothing on the site is invented.

**The Strategic Plan page follows the London draft of 2026-09-22** (*CORAFRICA DRAFT STRATEGIC PLAN YEAR
2026-2030*, forwarded by Fr. Peter), which replaced the earlier plan: five pillars, goals dated 2026–27,
2028–29 and 2030 on, and ten targets for 2030. The draft was written with an AI tool (its first line says
so), and it lifted this site's own copy back into itself. So it is used for the plan's goals and targets, and
nothing else. Four departures from it are recorded at the top of the strategic-plan block in `build.py`.

⚠️ **The rules that file exists to enforce.**

1. **Rank sources by the date they were written, not the date they were sent.** Fr. Peter's
   written answers are the newest authority. The 70-page Organizational Profile he sent on
   2026-09-06 was written c. 2022–23, so it is used for the track record and nothing else.
2. **Past projects stay past** — and ⛔ **the St. Francis Humanitarian Mission is not named anywhere on the
   site.** On 2026-09-14 Fr. Peter said the partnership is not official, SFHM is not yet operative and
   **nothing is run by it**; Ethan added the same day that it cannot be mentioned at all until Fr. Peter has
   finished negotiating a memorandum of understanding. The site keeps those institutions on Track Record,
   names no successor, and dates the hand-over to **2027**. The line in Fr. Peter's own bio calling him a
   member of it has been removed; restore it only when the MoU is signed. *Franciscan University of
   Steubenville is a separate body and stays in the past-partners list.*
3. **Two programmes, not four pillars** — Education and Healthcare, with Agriculture and Economic
   Empowerment built into the school.
4. **Fr. Peter is shown as Founder and kept low-profile**, at his request.
5. **Nothing about where the money came from.** The site names no donor and says nothing about how
   concentrated income is, at Fr. Peter's explicit request.

## Fr. Peter's notes of 1 October 2026

- **The school at Victoria is "the Victoria Schools", never John Stilley.** The name is gone from every page, and so is
  every photograph showing it: the painted welcome wall and the signboard shots. The new set (WhatsApp, 2026-09-29) is
  in `photos/source/whatsapp-2026-09-29/` (gitignored). Three of its own photos show the signboard: use them only
  cropped below it.
- **The next centre is "proposed near Abuja"**, nothing more precise, until there is a 3-D design or model, and no
  amount until there is a budget. `BUILD_STATUS` reads *Proposed*.
- **Our Model carries "The model, live"**, a gallery built from that set, with his own captions.
- **The home page opens on Fr. Peter with three laughing children** (his selfie, 2026-09-18), chosen so his face
  shows clearly beside the headline (Ethan, 2026-10-01). On desktop the photograph takes the right of the card
  and fades into the dark under the text; on tablets and phones it sits above the text.

## WhatsApp catch-up of 1 December 2026

Everything Fr. Peter asked for on the website between 5 October and 1 December:

- **The school medical outreach** ("Under Health care and IN THE NEWS", 2026-10-23, chased on 11-06 and 11-17) has a
  page of its own, `news-medical-outreach-2026.html`, built from `OUTREACH` in `build.py`. It leads News, gets a
  "latest outreach" section on the school clinics page, and gets a line under Healthcare on What We Do. The figures
  and photographs come from the *Outreach Report Aug–Sep 2026* he forwarded on 11-17 (`docs/source/`, local only).
  ⚠️ **The dates are unresolved.** His message says 9 and 12 October, while the report puts the same two visits,
  with the same numbers, in August and September. The site follows his message. The report's costs are not
  published (no "what a dollar buys").
- **Two articles under "In the press"** (asked 10-05 and 11-17): New York Business Now and American Business Stars,
  both dated July 2026 by their own pages. ⚠️ The Steubenville article names the principal donor; Ethan chose to link
  it anyway (2026-12-01). Nothing on our own pages names him.
- **Not website work, still owed to them:** a `development@` mailbox for Rotimi Padonu (Fr. Peter, 11-24, wrote
  `development@corafrica.org`; the domain is `corafrica.org.ng`), mailboxes for Adewale Ajayi and Fr. Peter
  (Wale, 11-22), "access to the website" (Wale, 11-26), and GitHub login details (asked 12-01).

## Phones and tablets (audit of 1 October 2026)

Every page was captured at 390px and compared with desktop, and the findings were fixed site-wide. The rules
live in the *phone pass* block at the end of `styles.css`, which sits last on purpose so that it wins the
cascade without raising specificity.

- **Heroes stack below 1024px**: the photograph sits above the text, never under it. `hero(pos=)` points the crop
  at an off-centre subject (`HERO_POS` for programme pages).
- **A grid chooses its phone layout**: `grid(cards, cols, m=)`. Use `"rail"` (a swipeable row) for a run of
  like things, `"duo"` (two to a row) for short cards, and `"list"` (ruled rows, no card chrome) for steps and
  reasons. With no `m`, the grid is one column as before.
- **`wide_shot(crop_m=True)`** for a wide photograph of people, which is cropped to 4:3 on a phone. Without it,
  a wide image is treated as a rendering and runs edge to edge.
- **On a phone the questions page folds** (`script.js`). Each answer opens from its question, and without JS
  every answer stays open.
- The alternating photo-and-text rows always put the photograph first once they stack.
