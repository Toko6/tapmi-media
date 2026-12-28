# Reel 34 — „Mała porcja jak na tę cenę.” — always the same dish (planned Mon 11 Jan 2027, 10:00)

Status: requested

Requested by Content Studio Mon 28 Dec 2026. Needed by: Fri 1 Jan.

Hook idea: ONE sentence readable in frame 1 („Burger mały jak na tę cenę.”) → search „porcj”/„mał” → three or four complaints, different staff, all about the burger: check the recipe weight / plate, not the waiter.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel27–reel32. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings, mostly 4–5★, last 7 days. Four complaints about portion size, different staff and days: Kuba 3★ „Burger mały jak na tę cenę.” (NEWEST rating in the list, Otwarte), Zosia 3★ „Smaczne, ale mała porcja burgera.” (załatwione), Michał 2★ „Za mała porcja, burger zniknął w trzy gryzy.” (załatwione), Łucja 3★ „Frytki ok, burger malutki.” (załatwione). Each of the four comments contains „mał” (mały / mała / malutki); no other comment contains „mał”. If the app's search can't match „mał” in „malutki”, change that comment to „Frytki ok, burger mały.” and note it.

## Shots
* `a-search-mal.mp4` (~4.8 s): „Oceny gości”, tab „Wszystkie”, empty search box, Kuba's 3★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap the search box; 1.4–2.0 s type „mał”; 2.4 s Enter (cut the reload); 2.4–4.8 s hold on „Pasujące: 4”, word highlighted.
* `b-scroll-results.mp4` (~3.5 s): starts on the results; short eased scroll until all four cards are visible (or the last three if four don't fit — say which in Delivered); hold at least 1.3 s.
