# Reel 27 — „„Rachunek czekał 20 minut.”” — search one word → 3 guests, 3 waiters, same problem (planned Mon 21 Dec 2026, 10:00)

Status: delivered 2026-12-15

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

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a fresh throwaway SQLite database and dummy secrets; every non-local request blocked in the browser; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, Polish UI, rendered at exactly 3× (360×640 viewport, CDP screencast frames). Taps shown with a grey tap dot. Search and the star chips reload the page in the app; each reload is cut, so the result appears straight after the action.
* Seed: 30 fake ratings dated 8–12 Dec 2026 (Zosia, Kuba, Łucja, Michał), mostly 4–5★. The three „rachun” comments exactly as briefed: Kuba 2★ „Rachunek czekał 20 minut.” (12.12, 21:40, newest, Otwarte), Michał 2★ „Na rachunek trzeba było prosić trzy razy.” (12.12, 20:50, załatwione), Zosia 3★ „Długo czekaliśmy na rachunek, poza tym super.” (11.12, 21:15, załatwione). No other comment contains „rachun”.
* `a-search-rachunek.mp4` (4.5 s): „Oceny gości (Ostatnie 7 dni)”, tab „Wszystkie” on, empty search box, chips, „Pasujące: 30” and Kuba's 2★ card „Rachunek czekał 20 minut.” fully readable; 0.0–1.2 s still; 1.2 s tap on the box; 1.4–2.4 s „rachun” typed letter by letter; 2.6 s Enter (reload cut); 2.6–4.5 s „Pasujące: 3” with Kuba's and Michał's cards readable (Zosia's header at the bottom edge), „rachun” highlighted.
* `b-scroll-results.mp4` (3.0 s): starts on the results; 0.2–1.75 s eased scroll (~125 px) until all three cards (Kuba 2★ 12.12 21:40, Michał 2★ 12.12 20:50, Zosia 3★ 11.12 21:15) are fully on screen; hold to 3.0 s with Michał's and Zosia's cards fully visible (Kuba's above them, also fully visible).
* Limitations: the highlight covers only the typed letters („Rachun” in „Rachunek”). The search page also shows the 7-day header, CSV button and tabs above the box, as the app does. The three results fit on screen after a short scroll, so the scroll in b is small.
