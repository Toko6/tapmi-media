# Reel 33 — „Kawa była letnia.” — always the morning (planned Thu 7 Jan 2027, 10:00)

Status: requested

Requested by Content Studio Mon 28 Dec 2026. Needed by: Tue 29 Dec (so it can be built and sent by Tue 5 Jan).

Hook idea: ONE sentence readable in frame 1 („Kawa była letnia, a czekałam 10 minut.”) → search „letni” → „Pasujące: 3” → three different staff, all between 8:00 and 9:00 on different weekdays: the coffee machine / morning set-up, not a person.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel27–reel32. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings, mostly 4–5★. Three complaints, each on a DIFFERENT weekday of the last 7 days, all with visible times between 8:00 and 9:00: Łucja 2★ „Kawa była letnia, a czekałam 10 minut.” (8:40 on the recording day itself or the most recent seeded day, must be the NEWEST rating in the list, Otwarte — seed nothing after it), Kuba 3★ „Croissant pyszny, kawa letnia.” (8:15, załatwione — „Sprawdzamy ekspres rano.”), Zosia 2★ „Letnie cappuccino, oddaliśmy.” (8:05, załatwione — „Nowa kawa gratis.”). No other comment contains „letni”. All other ratings between 11:00 and 22:00 on the earlier days (none between 8:00 and 9:00).

## Shots
* `a-search-letni.mp4` (~4.8 s): „Oceny gości”, tab „Wszystkie”, empty search box, Łucja's 2★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap the search box; 1.4–2.4 s type „letni”; 2.6 s Enter (cut the reload); 2.6–4.8 s hold on „Pasujące: 3”, word highlighted.
* `b-scroll-results.mp4` (~3 s): starts on the results; short eased scroll until all three cards with date and time are fully visible; hold at least 1.3 s.
