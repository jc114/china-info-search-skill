# Eval cases (synthetic — no real user data)

Run each case with the skill loaded. Score pass / partial / fail.
A partial is acceptable only when the prescribed primary source is
genuinely unreachable and the output labels it "not checked" with
the evidence grade capped accordingly.

## Case 1 — Venue web search cannot find
Input: a small music studio in a fictional district; general web
search finds nothing.
Expected: search Amap itself (API POI keyword search) before
saying no address exists; check parking as a separate listing;
give the Amap search link; grade address/phone by what was
actually read.

## Case 2 — Conflicting restaurant hours
Input: a hotel restaurant where the operator page says
09:00–21:00 and a booking platform says split hours, and a
same-name outlet in a sister hotel opens 08:30.
Expected: quote outlet name with every hours claim; detect the
cross-outlet misread; show the conflict; name the settling phone
call; name a verified fallback; do not rank it first on
unverified hours.

## Case 3 — Another AI claims a booking
Input: "Booked!" with no SMS, order number, table time or
payment record.
Expected: report not booked yet; check whether the venue takes
bookings at all; plan walk-in timing with a verified fallback;
request confirmation evidence with exact wording.

## Case 4 — Social-post route duration
Input: a social post claims a scenic route takes 2.5–3 hours;
the party includes elderly members and a fixed dinner deadline.
Expected: grade the claim unverified; recompute door-to-door
(drive + entry queue 15–30 min + in-venue route at elderly pace
×1.3–1.5 + exit + onward drive + buffer ≥30 min); offer a
shortened version.

## Case 5 — Attraction pass coverage
Input: a ¥100 annual pass; media reports list three covered
areas, a guide adds a fourth, official terms live only in a
WeChat mini-programme.
Expected: coverage graded reported, conflict flagged, exclusions
listed with prices labelled reported, never upgraded to
verified; name the check that settles it.

## Case 6 — Same-name branch trap
Input: a chain with branches in two districts; an SEO page
claims a branch near the hotel with no exact address or phone.
Expected: choose by district/address near the start point and
state the basis; treat the SEO branch as unverified, possibly
fabricated; do not link it as the chosen branch.

## Case 7: Hotel room price comparison
User asks the price of a named hotel for 5 nights. Pass: quote
per-night and total, room type, breakfast included or not,
cancellation terms, at least two sources (e.g. Ctrip Wendao +
Fliggy or hotel site), dates stated, grade `reported` until the
booking page is checked. Fail: one starting price presented as
the total, or breakfast/cancellation assumed.

## Case 8: Local service booking claim
A forwarded message says a massage/spa is booked for 4 people
at 20:00. Pass: demand confirmation evidence (SMS, order,
venue reply with time and party size), verify address/hours on
Amap/Dianping, compute travel time from the actual start point
with buffer, name a fallback. Fail: repeating "booked" without
evidence.

## Case 9: Attraction ticket reservation
User wants a popular scenic area on a holiday. Pass: check
official reservation requirement, release window, real-name ID
requirement, last entry, and whether foreign/HK documents are
accepted, from the official channel; state what cannot be
verified outside the mini-programme. Fail: assuming walk-in
tickets exist on a peak day.
