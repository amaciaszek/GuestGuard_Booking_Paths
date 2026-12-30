# GuestGuard booking prototype: handoff for editing

`GuestGuard-Massachusetts.html` in this folder is a clickable prototype of a guest booking site for GuestGuard. Edit this copy. The copy in `C:\Users\Owner\Documents\GitHub\AdamMacInfo\GuestGuard_Booking_Paths` is for the owner's boss. There the prototype is named `index.html`, so refresh it by copying this file over `index.html`.

## What GuestGuard is and what this prototype is for

GuestGuard today sells safety inspections of short term rentals. Inspectors visit a home, answer a room by room checklist (rubric 2.5.5) and the home earns badges. This prototype explores a guest booking site built on those inspections: guests search Boston area homes, see each home's badges and inspection record, and book.

The team and the owner's boss review it to decide the next major steps. They want screens that look like the final product. It is designed mobile first and runs as a website in the phone's browser. There is no store app.

## How the owner works

- The owner reviews screenshots and replies with short corrections. Act on them across every design, not only the one in the screenshot.
- Confirm by checking the result in a browser and reporting what was checked and what was not.
- Back up before each change as `GuestGuard-Massachusetts.before-<name>.html` in this folder.
- Record each change, with the reason, in `GuestGuard-Massachusetts-CHANGES.md`. Sections are in order, newest last.
- Do not commit or push without being asked. The GitHub repo `amaciaszek/GuestGuard_Booking_Paths` is public, and the Airbnb photos in the file are only cleared for a private review.

## Writing rules for all text, including text on screens

From the owner's global instructions:
- Plain words. State each idea once.
- No em dashes, no semicolons in prose, no middle dots as separators.
- No improvised hyphen compounds, gravitas words (crucial, robust, leverage), or "not X, it's Y" phrasing.
- Run the `unsloppify` skill on any text document you deliver. Chat replies follow these rules without the skill.

## Product rules the owner has set

These were set by the owner through reviews. Keep them unless the owner changes them.

Content on guest screens:
- Write as the final product. Do not use demo, sample, simulated, practice or "for review only" on guest, host or inspector screens. The board and the review bar are tools for the team and may say prototype.
- Search shows only homes that passed GuestGuard Basic Certification. So do not label homes "Certified" in search, since every home there is.
- Do not show fix history ("Certified after fixes", rounds, fix dates) to guests. The reports were built from real inspection patterns only to look realistic.
- Do not show check counts ("All 96 checks passed"). Guests care about badges.
- Do not highlight smoke alarms, fire extinguishers or exit checks. Every listed home has them.
- List bedrooms before baths ("1 bedroom, 1 bath").

Badges:
- Search cards show badge images only, without names. Tapping a badge opens a sheet that explains it (`badgeinfo` action).
- Badges on photos (G and H) sit directly on the photo with a drop shadow, with no white label behind them.
- Badge size depends on the card layout (CSS variable `--bs`).
- The Badges menu offers Current badges, Label chips, Teal tiles, Line seal, Solid mark, in that order.

Filtering:
- The "Your trip" needs replace the old must-haves and badge filter: With a baby, With pets, Traveling solo, Step-free, Parking, Private entrance, Near the T, Workspace (`NEEDS` array). Pets, solo and step-free follow badges. The rest follow the listing.
- The price filter is a bar chart with minimum and maximum handles. It is always visible on desktop and opens as a sheet on mobile.

Phones and layout:
- The mobile view sits in a phone body: iPhone 15 in Safari, or Galaxy S25 in Chrome. Safari's bottom address bar and Chrome's top bar are part of the design and take real space.
- The mobile search header is one row: a small shield, the search field, and the filter button inside it. It slides away while scrolling down.
- Design I (internal M) is the livelier option. Keep it calm: six set colors, no text that changes size while scrolling, nothing playful.

Review tools:
- Compare (side by side) exists but is not the default.
- There is no presenter mode. Do not add one.

Visual style:
- Avoid signs of AI-generated design: purple or indigo, gradient text, glow, emoji icons, Geist or Inter, cream with serif headings, boxes nested in cards, tracked uppercase labels over headings, arrows in button text.
- The font is Public Sans. Archivo is used for headings in design I only.
- Corner radius is 4, 8 or 12 px.
- The owner chose to keep the small icons in front of facts.

## The nine designs

Route keys stayed as they were when the designs were first built, so saved links keep working. People see the letters A to I. The `shown` table in the script maps one to the other, and `relabel()` swaps letters in the Platform plan text.

| Shown | Key | Name | Mobile functions | Desktop functions |
|---|---|---|---|---|
| A | A | Photo first | `browseA`, `detailA` | `pcPhotoResults`, `pcPhotoHome` |
| B | C | Inspection first | `browseC`, `detailC` | `pcCheckResults`, `pcCheckHome` |
| C | D | Total cost | `browseD`, `detailD` | `pcCostResults`, `pcCostHome` |
| D | E | Room tour | `browseE`, `detailE` | `pcTourResults`, `pcTourHome` |
| E | F | Map & guide | `browseF`, `detailF` | `pcMapResults`, `pcGuideHome` |
| F | J | Merged candidate | `browseJ`, `detailJ` | `pcJResults`, `pcJHome` |
| G | K | Photo tour, map on request | `browseK`, `detailK` | `pcKResults`, `pcKHome` |
| H | L | Map with a photo sheet | `browseL`, `detailL` | `pcLResults`, `pcLHome` |
| I | M | Color and motion | `browseM`, `detailM` | `pcMResults`, `pcMHome` |

Every design has the account modes Guest, Host and Inspector, each with its own bottom bar from `roleTabs` (signed in, guests get Explore, Saved, Trips, Inbox and Account in all nine designs). Signed out, the bar is Explore, Saved and Log in, and Log in opens the Account page. Keys K, L and M lead with photos (`photoDirs`).

Code comments inside the script still name designs by their keys. `browseB` (a travel journal design) and `browseG`, `browseH`, `browseI` (with `pcFind*`, `pcNeed*`, `pcRecord*`) belong to retired designs. They are not on the board, but key J reuses many of their helpers, so check before deleting any of them.

To add a design, add its key to `shown`, `directions`, `browsePages`, `detailPages`, `pcNames`, `pcBrowsers` and `pcHomes`, and to `newNav` or `photoDirs` if it needs them.

## File layout

The file is about 11.8 MB and has about 6,100 lines. The interface code is the first 540 KB. Everything after the comment `END OF INTERFACE CODE` is assets.

1. `<head>` and a comment that points here.
2. `<style>`: all interface CSS, from line 18 to about line 1812.
3. Icon sprite `<svg>` (Lucide icons, `#icon-<name>`).
4. The interface `<script>`, from about line 1926.
5. `END OF INTERFACE CODE`, then `<style id="gg-live-assets">` with the live site's images as `.gga-<key>` classes (see below), then a second `<style>` with the photos as base64 JPEG classes (`.barn0` to `.barn4` and so on, five per home), the fonts, logos and badge images. After it come the licenses (Lucide, Public Sans, Archivo), then a `<script>` holding `const geography` (the map outline) and `start()`.

Do not open the file whole. Read the interface by extracting it:

```
python -I -c "import sys;s=open(sys.argv[1],encoding='utf-8').read();open(sys.argv[2],'w',encoding='utf-8',newline='').write(s[:s.rfind('END OF INTERFACE CODE')])" GuestGuard-Massachusetts.html ui.html
```

## Data in the script

- `homes`: 25 Boston area Airbnb listings with name, city, neighborhood, `rate` (nightly), `max` guests, `beds`, `baths`, `tags`, `story`, `good`, `safety` (items the listing names), `town` (longitude and latitude), `photos` (class name to caption), `source` and `url`. After loading, each home also gets `id`, `images`, `x` and `y` on the map.
- `GG_REPORTS`: 20 inspection reports keyed by home index. They were built from the patterns in real GuestGuard inspections and do not describe these homes. `homes.forEach` attaches each as `h.rep` and derives `h.checks`, `h.openItems` and `h.notProvided`.
- `GG_DETAIL`: rubric 2.5.5 questions a guest can see, with stand-in answers per room, for the room by room view in the report.
- `BADGES`: badge names and descriptions taken from the GuestGuard platform.
- 18 homes are certified and appear in search. Highland Park Victorian and Maverick Square Roof Deck have open items and belong to the demo host (`hostIds`). Five homes have no report.
- Universal Access was given to Leather District Loft, Carson Beach Apartment and Newbury Street Condo so step-free has results.

## State, routing and rendering

- State: `q` is the trip (area, dates, guests, `tags`, `needs`, price `minp` and `budget`, rooms, sort). `mode` is the design key, `page` the screen, `home` the open home, `role` the account mode, `desktop` the device, `stage` the board's browse or home view.
- `results(t)` filters and sorts the homes for a trip.
- Routes are hashes: `#<key>/<page>/<home id>`, with `/desktop` added for desktop. Also `#board/browse/0`, `#board/home/0` and `#compare/K,M:d/browse/6` (`:d` puts that pane on desktop). `loadRoute()` reads the hash and `routeNow()` writes it.
- `render()` draws the review bar (`setBar()`) and then the board (`board()`), Compare (`compareHTML()`) or a design (`currentApp()`). `rerender()` redraws in place.
- Markup is built as template strings. `btn(act, html, cls, label, attrs)` makes a button with `data-act`. One document click listener splits `data-act` on `:` into action, value and extra, calls `studioClick()` and then runs a large `switch`. New actions go in either switch.
- Sheets (filters, price, report, badge details) open through `panel(title, html, cls)`.
- Saved homes, trips, messages, the badge style and the phone choice are kept in localStorage under keys that start with `gg-boston-private-v1-`.

## How the board previews work

The board draws each design with `appHTML(d, key, h, true)` inside a `.frame`. A ResizeObserver (`sizer`) scales each preview to 390 px wide for mobile or 1280 px for desktop. Previews are inert.

CSS for a design is written as `:is(#app,.frame>.app) ...` so the open design and the board previews get the same styles. Phone rules use `:is(html.phone #app, html .frame>.app)`. When you add CSS that targets `#app`, use the same form, or the board will look different from the open design. The owner noticed this before.

The status bar color comes from the top of each screen: `phoneTint()` for the open design and `previewTint()` for the board. Photos and the map are skipped.

## Editing safely

- Make each change with a short Python script that replaces exact text and asserts how many times it occurs, then writes with `newline=''`. Put new CSS before the last `</style>` that comes before `END OF INTERFACE CODE`.
- A syntax error in the script blanks the whole page. Check the console after every change. A repeated `const` name has caused this before.
- Code that runs inside the board previews has no `#app` id. Use `currentApp()` for the open design.

## Checking changes

The browser tools cannot script a `file:///` page, so serve a copy:

```
python -I -m http.server 8765 --bind 127.0.0.1
```

Run it from a folder holding a copy of the file as `index.html`. Add `?v=<n>` to the URL after each change to skip the cache. Set the viewport to 1280 by 1000 to see the phone body and the review bar. For each change:

- Open every affected design on mobile and desktop, on both the search and property pages.
- Check the board (`#board/browse/0` and `#board/home/0`) as well, since it renders differently.
- Try both phones (iPhone and Galaxy buttons in the review bar) when the change touches the mobile layout.
- Read the console for errors.

Tell the owner that tests ran on the local server and not on the file opened from the folder.

## Privacy and data

- The photos are from public Airbnb listings and are not licensed. They are fine for a private review only.
- The reports were built from the owner's production MongoDB and Supabase exports. Nothing from those exports is in the file word for word. Do not ask for database access or credentials. If more data is needed, the owner runs read-only exports. The script and instructions for that are in `C:\Users\Owner\Documents\guestguard platform walthrough\claude\inspection-export`.
- Do not open or print `.env` files in the GuestGuard source folders.

## Known gaps

- On desktop in G, H and I, the Filters chip does not count picked trip needs.
- The review bar wraps onto two rows at about 1,280 px wide.
- Compare has not been tested with the file opened straight from the folder.
- `GuestGuard-Massachusetts-CHANGES.md` and `GuestGuard-design-review.md` use the old letters in their earlier sections. Both have a note with the mapping.

## Other files here

- `GuestGuard-Massachusetts-CHANGES.md`: every change and its reason.
- `GuestGuard-design-review.md`: the design critique that led to designs F to I.
- `GuestGuard-Massachusetts.before-*.html`: backups from before each change, newest last by date.
- The original inspection reports, before they were embedded, are in `C:\Users\Owner\Documents\guestguard platform walthrough\claude\inspection-samples`. The badge artwork came from `C:\Users\Owner\Documents\guestguard platform walthrough\claude\badge-directions`.

## Rebuilt current site
`site`, `hostportal`, `inspectorportal`, `help`, `login`, `checkemail`, `confirmed` and `join` rebuild the current GuestGuard site from `C:\Users\Owner\Documents\GitHub\AdamMacInfo\guestguard-platform-next`. They are listed in `siteKeys`, live in `rolePages`, use the `lv*` classes and show no design header or bottom bar. Keep them faithful to that source: copy text word for word and take sizes from its Tailwind classes. Do not add marketing pages.

- Source map: `sitePage` = `app/page.tsx` with `WelcomeBanner`, `HeroSearch`, `FeaturedProperties`, the How It Works and portal bands, the flip cards, the More About cards and the footer. `hostPortalPage` = `app/host-portal` (tasks bar, Host Training, `PropertiesDisplay` with `HostPropertyCard`, `HostPagination`, Inbox). `inspectorPortalPage` = `app/inspector-portal`. `helpPage` = `app/support/page.tsx`. `loginPage` = `app/login` (`LoginWidget`, login and sign up modes, `loginMode`). `checkEmailPage` = the pending confirmation screen. `confirmedPage` = `app/auth/email-confirmation` (5 second countdown, `ggTick`). `joinPage` = the onboarding select-role step with `OnboardingProgress`.
- Nav: `ggNav()` is the live NavBar (80 px, logo 120 by 48, theme switch, cookie button). Desktop shows the four portal links and a user icon. Phones show a menu icon. Both open `ggPop()`, a popover placed under the button that opened it, closed by an outside click or Escape. Signed in, the user menu shows the name, email, Settings, Support and a red Logout. Signed out it shows Login and Create Account.
- Guest pages: `isMerged()` is true for guest pages that are not in `siteKeys`. On those pages the live nav is replaced by each design's own header, picked from `headStyle` by design key: `ggBar(key,h,d)` on phones and `pcTop(detail,d)` on desktop (class `gh-<style>`). Styles: A light, B (key C) brand dark, C (key D) tint, D (key E) title, E (key F) teal, F (key J) outline with a labelled Filters button, G (key K) bare raised pill, H (key L) light with the search floating over the map, I (key M) ink. On property pages A, G, H and I float back, share and save over the first photo (`floatHome`) and turn solid after 200 px of scroll (`solidhead` class). Lists scroll the header away (`scrollAway`). The theme switch and cookie button are not on guest pages: Appearance and Cookie settings are in Account on phones and in the desktop account menu (`ggPop` kind `user` when merged), which also links the home page, Host Portal and Inspector Portal. The live site pages keep the live nav with both controls.
- Flow: sign up (`signupnow` or `authmode:signup`) needs the captcha box, then `checkemail` moves to `confirmed` after 2.5 seconds, Continue Now or the countdown opens `join`, and Continue opens the portal for the first role picked (host, then inspector, else guest). Host card task chips open Host Today, inbox rows open the host inbox, the Actions select opens the property (View Safety Information) or Host Today (Review Inspection).
- Assets: `<style id="gg-live-assets">` after the END marker holds the live site's `public/` images as base64 classes: `gga-navlogo`, `gga-logo`, `gga-logodark`, `gga-g`, `gga-certified`, the badge images `gga-b-allstar`, `gga-b-accessibility`, `gga-b-amenities`, `gga-b-pet_friendly`, `gga-b-solo_traveler`, and the listing logos `gga-airbnb`, `gga-vrbo`, `gga-booking`. Use them with `class="gga gga-<key>"` and a height or width. The Geist font is embedded as `GeistLive` and used on the rebuilt pages and the nav. The live favicon is the page icon.
- Unused in the live app and left out: `file.svg`, `globe.svg`, `next.svg`, `vercel.svg`, `window.svg`, `zurich_flyover.jpg`.
- Data shown: host cards use the three `hostHomes()`. The Gold, Silver and Bronze tier badges are removed from the prototype and its assets, because GuestGuard now uses badges only. Listings are Airbnb for every home, plus Vrbo or Booking.com for some. The inbox has four made up threads.
