# Setup guide for AI agents

Goal: replicate the platform access this skill assumes, asking the
human only for what only they can do: SMS codes, identity questions,
and entering secrets into a secure credential store. Never ask for
passwords or API keys in chat. Never store secrets in files or git.

## Before you start: explain prerequisites to the user

Do not start setup silently. First explain, in plain language, what
makes this work well, what is optional, and what happens without
each item. Then let the user choose how far to go. Use this table:

| Prerequisite | Why it helps | Without it |
|---|---|---|
| Mainland China mobile number (+86) that can receive SMS | Dianping, Meituan and Taobao logins all verify by SMS to a mainland number; Hong Kong / overseas numbers often never receive the code | No logged-in Dianping/Meituan/Taobao. Research falls back to web search and official pages, evidence capped at `reported` |
| Existing Dianping/Meituan and Taobao accounts on that number | Identity checks ask about past purchases, related addresses, or the verified real name — only an account with history can pass smoothly | New accounts may face stricter checks; some content stays gated |
| Alipay account (for Amap real-name verification) | Fastest path to Amap personal-developer verification via face check | Try other verification routes or an Amap support ticket; eligibility varies by residence |
| A secure credential store the agent can use (vault / secret manager) | API keys and passwords must be entered once, stored encrypted, and injected at call time — never in chat or files | Do not proceed with API/login setup; there is no safe place for secrets |
| A browser the agent can drive, with a persistent profile | Login sessions for Dianping/Meituan/Taobao live in the browser profile and are reused | Every lookup needs fresh login; much more human intervention |
| The user available for a few minutes during setup | SMS codes expire quickly; identity questions need the account owner | Setup stalls half-way; schedule it when the user is present |

How to explain it (adapt, keep it short):

> "To research mainland places properly I use Amap, Dianping,
> Meituan and Taobao directly. That works best if you have a
> mainland mobile number for SMS login codes, accounts on those
> platforms, and Alipay for Amap verification. Setup takes a few
> minutes with you present: you will receive a few SMS codes and
> answer identity questions only you can answer, and enter one
> API key into a secure form — never in chat. Without a mainland
> number I can still research, but evidence quality drops and I
> will label it as such. Shall we set up all of it, or start with
> Amap only?"

Offer tiers: (1) Amap API only — addresses, routes, parking;
(2) + Dianping — restaurant hours/prices/reviews; (3) + Meituan
and Taobao — group-buy deals, product prices, orders. Each tier
is independently useful; do not block tier 1 on tier 3.

During setup, narrate each step before it happens ("a code is
being sent to your mainland number now"), relay identity
questions exactly, and confirm each platform works before moving
to the next. If a prerequisite is missing, say what quality is
lost and continue with the fallback rules in SKILL.md instead of
pretending access exists.

## 1. Amap API connector (do this first — highest value)

1. Ask the user to register at https://lbs.amap.com/ and complete
   personal-developer real-name verification (Alipay face
   verification is usually the fastest path; eligibility varies by
   residence — if blocked, suggest an Amap support ticket).
2. User creates an application, then adds a key with service
   platform **Web服务** (not Android/iOS/JS — those ask for SHA1 /
   package name and are the wrong type). Key name is free text.
3. User enters the key into the agent's secure credential store
   (secure entry card/link). The key must never appear in chat,
   files, logs or git.
4. Agent builds a thin helper that calls
   `https://restapi.amap.com/<path>?<params>` with the key injected
   as the `key` query parameter at call time by the credential
   system (surrogate placement), restricted to host
   `restapi.amap.com`.
5. Verify with a harmless POI keyword search, e.g.
   `/v3/place/text?keywords=<a known venue>&city=<city>&extensions=all`
   and confirm name, address, phone, hours and rating return.
6. Operations to support: poi_keyword, poi_nearby, poi_detail,
   geocode, reverse_geocode, route_driving, route_walking,
   route_transit, distance, weather. Keep coordinates internal;
   return name, address, phone, POI id and an Amap search link
   (`https://uri.amap.com/search?keyword=<simplified name>&city=<city>&callnative=1`).
7. Quota: check current official pricing. Historically personal
   verified developers got free monthly quota (search 5,000,
   LBS/routes 150,000, weather 5,000, QPS 3). No auto top-up.

## 2. Dianping browser login

1. Open dianping.com in the agent browser. Logged-out listings
   redirect to an SMS login page; that is expected.
2. Use SMS-code login with the user's mainland China mobile
   number. Ask the user for the code; enter it promptly.
3. Expect Meituan identity-verification questions after the first
   code (e.g. select a previously purchased item, select a related
   address). Relay the exact options to the user; never guess.
4. The first attempt may land on a blank callback page still
   logged out. Request a fresh SMS code, enter it, and wait
   longer on the callback page.
5. Verify: member centre loads, restaurant list/detail/search show
   ratings, review counts, per-person prices, hours and reviews.
   Pages may render blank for a few seconds; app banners overlay
   but content is not withheld once signed in.
6. No QR login on the mobile page. Booking, queueing and coupons
   require the user's explicit go-ahead.

## 3. Meituan browser login

1. www.meituan.com is a corporate homepage. Use the consumer
   surfaces (i.meituan.com / meishi.meituan.com / H5 waimai).
2. A Dianping session does not carry over; log in separately with
   SMS code to the mainland number.
3. Expect an "abnormal login" identity check, e.g. completing the
   verified real name (last character shown, fill the missing
   part). Ask the user; never guess.
4. Verify: account page, search, restaurant listings and
   group-buy deals with prices load. Set the city explicitly —
   the IP-based default city is usually wrong.
5. Food-delivery H5 redirects to an app-download page; delivery
   listings/prices and ordering stay app-only. Say so plainly.

## 4. Taobao browser login

1. Use the mobile site (main.m.taobao.com). Saved account/password
   login from the secure credential store, then expect SMS
   verification to the mainland number.
2. Ask the user for the code. If automated code entry fails, the
   user can re-enter it in the live browser.
3. Verify: account page, order history, and product search with
   prices load. Buying requires explicit go-ahead with total.

## 5. Ctrip Wendao API (hotels, flights, trains)

1. User logs in at ctrip.com/wendao/openclaw with a personal Ctrip
   account and applies for an API token (Beta, limited quota).
2. User enters the token into the secure credential store. The
   documented token placement is the JSON body; vaults that inject
   via header/query cannot place it there — send it as a bearer
   header anyway and note the API also answers without a token
   (rate-limit risk). Never put the token in chat or files.
3. Helper: POST https://wendao-skill-prod.ctrip.com/skill/query
   with JSON {"query": "<full natural-language question with
   city/date/people/budget>", "source": "<agent name>"}.
   Response is Markdown. Read-only: no booking, payment, orders.
4. Verify with a real query (e.g. tomorrow's trains between two
   cities) and confirm times/prices return. Treat results as
   `reported` until cross-checked for booking decisions.

## 6. 12306 trains (no login) and Fliggy FlyAI

12306: no account needed for queries. In the agent browser open
kyfw.12306.cn/otn/leftTicket/init for cookies, call the probe
/otn/leftTicket/queryZ to learn the current query endpoint name
(it changes; never hardcode), then query trains/remaining tickets
with date + station codes from the official station_name.js.
Filter same-city stations. The fare endpoint may return empty;
get fares from Ctrip Wendao. Buying always stays with the user's
own 12306 account. Respect IP rate limits.

Fliggy: official FlyAI CLI (@fly-ai/flyai-cli). Audit the package
before installing. Without a key it runs in trial mode with
masked prices. Key signup at flyai.open.fliggy.com (Taobao login).
Warning: FlyAI signing needs the raw key, so vault surrogate
injection fails with 401. Options: trial mode, or — only with the
user's explicit approval after explaining the risk — plaintext key
in ~/.flyai/config.json with chmod 600, revocable by deleting the
key in the console. Never ask for the key in chat; accept it via
secure entry or file upload, then delete the upload.

## 7. What stays unavailable

- 12306 ticket buying/refunds (identity verification is the
  user's), Alipay / WeChat Pay and mini-programmes, phone calls
  to venues, real-time queue/table availability.
- For those, prepare a copy-paste handoff prompt for a local AI
  or the user, and verify any claimed result with evidence
  (see SKILL.md).

## 8. After setup

- Record dated results in `references/platform-access-notes.md`:
  what was actually read, what blocked, what remains unverified.
  No personal data in that log.
- Sessions expire. Re-login needs a fresh SMS code from the user;
  that is normal, not a failure of the setup.

## Foreign users: no Chinese, no mainland number

The skill still helps, but setup tiers shrink. Be honest about
which tier is realistic before starting.

What still works with zero setup:
- The research method itself: source hierarchy, evidence
  grading, branch disambiguation, conflict handling, booking
  evidence rules, route recomputation. This alone prevents most
  bad answers.
- Amap place links for the user to open, Simplified Chinese
  addresses to show a driver or hotel, phone numbers to call.
- 12306 no-login train/remaining-ticket query (browser): no
  account needed. Buying still needs the user's own account or
  a third-party seller.
- Ctrip Wendao may answer without a token; treat as unstable,
  grade `reported`, never promise it.

What needs accounts the user may not have:
- Amap API key: registration and real-name verification are
  mainland-oriented (Alipay/ID). A foreign user without those
  usually cannot complete it. Fallback: browser maps and
  reported-grade evidence, or a colleague with a key.
- Ctrip Wendao token: needs a Ctrip account; signup and
  verification may require a mainland number. Harder than it
  looks; try the no-token query first, do not promise quota.
- Fliggy FlyAI key: needs a Taobao/Fliggy account to open the
  console. Foreign signup exists but verification, payment
  binding and console language make this the toughest tier.
  Trial mode masks prices. Skip unless the user already uses
  Taobao.
- Dianping/Meituan/Taobao browser logins: SMS to a mainland
  number plus identity checks. Without one, do not attempt;
  use search/official fallbacks at `reported` grade.

Recommended foreign-user path:
1. Method + fallbacks (no setup).
2. 12306 query for trains.
3. Ctrip Wendao no-token trial for hotels/flights, verified
   against the booking page the user can actually pay on
   (Trip.com, hotel site).
4. Only if the user already has Taobao/Alipay/mainland number:
   the full tiers above.

Language: answer in the user's language, keep place names and
addresses in Simplified Chinese for copy-paste, explain evidence
grades in plain words (checked / reported / not checked).
