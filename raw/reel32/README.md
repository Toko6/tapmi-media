# Reel 32 — „Nikt do nas nie podszedł.” — always the same hour (planned Mon 4 Jan 2027, 10:00)

Status: requested

Needed by: Fri 1 Jan.

Hook idea: ONE sentence readable in frame 1 („Nikt do nas nie podszedł przez kwadrans.”) → search „podszed” → „Pasujące: 3” → three waiters, all Saturday 19:00–20:00: one more person on that hour, not a talk with one waiter.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel27/reel28. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings, mostly 4–5★. All three complaints on the most recent Saturday, visible times between 19:00 and 20:00: Michał 2★ „Nikt do nas nie podszedł przez kwadrans.” (19:50, must be the NEWEST rating in the list, Otwarte — so seed nothing after it), Łucja 2★ „Kelner podszedł dopiero po 20 minutach.” (19:25, załatwione), Zosia 3★ „Miło, ale długo nikt nie podszedł.” (19:10, załatwione). No other comment contains „podszed”.

## Shots
* `a-search-podszed.mp4` (~4.8 s): „Oceny gości”, tab „Wszystkie”, empty search box, Michał's 2★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap the search box; 1.4–2.6 s type „podszed”; 2.8 s Enter (cut the reload); 2.8–4.8 s hold on „Pasujące: 3”, word highlighted.
* `b-scroll-results.mp4` (~3 s): starts on the results; short eased scroll until all three cards with date and time are fully visible; hold at least 1.3 s.
