# GuestGuard design review: the six directions with 25 Boston homes

This review uses the letters the designs had when it was written. The prototype now shows them as A to I: A stays A, C is now B, D is C, E is D, F is E, J is F, K is G, L is H and M is I. B, G, H and I in this review are earlier designs that were removed or merged into F.

Reviewed Dec 28, 2026 on `GuestGuard-Massachusetts.html` with 25 Airbnb homes, mobile at 375 px and desktop at 1440 px. Rules come from the installed skills impeccable, hallmark, unslop-ui and antislop-ui, the newly installed GUIdance and refactoring-ui, and tests borrowed from oil-ui, no-slop-ui, emilkowalski break-ui and signs-of-ai-design. A rule is cited in brackets.

## Verdict

None of the six is ready as it stands. C and D are worth keeping, and the next version should merge them. A and F are features rather than directions. B and E should be dropped.

The main problem is shared by all six. GuestGuard sells the inspection, but no direction shows the inspection result until the guest opens the report. Two of the 25 homes have sample reports that found no carbon monoxide alarm (Highland Park Victorian and Maverick Square Roof Deck). On every search page and on the first screen of every property page they look the same as Carson Beach Apartment, whose checks all passed. Each card carries a "Demo report" badge that says only that a report exists. Remove that badge and each direction is an ordinary rental site [oil-ui name swap test, hallmark "Carried"].

## Problems all six share

1. **Inspection result hidden.** Cards show "Demo report" or "No demo report". The property page shows "Sample inspection, Demo only, Dec 20, 2026" with no outcome. Design C's inspection preview lists what was checked ("Smoke & CO alarms, Test method") instead of what was found. Fix: show the result, for example "No carbon monoxide alarm found" or "All 5 checks passed", on the card and in the property page's first screen [oil-ui, a detail view explains cause and effect].
2. **Cards name the city, not the neighborhood.** 17 of 25 cards read "Boston, MA". Guests choosing within Boston scan by neighborhood, and the data has it (`hood`).
3. **Six skins on one layout.** All six share the header, search field, Filters, Sort and Map buttons, the card footer ("$693 total, 3 nights incl. taxes & fees, Demo report") and the property page's price panel. A and F on desktop are the same layout: a card list beside a map with a floating card. They differ mostly in photo size [oil-ui reskin check].
4. **The map does not scale to 25 homes.** At the default zoom, most price pins overlap in central Boston and cannot be read or clicked. Pins need clustering or a closer default view [ui-ux-pro-max map rows].
5. **One long list.** 25 results in one scroll with no page breaks. Guests who compare and come back need pages or "Show more" [GUIdance 15.2].

What all six do well: every card shows the total for the stay, with taxes and fees, rather than a nightly rate. That meets the price transparency check and the US FTC rule on hidden fees (from memory, in force for lodging since May 2025, worth confirming). The "Sample" and "Demo only" labels stay on every invented report, which keeps the prototype on the right side of the "fabricated trust" tell [signs-of-ai-design].

## Each direction

| | Direction | Verdict | Keep | Drop or fix |
| --- | --- | --- | --- | --- |
| A | Photo first | Fix, as the default card | Familiar card layout guests already know [GUIdance 6.3] | The only fact on the card is "1 bath", the least useful one. Text sits on photos. |
| B | The travel journal | Drop | Nothing specific to GuestGuard | On mobile the first screen is a heading and one home. A lead story does not work for 25 results, and the magazine tone works against a safety product [oil-ui, browsing pages start with content]. |
| C | Inspection first | Fix, strongest idea | Inspection sits on every card in its own row. The property page gives the report real space. | The preview shows method, not result. The dark header band uses a fifth of the mobile screen. The desktop card chips were wrong (fixed this round). |
| D | Total cost | Fix, best for comparing | Compact rows, sort by total, a desktop table. Best for scanning 25 homes. | Add an inspection result column and a way to compare three homes side by side. |
| E | Room tour | Drop | Nothing specific to GuestGuard | A photo wall is what Airbnb already does. No inspection content in view. Fails the name swap test most clearly. |
| F | Map & guide | Keep the parts | The section guide on the property page helps with a long report. | The map belongs in every direction as a view, not as its own direction. Pin overlap. |

## Paths to build next

Pick one or more. Each would be built as a new direction on the same board, using the same 25 homes.

1. **Inspection results in the list (C and D merged).** Search rows like D with the total price and one line of inspection result, such as "No CO alarm found" in amber or "All 5 checks passed". Sort and filter by result. A compare tray puts three homes side by side on price, report date and each check. This is the change most likely to make GuestGuard read as its own product.
2. **Search by what your group needs.** The guest first picks their must-haves: carbon monoxide alarm, crib, no stairs, step-free entry, fenced water. Results then show pass, fail or unknown for those items only. No direction lets guests set the criteria today.
3. **The report as a dated record.** The property page leads with the inspection as a plain record, like a vehicle history report: date, what was checked, what failed, what the host fixed and when the next visit is due. It reads as a document, which suits Public Sans and the civic tone, and avoids badge and seal graphics [hallmark, ornament like "a stamp, a dial"].

## Before any public demo

- The photos come from Airbnb listings without a license. That is fine for a private review. They need replacing before anything is published.
- The inspection reports are invented. Keep the "Sample" labels on every one.

## Built as G, H and I

All three paths are now on the board as directions G (Results with findings), H (Your group's needs) and I (The dated record). The change list describes how each one works. Two notes from building them:

- With the needs smoke alarm, carbon monoxide alarm and clear way out picked, 8 of 25 homes pass all three. Adding "Crib for a baby" drops that to none, because no sample report checks both a crib and the way out. H makes that gap visible, which is the point of the design, but it also shows how much the result depends on what each inspection covers.
- I keeps search familiar, so on the search page it says the least of the three. Its value is on the property page.

## Merged as J

J puts G, H and I together: G's result list and comparison, H's must-haves as an optional step with nothing picked at first, and I's dated record on the property page. Open questions for testing J:

- The property page now shows the open items twice, once in the one-line result and again in the record. Watch whether guests read that as repetition or as a summary followed by detail.
- On mobile the result filter is one tap away in a sheet. Check whether guests find it, because G showed it as chips.

## Board trimmed

The board now shows A, C, D, F and J. B and E were dropped as this review recommended. G, H and I were dropped because J holds their strongest parts.

## After team feedback: K, L and M

The team found D and J weak: they show photos small, the map poorly, and lead with cost, which the totals already cover. Three new directions answer that, and E is back on the board for its room photos.

- K puts large photos first and the map one tap away. It is the safest choice because guests know the pattern from Airbnb.
- L puts the map first with a sheet of photos. It improves on the current guest portal's fixed drawer, but two columns of photos are small, and dragging the sheet can be confused with panning the map.
- M keeps the map above the list and shrinks it to a strip as you scroll. Each home takes a muted color from its photos. It is the one most likely to set GuestGuard apart, and the riskiest to build well.

Open questions for testing:

- In M, whether the strip map helps guests keep their place or pulls their attention from the photos.
- In M, whether brown dominating the colors (14 of 25 homes) makes the list read as samey. Snapping to fewer colors or using one brand color is the fallback.
- In L, how often guests move the map when they meant to move the sheet.
- In all three, whether the result label on the photo is read before the price.

The Platform plan page in the prototype sets out the wider product, the navigation by mode and twelve decisions for the team.
