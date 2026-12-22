# Reel 31 — „Sernik jak u mamy!” — you have a hit (planned Wed 30 Dec 2026, 10:00)

Status: delivered 2026-12-22

Needed by: Sat 26 Dec.

Hook idea: praise SENTENCE in frame 1 („Sernik jak u mamy!”) → search „sernik” → „Pasujące: 4”, all 5★/4★ → insight: this is the dish waiters should recommend. Tests praise of a dish (Reel #24 praised a person).

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel27/reel28. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings, mostly 4–5★. Łucja 5★ „Sernik jak u mamy!” (NEWEST rating), Zosia 5★ „Wrócimy na sernik.”, Kuba 5★ „Najlepszy sernik w mieście.”, Michał 4★ „Kawa ok, sernik genialny.” No other comment contains „sernik”. No open low ratings.

## Shots
* `a-search-sernik.mp4` (~4.8 s): „Oceny gości”, tab „Wszystkie”, empty search box, Łucja's 5★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap the search box; 1.4–2.5 s type „sernik”; 2.7 s Enter (cut the reload); 2.7–4.8 s hold on „Pasujące: 4”, word highlighted.
* `b-scroll-results.mp4` (~3 s): starts on the results; eased scroll until all four cards are visible; hold at least 1.3 s.

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a fresh throwaway SQLite database and dummy secrets (no Resend key, no push subscriptions, alerts and weekly digest off for the demo login); every non-local request blocked in the browser; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, Polish UI, rendered at exactly 3× (360×640 viewport, frame-by-frame screenshots of the real app). The tap on the search box is shown with a grey tap dot (1.2–1.53 s). Search reloads the page in the app; the reload is cut, so the results appear straight after Enter at the same scroll position.
* Seed: 30 fake ratings dated 15–21 Dec 2026, all 4–5★ (no low ratings at all, so no open alerts and no „Alerty” tab). Łucja 5★ „Sernik jak u mamy!” (21.12, 20:10, newest), Zosia 5★ „Wrócimy na sernik.” (20.12, 15:20), Kuba 5★ „Najlepszy sernik w mieście.” (18.12, 19:05), Michał 4★ „Kawa ok, sernik genialny.” (16.12, 13:40). No other comment contains „sernik”.
* `a-search-sernik.mp4` (4.8 s): „Oceny gości (Ostatnie 7 dni)”, tab „Wszystkie”, empty search box, „Pasujące: 30”, Łucja's 5★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap on the search box; „sernik” typed letter by letter 1.4–2.5 s (one letter every ~0.22 s); 2.7 s Enter (reload cut); 2.7–4.8 s hold on „Pasujące: 4” with Łucja, Zosia and the top of Kuba's card visible, „sernik” highlighted.
* `b-scroll-results.mp4` (3.0 s): starts on the results; 0.0–0.6 s still; 0.6–1.6 s eased scroll (125 px); 1.6–3.0 s hold with all four cards fully visible (5★ 5★ 5★ 4★), search box and „Pasujące: 4” still on screen.
* Limitations: in a only 2½ of the 4 results fit, so b scrolls to show all four.
