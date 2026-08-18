# TMCP homepage concept — what's real, what's placeholder

## Real, pulled from their own site
Address, phone, email, gift card link (Square), booking/menu/tours/careers/contact URLs,
tour times (Sat & Sun 10am, 24h notice), the free self-guided Coffee Trail with QR videos,
seasonal harvest experiences, the microlot programme (currently only on their Linktree),
and all photography (their Wix CDN, hotlinked for the mockup only).

## Placeholder — needs owner input before this goes anywhere near live

| Element | What's needed |
|---|---|
| Hero video loop | `assets/hero-loop.mp4` — 8–12 sec, muted, ~1080x1440 portrait. Falls back to the poster image if absent, which is what you're seeing now. |
| Welcome video | 60–90 sec, grower to camera, with sound. Currently links out to Instagram. |
| Testimonial slots | Three, deliberately empty. One shoot morning fills all of them. |
| Instagram grid | Static tiles now; wire to a live feed (Behold, EmbedSocial, Elfsight) so it self-updates. |
| "Adopt a coffee tree" | **Invented for this pitch.** Needs owner sign-off — pricing, tree count, fulfilment. |
| The Mountain Weekender | **Invented lead magnet.** Needs writing (~12 pages) plus the free-latte offer approved. |
| Forms | Front-end only. Needs a real endpoint + CRM (Mailchimp, Klaviyo, ActiveCampaign). |
| Booking module | Validates, then hands off to their existing bookings page. Real availability needs their booking provider's API or embed. |
| Harvest ticker | Currently static text. Should be an editable field the café updates each season. |
| Photography | Hotlinked at low resolution. Replace with masters before launch — Wix may block hotlinking, and the hero deserves a proper 2400px image. |

## Licensing flag
Instagram's in-app music library is licensed for Instagram only. Any video reused on the
website needs original audio, separately licensed music, or ambient farm sound.

## Accessibility floor already in place
Keyboard focus rings, `prefers-reduced-motion` respected, semantic headings, alt text on
every image, ARIA labels on icon-only links, 44px+ tap targets on the mobile bar.
