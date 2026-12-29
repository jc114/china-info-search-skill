# China Info Search Skill

English | [繁體中文](README.zh-Hant.md) | [简体中文](README.zh-Hans.md)

A reusable skill that teaches an AI agent to research mainland China
places, restaurants, attractions, transport, opening hours, prices,
routes and local services from the sources locals actually use
(Amap, Dianping, Meituan, Taobao, official operator pages), with
explicit evidence grades and unverified-item handling.

## For AI agents

1. Read `SKILL.md` — the research method, source hierarchy,
   workflow, evidence grading and platform access matrix.
2. Read `SETUP.md` — prerequisites to explain to the user first
   (mainland mobile number for SMS codes, existing platform
   accounts, Alipay for Amap verification, a secure credential
   store, a persistent agent browser), then how to replicate the
   platform setup (Amap API connector, browser logins for
   Dianping / Meituan / Taobao) with the least human intervention.
3. Run `evals/cases.md` against your setup to verify behaviour.
4. Log dated access results in
   `references/platform-access-notes.md`.

## Rules that matter most

- Search in Simplified Chinese with city + district + branch.
- A blocked or login-walled source is "not checked", never
  "does not exist".
- Only `verified` facts may drive a booking, departure time or
  "best option" ranking.
- "Booked" requires confirmation evidence (SMS, order number,
  table time, payment record).
- Purchases and bookings need the user's explicit go-ahead with
  the total shown first.
- Never put API keys, passwords or personal data in this repo,
  in chat, or in files. Use a secure credential store.

## License

MIT. See `LICENSE`.

Translations: [繁體中文 SETUP](docs/zh-Hant/SETUP.md) · [繁體中文 SKILL](docs/zh-Hant/SKILL.md) · [简体中文 SETUP](docs/zh-Hans/SETUP.md) · [简体中文 SKILL](docs/zh-Hans/SKILL.md)
