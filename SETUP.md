# Setup guide for AI agents

Goal: replicate the platform access this skill assumes, asking the
human only for what only they can do: SMS codes, identity questions,
and entering secrets into a secure credential store. Never ask for
passwords or API keys in chat. Never store secrets in files or git.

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

## 5. What stays unavailable

- 12306 ticket buying/refunds (identity verification is the
  user's), Alipay / WeChat Pay and mini-programmes, phone calls
  to venues, real-time queue/table availability.
- For those, prepare a copy-paste handoff prompt for a local AI
  or the user, and verify any claimed result with evidence
  (see SKILL.md).

## 6. After setup

- Record dated results in `references/platform-access-notes.md`:
  what was actually read, what blocked, what remains unverified.
  No personal data in that log.
- Sessions expire. Re-login needs a fresh SMS code from the user;
  that is normal, not a failure of the setup.
