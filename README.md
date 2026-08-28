# Make It Lovely Hair & Beauty — Southall

Website for Make It Lovely Hair & Beauty, 492 Lady Margaret Road, Southall UB1 2NP.
Asian bridal hair and makeup, ladies-only salon. Owner: Lovely Vaid.

Single self-contained `index.html` — no build step, no dependencies.
Fonts load from Google Fonts; everything else is inline.

## Deploy

Vercel auto-detects this as a static site. No framework, no build command,
no output directory. Push to `main` and it redeploys.

## Before this goes live — must be confirmed with the client

| Item | Where | Status |
|---|---|---|
| All prices (£350 / £1,200 / £65 / £120 trial) | `#prices` section + services list | **Placeholder — market-derived, not confirmed** |
| £5m public & product liability insurance | Trust strip + "Why brides choose us" | **Unconfirmed claim — remove if untrue** |
| 4–5am early starts, no surcharge | Trust strip, FAQ, process | **Unconfirmed claim — remove if untrue** |
| Opening hours | `#find` + JSON-LD | Google, Fresha and Treatwell disagree — Tuesday especially |
| Address | `#find` + JSON-LD | Google/Companies House say 492; Yell says 488b |
| Deposit terms (30%, balance 4 weeks before) | `#prices` note | **Placeholder** |
| Travel policy (10 miles free, then mileage + ULEZ) | `#prices` note, FAQ | **Placeholder** |
| Gallery images | `#brides` — 8 tiles | Ornament placeholders, need real photos |

## Verified content — do not change without checking

- Reviews are real and verbatim: Manjot Kaur (Google), Pallavi K. (Yell), Janki Jaichand (Google)
- Company: MAKEITLOVELY HAIR & BEAUTY LTD, no. 12254625, incorporated 10 Oct 2019
- Instagram: @makeitlovelyhairandbeauty · Facebook: /lovelyvaid1224
- Phone: 020 8575 0550 (Yell) · 07469 899887 (mobile, WhatsApp)
- Service durations come from the Treatwell listing

## Notes

- JSON-LD uses `["BeautySalon","HairSalon"]` — she is genuinely both, and they are
  sibling types so neither can nest inside the other.
- No `Review` or `AggregateRating` schema. Marking up your own testimonials is
  self-serving review markup and risks a manual action. Reviews stay plain HTML.
- Add `"url"` and absolute `"image"` values to the JSON-LD once the domain is live.
- Replacing gallery placeholders: swap each `<div class="gt">…</div>` inner SVG for
  `<img src="..." alt="...">`. The tile already handles aspect ratio and cropping.
