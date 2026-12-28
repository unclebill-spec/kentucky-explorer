# Changelog: Kentucky Explorer

Live site: https://unclebill-spec.github.io/kentucky-explorer/. Times are US Eastern.
Entries before Oct 1, 2026 ~6 PM were reconstructed from the git history (which used generic "Publish <date>" messages) and from the
dated backups and publish logs on the work box. Newer entries are added by `publish.sh -m "message"`.

## 2026-12-28
- 10:22 ET: Browser pass 2026-12-28: removed 633 Cherry Wood Dr, Elizabethtown and 1989 Greentree Dr, Richmond (off market); 2616 Calgary and 504 S Kentucky Ave now contingent; 311 Linda Ln now pending; 1312 Kirkwood Dr back to for sale; W Arch St kept Pending

## 2026-12-24
- 10:06 ET: Browser pass 2026-12-24: removed 3200 Bement St, Paducah (off market) and 427 Morningside Dr, Elizabethtown (now rental); 134 Sears Cemetery Rd, Somerset now contingent; 201 Sycamore St, Elizabethtown now pending; W Arch St kept Pending

## 2026-12-21
- 10:11 ET: Browser pass Dec 21: KY removed 6 sold/off-market Zillow listings; 226 S Scott St contingent; 155 Woodlawn Ct back to for sale
- 10:09 ET: Browser pass Dec 21: KY Zillow batch

## 2026-12-17
- 10:17 ET: Browser pass Dec 17: KY Zillow batch, 1 off market removed (Danville 703 East Dr), 1 price drop (Elizabethtown 107 Teaberry Ct to 299,999), 2 contingent

## 2026-12-14
- 10:09 ET: Browser pass Dec 14: -3 sold/off-market, 1 price drop

## 2026-12-10
- 10:05 ET: Browser pass Dec 10: 3 listings off market/sold/rental removed, 6 now pending/contingent (Zillow)

## 2026-12-08
- 14:00 ET: Weekly sweep 2026-12-08: +4 new near-hospital (441 Russell St Danville, 616 E Main St Danville, 545 Folkstone Dr Lexington, 1622 Farmer Ave Murray; photo-reviewed, drive <=10 min); perm RN jobs not refreshed (collector timed out, previous 1728 kept); W Arch St Madisonville still Pending

## 2026-12-07
- 10:04 ET: Browser pass (Zillow): -2 off market (Vicco 4663 Perkins Madden Rd, Ashland 2135 Moore St); 8 status updates (contingent/pending); 38 listings re-confirmed

## 2026-11-16
- 11:07 ET: State switcher: add Nebraska, South Dakota, North Dakota
- 10:08 ET: Fix: restore listings (previous publish ran with an emptied listings.json); removed sold 184 Osborne Rd and off-market 1085 Spring Br
- 10:05 ET: Browser pass: removed sold 184 Osborne Rd Pineville ($299,900) and off-market 1085 Spring Br Jeremiah (Zillow, Nov 16)

## 2026-11-14
- 02:45 ET: Add Houses (no-land homes) and Towns (townhomes/apartments/condos) layers data

## 2026-11-05
- 10:13 ET: Browser pass: removed off-market 2891 State Route 469 Keaton (Zillow, Nov 5)

## 2026-10-22
- 12:27 ET: Near-hospital homes: +6 from a fresh Realtor.com search (Somerset, Hopkinsville, Glasgow, Elizabethtown x2, Madisonville)

## 2026-10-08
- 00:16 ET: New right-side 'Hospitals' filter button: shows every hospital on the map, including hospitals within ~15 mi over the state line, with the icons they already have. While it is on, hospitals are drawn larger and on top, every trauma center sits above every other hospital (single pins and groups), and other pins shrink underneath. Hidden in Anna mode. Shared app code, same on every map.

## 2026-10-07
- 20:48 ET: Active filter on top: whatever right-side button or Top 10 list is selected (Target, Bargain, 50+ ac, Cave, Falls, Jobs, Anna's buttons, a Top 10 list...) now draws its pins 1.4x larger (its groups 1.15x) and above every other pin; always-on pins (trauma centers, airports, cities...) stay visible but smaller (0.72x) and underneath while it is on. Turning the filter off restores the normal map exactly (shared app code, same on every map).
- 17:33 ET: Target store cards: the location row now reads 'County: Boone County' (shared app code, same on every map).
- 17:14 ET: Target stores layer: every Target in Kentucky (15, Target's own store directory) plus 14 within ~15 mi over the line (OH 9, IN 4, TN 1; tagged, not counted in county stats). Small red bullseye pins (grouped, faint dots when zoomed out), right-side 'Target' button, store cards with address, phone, regular hours and services, share links #target=<store number>, and the nearest Target (OSRM free-flow drive time) in every property card's Nearby section.

## 2026-10-05
- 23:01 ET: Add North Carolina to the state switcher (new North Carolina Explorer); shared Anna code: per-state wording + estimated-pay labels
- 21:06 ET: Permanent RN jobs: cardiac cath lab postings are now hidden like the other cath lab jobs. 6 jobs (5 'RN Cardiac Cath Lab' at Saint Joseph Lexington / East and Owensboro Health, plus a Norton educator post titled 'ED, Cath Lab, IR') were filed under step-down because the word 'cardiac' matched before 'cath'; any job whose title or unit names the cath lab is now Cath lab / IR. Cath recovery, cath-lab step-down and holding jobs stay in.

## 2026-10-04
- 20:37 ET: Fix: hospital-drive line on 71 near-hospital home cards no longer says '(estimate) (estimate)'; permanent RN jobs: Ephraim McDowell's 40 jobs kept after its career site returned 0 this evening (new per-employer guard)
- 16:04 ET: Border: caves and waterfalls on the property from neighboring states (bat / waterfall pins)
- 14:43 ET: Caves and waterfalls on the property: flying-bat and waterfall pins + groups, 'Cave' and 'Falls' buttons, Map key, card with the listing's own words, acres, price and Nearby
- 11:11 ET: Border: 50+ acre lots under $250k from neighboring states (black star)
- 10:19 ET: 50+ acre lots under $250k (land or home): small black star pins + groups, '50+ ac' button, Map key row, card with acres, $/acre, dwelling and Nearby
- 08:19 ET: State switcher: shrinks and scrolls sideways on narrow phones (10 maps)
- 07:31 ET: State switcher: add New Hampshire (10 maps)
- 06:12 ET: State switcher: add Utah (9 maps)

## 2026-10-03
- 20:53 ET: State switcher: add Idaho (8 maps)
- 18:30 ET: State switcher: Montana and Wyoming added
- 17:07 ET: Pin the bottom Top 10 pill row snug against the bottom-left edge of the map (5 px + safe area, same place on every window size, after cards open/close, resizes and full screen); zoom, scale and OpenStreetMap credit move up with it and stay uncovered; on short windows (e.g. 1366x600 above the Windows taskbar) the right-hand filter column now fits above Areas instead of being cut off
- 16:30 ET: Fix the bottom Top 10 pill row on desktop: after a window resize or full-screen change while a card was open the pills were measured while hidden and collapsed into two tiny overlapping pills at the left; the row now re-measures when it is shown again, pills size to their full titles and the row widens to hold exactly 3 whole pills (one pill per mouse-wheel notch, swipe and snap on phones unchanged)
- 15:51 ET: Bargains are purple with a star everywhere: the right-side Bargain filter button (column and landscape wheel), the Map key heading, the deal note on cards and the Top 10 'Bargain' mark now use the same purple star (#8e24aa) as the bargain pins and Deals pill instead of the yellow emoji
- 15:32 ET: Border items: pins up to ~15 mi outside the state line that meet this map's own criteria, from Tennessee (homes, jobs, hospitals, graded schools...) plus Ohio, Indiana, Illinois, Missouri, West Virginia and Virginia. Same icons, filters, Top 10s and share links; each card is tagged with its state; county/town stats and appeal scores unchanged (explorer/border.json, shared border_build.py + build.py hook + app.js/style.css)
- 14:35 ET: Purple bargain icon (pins, groups, Map key, Deals pill); bottom Top 10 pills show exactly 3 whole buttons and snap one button or one page at a time; right-side filter buttons scroll with the mouse wheel and wheel events over them no longer zoom the map
- 13:59 ET: Add ski areas and notable mountain peaks layers: ski/peak icons, cards with trails, lifts, snowfall, season, ticket and pass prices (season + source labeled), discounts, special days; peaks with elevation, prominence, activities, estimated summit weather; Ski and Peaks solo buttons, Map key, zoom tiers, share links #ski= / #peak=
- 12:48 ET: State switcher: add Vermont (KY / MA / ME / TN / VT)
- 11:59 ET: Shared app sync: optional per-state cabin category (ST.cabin, off here) and per-state caps; no change to Kentucky labels, filters or listings
- 10:52 ET: State switcher: add Maine (new Maine Explorer); Compare areas shows n/a for a missing school result
- 07:53 ET: Shared app.js: generic per-state 'mega-block opens city page' setting (ST.cityPage, used by Massachusetts' Boston and Tennessee's Nashville and Memphis). Kentucky has none, so nothing changes here.

## 2026-10-02
- 19:40 ET: Shared app.js: Top-10 pill carousel no longer clones pills when they all fit (MA showed 'Deals' twice); home price labels and Max price menus read configurable caps (ST.caps, Kentucky unchanged: $500k / $425k / $325k); secscan 'sk-' key pattern no longer matches mid-word (false positive on job URLs).
- 18:30 ET: State switcher: add the Massachusetts Explorer (KY | MA | TN); shared app code now supports town-based states (County/Town wording) and a list of other states
- 08:21 ET: Fix: restore Crittenden St Owensboro to live Zillow price $250k (stale nh_built had overwritten the refresh)
- 02:08 ET: Faster load and smoother zoom, same look: one county canvas until the first zoom-in or idle time (borders + faint dots on it), the dot canvas no longer redraws twice per zoom/pan, fade updates at most once per frame. Map credit: Leaflet link and flag removed, the linked OpenStreetMap credit is a tiny line at the bottom left above the scale (clear of the pills and side buttons)
- 00:29 ET: AGENTS.md: zoom-reveal test notes (pin-free-point test helpers now avoid groups)

## 2026-10-01
- 23:54 ET: Zoom reveal: county colors fade smoothly as you zoom in (full statewide, about 0.1 at town zoom; county lines stay); statewide only trauma I/II, airports, businesses, odd buildings, bargains and cities are icons and everything else is a faint dot that turns into its icon a few kinds per zoom step (7.5 standouts to 11 minor history); close pins of one kind group into a bigger copy of their icon with a count (tap to zoom in, a Back step; all split from zoom 13)
- 22:47 ET: KY | TN state switcher on: the new Tennessee Explorer is live (switcher inside the Search panel next to Layers, plus 'Switch to the Tennessee map' in the Top 10s menu)
- 22:31 ET: More map space: the map key and the search bar + Layers now start collapsed as two small pills, 'Map key' (top left) and '🔍 Search' (top right); tap to expand, tap again, tap outside, Esc or the phone's Back to collapse; profile pills move up (into the top row in landscape); app code now shared with the upcoming Tennessee Explorer (state switcher hidden until it's live)
- 21:25 ET: Top 10 bubbles moved off the map into a bottom row of pills (Deals, Odd Bldgs, Biz, ER Travel, Other Travel, Bonuses, Perm ER, Perm SD/MS, Perm ICU): a looping sideways carousel with momentum and snap, hidden while a card is open; landscape phones get the right-hand buttons as a looping vertical wheel; full-screen button (⛶) with an Add to Home Screen hint on iPhone
- 20:46 ET: Permanent RN jobs layer: blue nurse hats per hospital (top listed pay or count; travel hats now red), hospital job lists, county 'Permanent RN jobs' tile + list, specialty/FT-PT-PRN/shift/pay/role/bonus filters in Layers and profiles (Bill's default leaves out OR, cath lab, women's, NICU, peds), Top 10 bubbles: Sign-on Bonuses, Perm ER, Perm Step-down + Med-surg, Perm ICU (general); routine refresh runs the collector
- 19:50 ET: Climate + Compare areas: NOAA 1991-2020 summer/winter averages on every location card (homes and counties also show rainy days, snow days, snowfall, precip); new #areas page (🏙 Areas button + Top 10s menu) comparing Louisville, Lexington, Bowling Green, Owensboro, Covington side by side with best-value highlights and pros/cons, plus KY-vs-TN pairs (Memphis, Knoxville, Johnson City, Kingsport, Cookeville) on the page, on those 5 county cards and on nearby home cards; all lazy-loaded. FBI crime rows pending (API rate limit)
- 19:14 ET: County focus: closing a county card keeps the map zoomed on that county (refit to the full screen) and shows every pin inside it as a full icon; #cmap= Back step reopens the card; chip ‹ County / ✕; clears on tap outside, double tap or zooming out
- 18:32 ET: Phone features: peek-bar bottom sheet (fixes the small county-fit strip), Favorites with share link, Near me (GPS), Directions on every card, New / ↓ Price badges since the last visit, Compare 2–3 homes, installable PWA, offline service worker. Repo: CHANGELOG.md + AGENTS.md; publish.sh takes a commit message, adds CHANGELOG entries, pulls before work and push, and scans for secrets before every push
- 17:50: **Double tap toggles zoom.** Leaflet's double-click zoom is off. Zoomed in → flies out to the statewide start view; at or near the start view → zooms in on the tapped spot (fits the county under it, else zoom 10). Mouse double-click does the same. Single taps wait 250 ms, so a double tap never opens a card. Each double-tap zoom is its own Back step.
- 17:04: **Profiles P1–P4.** "All / Bill / P2–P4" pills top-left. Each has a settings panel with Housing, Jobs, Area/commute and Layers filters. Profiles are saved in the browser and filter pins, Top 10s, county counts and lists. Share link: `#profile=`. Lazy-loaded (`profiles.js` + `data/pf.js`).
- 17:04: **Solo layer buttons** (right-hand stack): Jobs, 5+ ac, 1+ ac, Near-hospital, Bargain, Biz, Odd buildings, Sights, School, All. Each shows only that kind at every zoom (trauma centers, airports and cities stay). Grid clusters appear when more than 250 are in view while zoomed out.
- 17:04: **County tap zoom.** Tapping a county or sweet-spot zone fits the county into the map area the card doesn't cover. Back / X restore the earlier view.
- 16:11: **Back stack.** Header "‹ Back"; X returns to the list the card came from, or to the map. The phone Back button restores the map view and scroll position. In-page links go through history.
- 15:47: **Tap tolerance.** The nearest pin within 30 px wins (1.5× rule), with a chooser popup for close calls and 44 px invisible hit areas. **Expand / full-screen card** (⤢, `&full=1` deep links). **5 largest cities** (Census V2025) with skyscraper icon and population label, `#city=` links.
- 14:51: **Phone speed-up.** Ready time 6.1 s → 1.1 s on a throttled phone (412×915, 4× CPU). Changes: lazy point layers, `data/core.js` + per-county detail shards (`data/d/`), terser-minified app.js, start view set before layers, smaller transfer (925 → 511 KB).
- 13:39, 14:07: **Top 10 lists.** Deals of the Week, Odd Buildings, Businesses for Sale, ER Travel Jobs, Non-ER Travel Jobs. Five bubbles south of Kentucky, a "🏆 Top 10s" menu and share pages. Cath-lab jobs are excluded.
- 12:50 – 13:12: Map icon refresh (nurse caps for pay, star dots for bargains/buildings, house icons) and bargain flags.
- 10:42 – 10:50: **More layers.** Airports (KY + nearby hubs), businesses for sale (< $1M), interesting buildings for sale (< $600k), attractions (amusement / water parks, aquariums, museums, campgrounds), Kentucky standouts. Zoom tiers (level of detail).
- 09:49: **Near-hospital homes layer** (blue house pins): 1,600+ sq ft, 3 bd / 2 ba, under $325k, ≤ 10 min free-flow drive to a hospital, with price / drive / type filters.
- 08:03: Listings refresh plus more home photos and thumbnails.
- 04:04: Listings refresh and share pages for every item.

## 2026-09-30
- 23:08 – 23:19: **Travel-nurse assignments layer** (weekly pay, agency, shift, ranked list `#travel=all`) and **Homes layer** (1+ acre, 3 bd / 2 ba, under $425k) with filters.
- 22:23 – 22:27: **County Appeal score** (0–100 ranking of the 120 counties) as the default county coloring, with "How this score works".
- 21:59: Card thumbnails / photos for items.
- 21:24: **Initial map.** Notable land listings (5+ acres), hospitals and trauma centers, KDE school ratings, colleges, outdoor activities, history (historic sites, coal camps, ghost towns, mines), county metrics, sweet-spot counties, search, Layers panel, per-item share pages, GitHub Pages hosting.
