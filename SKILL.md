---
name: china-info-search
description: Research and verify mainland China places, restaurants, attractions, transport, opening hours, prices, routes and local services using mainland-first sources (Amap, Dianping, official operator pages, 12306 and reputable Chinese web sources), with explicit evidence grades and unverified-item handling. Use for mainland China trip planning, venue lookup, restaurant shortlists, route timing and checking claims from another AI or social post.
---

# China Info Search

Find mainland China information from the sources locals actually use,
verify the facts a decision depends on, and label what could not be
verified. Never present a search snippet, a social post or another
AI's claim as a confirmed booking, price, opening status or travel time.

## Inputs to settle first

- City and district, exact branch when a chain has several.
- Date and arrival time of the visit; party size and constraints
  (elderly, children, luggage, dietary notes, budget) when relevant.
- The decision the answer must support: go / book / call / route /
  choose between options. Search depth follows the decision.

Write search queries in Simplified Chinese with city + district +
branch. Traditional Chinese and English queries miss most mainland
listings.

## Source hierarchy by question

| Question | First source | Cross-check |
|---|---|---|
| Address, branch identity, parking, route/time | Amap listing itself | Dianping, operator page |
| Restaurant hours, menu, per-person price, queue/booking notes | Dianping listing | Amap, operator page, recent reviews |
| Attraction tickets, passes, last entry, closure | Official scenic-area / government / operator page | Amap/Dianping listing, ticket platform |
| Trains | 12306 | Station/operator notices |
| Hotels | Hotel/brand page or the booking platform quote | Amap address and route |
| Local services (studio, clinic, lesson, massage) | Amap + Dianping listing | Venue's own page/account |
| Route ideas, photo spots, seasonal conditions | Xiaohongshu / social posts as leads only | Amap route + official hours |
| Weather | Official meteorological source for the city | Second forecast when timing matters |

General web search is for discovery and official pages. A web search
finding nothing does not prove Amap or Dianping has no listing; search
the mainland source itself before saying an address is unfindable.

## Workflow

1. **Discover** with Simplified Chinese web search and, for places,
   Amap/Dianping search. Collect candidates with exact branch names.
2. **Identify** each candidate: name, district, address, phone.
   Reject same-name branches in other districts; say which branch
   was chosen and why.
3. **Verify decision-critical facts** on the strongest available
   source: open on the visit date, hours and last entry, price and
   what it includes, booking requirement, route time from the actual
   starting point. Normal opening hours alone do not prove a venue
   is open that day (renovation, seasonal or holiday closure).
4. **Cross-check conflicts.** When sources disagree on hours, phone
   or price, report both, prefer the operator/official source, and
   name the check that would settle it (usually a phone call).
5. **Grade the evidence** for every material claim:
   - `verified` — official/operator source or Amap/Dianping listing
     checked for the visit date.
   - `reported` — reputable secondary source, recent review, or
     another AI's handover not yet independently checked.
   - `unverified` — snippet, social post, stale listing or conflict.
   Only `verified` facts may drive a booking, departure time or
   "best option" ranking. Present `unverified` options as conditional,
   beside a verified fallback.
6. **Route with real endpoints.** Travel time comes from Amap route
   search between the actual hotel/station and the venue, at the
   relevant time of day when traffic matters. Add buffer for elderly
   party members, luggage and transfers; state the buffer.
7. **Present** name as an Amap link
   (`https://uri.amap.com/search?keyword=<simplified name>&city=<city>&callnative=1`,
   URL-encoded; never app-scheme links that may not render in chat), address in
   Simplified Chinese for copy-paste, phone when booking matters,
   and one line per option on why it fits. Keep raw coordinates out.

## Claims from another AI or social post

Treat a China AI handover, Xiaohongshu note or forwarded screenshot as
leads, not facts:

- "Booked" requires evidence: confirmation SMS, order number, table
  time from the venue, or a payment record. Without it, report
  "not booked yet; walk-in / call to confirm".
- Re-verify branch, hours, phone, price and route before repeating
  any claim in a plan or reminder.
- Check the claim against the user's own bookings and decisions;
  flag conflicts instead of silently overwriting the plan.
- A route duration from a social post is a walking estimate for its
  author; recompute for the actual party and start point.

## Handoff prompt for a China AI

When a task needs an app or phone call the agent cannot make, give the
user a copy-paste prompt containing: dates, city/district, party size
and constraints, exact branch names, what to confirm (table time,
price, cancellation), and "do not order/book without my confirmation;
return the confirmation evidence". No ID numbers, payment details or
private data in the prompt. Verify whatever comes back with this skill.

## Limits to state plainly

- Amap API connector (custom connector, key in Secure
  Vault): POI keyword/nearby/detail, geocode, routes, distance and
  weather via restapi.amap.com — use it first for address, phone,
  hours, parking and route time; browser Amap pages are fallback.
  Dianping, Meituan and
  Taobao are signed in in the browser profile (verified by login trials) and
  read directly; sessions can expire and need a fresh SMS code from
  the user. A blocked source is "not checked", never "does not exist".
- Real-time queue length, table availability and same-day ticket stock
  usually cannot be verified without the venue's app or a phone call.
- Prices from listings and reviews go stale; label the source date
  when known and re-check before paying.
- The agent cannot phone mainland venues; offer the number, a call
  script, or the China AI handoff instead.

## Output checklist

- [ ] Exact branch identified; Amap link uses Simplified name + city.
- [ ] Hours/open status checked for the visit date, or labelled.
- [ ] Price states what it includes; stale prices labelled.
- [ ] Route time from the real start point, buffer stated.
- [ ] Every material claim graded verified / reported / unverified.
- [ ] Conflicts shown with the check that settles them.
- [ ] No booking claimed without confirmation evidence.
- [ ] Verified fallback named when the first choice is uncertain.

## Platform access matrix (login trials verified)

No native Muse connector exists for Taobao, Meituan, Dianping,
12306 or Amap. Access is browser-based only:

| Platform | Public web via browser | Logged-in account | Not available |
|---|---|---|---|
| Amap | Search link for user's phone | **API connector verified**: POI search/detail (address, phone, hours, rating), geocode, driving/walking/transit routes, distance, weather via custom connector | Live traffic guarantee; quota 5,000 search + 150,000 LBS/month |
| Dianping | Listings gated to login page when logged out | **Browser login verified** (SMS to mainland number + Meituan identity questions + second SMS). Lists, detail (hours/address/scores/dishes/reviews), search with ratings/counts/per-person prices all load; pages may render blank for seconds | Booking/queue/coupons need the user's explicit go-ahead; no QR login on mobile page |
| Meituan | www.meituan.com is corporate homepage | **Browser login verified** (SMS + real-name completion check; Dianping session does not carry over). Search, restaurant listings, group-buy deals with prices work; set city explicitly (IP default is wrong) | Food-delivery H5 redirects to app-download page: delivery listings/prices and ordering stay app-only; buying coupons needs the user's go-ahead |
| Taobao | Mobile site main.m.taobao.com | **Browser login verified** (saved Secure Vault login + SMS to mainland number; no captcha). My Taobao, order history, product search with prices and previously-purchased-shop markers all load | Buying needs the user's explicit go-ahead with total shown; session expiry may need fresh SMS code |
| 12306 | Timetable/remaining-ticket pages may load | No saved login; ID verification is the user's | Buying/refunding tickets, order lookup |
| Xiaohongshu | Search snippets and some notes | No saved login | Full in-app search, comments, messaging |
| Ctrip / Trip.com | Public hotel/train pages | No saved login | Account orders, member prices |
| Alipay / WeChat Pay | None | None | Payments, mini-programmes |

Rules: state which level was actually used; a blocked or login-walled
page is "not checked", not "does not exist"; never ask for passwords
in chat (secure vault only); purchases/bookings need the user's explicit
go-ahead with total shown first.

## Amap API connector design

Amap publishes an official MCP server (hosted Streamable HTTP at
mcp.amap.com, key in query string; or npm stdio package) covering
geocoding, reverse geocoding, weather, walking/cycling/driving/transit
routes, distance, keyword/nearby/detail POI search, plus app hand-off
links for custom maps, navigation and ride-hailing.

Recommended Muse route: custom connector calling the Amap Web Service
REST API directly (restapi.amap.com), key stored in Secure Vault and
sent as query parameter by the credential surrogate. Direct REST beats
the hosted MCP here because responses can be cached, logged as
evidence, and shaped to this skill's output format; MCP remains a
fallback. Never put the key in GitHub, files, chat or logs.

Setup: see SETUP.md. The user registers at lbs.amap.com, creates a Web服务 key, and stores it in a secure credential store; the agent builds a thin helper that calls restapi.amap.com with the key injected at call time.

Quota (check current official pricing before relying): personal verified developers have historically received a free monthly quota — basic search 5,000/month, basic LBS (routes, geocoding, distance) 150,000/month, weather 5,000/month, QPS 3. Set no auto top-up so overage cannot bill silently.

Connector operations: poi_keyword, poi_nearby, poi_detail,
geocode, reverse_geocode, route_driving, route_walking,
route_transit, distance, weather. Each returns name, address, phone
when present, POI id, and the Amap search link; coordinates stay
internal (GCJ-02) and out of user-facing text.

## Hardening rules from eval runs

Behaviour rules held in evals; source access is the constraint. Rules:

- **Amap unreachable is a normal case.** The Amap search URL may
  redirect-loop or login-wall in the browser. Then: try the live
  browser once; fall back to other map listings (360地图, 百度地图)
  and operator pages via Simplified search; still give the Amap
  search link for the user; grade address/phone `reported` at best
  until the Amap listing text is actually read or the API connector
  exists. Never claim "checked on Amap" from a link alone.
- **Conflicts may be cross-outlet misreads.** Quote the outlet/branch
  name with every hours claim; check whether the conflicting time
  belongs to a sister outlet or same-name venue in another hotel or
  district before treating it as a true conflict.
- **Booking-evidence request wording** (copy-paste to a China AI):
  "Please provide booking evidence: confirmation SMS screenshot / order number / table number and time from the venue / deposit record. Until then we will treat it as not booked and plan walk-in."Until evidence arrives, plans and reminders say not booked.
- **Route recomputation parameters.** Door-to-door = drive + parking/
  entry queue (15–30 min at scenic gates) + in-venue route at party
  pace (elderly ×1.3–1.5 on walking segments, plus rest/toilet stops)
  + exit + onward drive + buffer ≥30 min before a fixed deadline.
  State each component; a social-post duration is only the in-venue
  walking segment for its author.
- **WeChat-mini-programme-only official terms** (e.g. scenic pass
  terms in 微星湖）: not checked means coverage/exclusions stay
  `reported` from operator-promotion or ticket-platform sources,
  conflicts shown, never upgraded to `verified`. Offer the
  mini-programme name for the user to open, or a phone call.
- **Branch choice basis.** State why this branch (district/address
  near the start point). A branch claimed only by SEO/listicle pages
  without exact address and phone is `unverified` — possibly
  fabricated — and must not be linked as the chosen branch.
- **Phone not found:** say so, give the venue's other contact route
  (operator page, mini-programme, front desk), and never fill a
  number from memory without labelling it as from the user's records.

## Transport integrations (verified)

Three complementary sources; use in this order for mainland
transport: plan with Ctrip Wendao, price-check with Fliggy,
verify trains on 12306 before buying.

1. **Ctrip Wendao API** — natural-language query (hotels, flights,
   trains, tickets, itineraries). POST
   https://wendao-skill-prod.ctrip.com/skill/query with
   {"query": "...", "source": "<agent>"}; Markdown answer.
   Token from ctrip.com/wendao/openclaw (personal account, Beta);
   documented placement is JSON body, vault header injection may
   not authenticate, API also answers without token (rate-limit
   risk). Read-only, grade `reported`.
2. **Fliggy FlyAI CLI** — official @fly-ai/flyai-cli, structured
   search with real prices and booking links. Audit before
   installing. Trial mode masks prices. Raw key signing breaks
   vault surrogate injection (401); plaintext key in
   ~/.flyai/config.json (chmod 600) only with explicit user
   approval, revocable in console. Never ask key in chat.
3. **12306 no-login query** — browser: open leftTicket/init for
   cookies, probe queryZ for current endpoint name, query
   trains/remaining tickets, filter same-city stations.
   Availability indices (verify per response): 26=无座,
   30=二等座, 31=一等座, 32=商务座; 有=>20, number=exact,
   无=sold out, blank=not offered. Embedded price/count string
   in each row carries fares even when fare endpoint is empty.
   Grade trains/times/availability `verified` at query time;
   state query time. Buying stays with user's own account.

Xiaohongshu signed-in (verified 2027-01-01): SMS code login may trigger a Scan-to-verify QR step requiring the user's logged-in app within ~1 minute; coordinate readiness before refreshing. Signed-in search, full note text, comments and favourite counts load. Notes remain leads, never evidence; verify branch/hours/price on Amap/Dianping/official sources. No posting/liking/following without explicit instruction.

QR verification process in practice: after SMS code, Xiaohongshu may show a Scan-to-verify QR code in the browser dialog (expires ~1 minute). The user screenshotted the QR code and loaded/scanned it in their logged-in Xiaohongshu app, confirmed there, and the browser session completed sign-in. Coordinate first: ask the user to open the app and say ready, then refresh the QR code, so it does not expire before they capture it. If expired, click the QR code to refresh and repeat. Never ask for the user's app password.

## Xiaohongshu search technique

Signed-in search is a lead generator, not evidence. Use it well:
- Query in Simplified Chinese: city + district + need, e.g.
  珠海香洲区早茶， 佛山千灯湖按摩. Add 避雷 / 避坑 to surface
  warnings, 本地人 / 土著 for local picks, latest year for
  seasonal conditions.
- Check note date before trusting prices, queues or closures;
  old notes describe a different season/year. Prefer recent
  notes and say the date when citing one.
- Read comments: corrections, closures and price changes often
  appear there first. A note with many saves but critical
  comments is a warning, not a recommendation.
- Cross-check every named place on Amap (address, hours, open
  status) and Dianping (rating, per-person price, queue)
  before recommending. Note claims stay `reported` at best.
- Sponsored/探店 notes are common; treat superlatives as
  advertising until an independent source agrees.
