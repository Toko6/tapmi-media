# Reel 27 — „„Rachunek czekał 20 minut.”” — search one word → 3 guests, 3 waiters, same problem (planned Mon 21 Dec 2026, 10:00)

Status: requested

Hook idea (Reel #20/#23 pattern): ONE complaint sentence readable in frame 1, then ONE owner action (search), then a number result („Pasujące: 3”) + insight: 3 different waiters → it's the payment process, not one person.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel8–reel24. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings in the last 7 days (Zosia, Kuba, Łucja, Michał). Exactly three comments contain „rachun”: Kuba 2★ „Rachunek czekał 20 minut.” (Sat ~21:40, the NEWEST rating, still open / not handled), Zosia 3★ „Długo czekaliśmy na rachunek, poza tym super.” (Fri ~21:15, handled), Michał 2★ „Na rachunek trzeba było prosić trzy razy.” (Sat ~20:50, handled). No other comment contains „rachun”.

## Shots
* `a-search-rachunek.mp4` (~4.5 s): „Oceny gości”, tab „Wszystkie”, scrolled so the search field and the newest card are on screen; 0.0–1.2 s hold with Kuba's 2★ card „Rachunek czekał 20 minut.” fully readable (no movement); 1.2 s tap the search field; 1.4–2.4 s type „rachun” letter by letter; 2.6 s press Enter; 2.8–4.5 s hold on the results: „Pasujące: 3” and the first cards with the word highlighted.
* `b-scroll-results.mp4` (~3 s): continues from the results; 0.0–1.8 s slow scroll so all three cards (Kuba, Zosia, Michał — names, stars, times readable) pass on screen; 1.8–3.0 s hold with Zosia's and Michał's cards fully visible.
