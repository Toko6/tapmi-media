# Reel 32 — „Nikt do nas nie podszedł.” — always the same hour (planned Mon 4 Jan 2027, 10:00)

Status: delivered 2026-12-22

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

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a fresh throwaway SQLite database and dummy secrets (no Resend key, no push subscriptions, alerts and weekly digest off for the demo login); every non-local request blocked in the browser; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, Polish UI, rendered at exactly 3× (360×640 viewport, frame-by-frame screenshots of the real app). The tap on the search box is shown with a grey tap dot (1.2–1.53 s). Search reloads the page in the app; the reload is cut, so the results appear straight after Enter at the same scroll position.
* Seed: 29 fake ratings dated 15–19 Dec 2026, 26 of them 4–5★; nothing after Sat 19 Dec 19:50 and no other rating on that Saturday between 18:00 and 20:00. Michał 2★ „Nikt do nas nie podszedł przez kwadrans.” (19.12, 19:50, newest, Otwarte), Łucja 2★ „Kelner podszedł dopiero po 20 minutach.” (19.12, 19:25, załatwione — „Przeprosiliśmy przy stoliku.”), Zosia 3★ „Miło, ale długo nikt nie podszedł.” (19.12, 19:10, załatwione — „Rozmowa z gośćmi, deser gratis.”). No other comment contains „podszed”.
* `a-search-podszed.mp4` (4.8 s): „Oceny gości (Ostatnie 7 dni)”, tab „Wszystkie”, empty search box, „Pasujące: 29”, Michał's 2★ card fully readable at the top (Łucja's card right below, since it's the next newest); 0.0–1.2 s still; 1.2 s tap on the search box; „podszed” typed letter by letter 1.4–2.6 s (one letter every 0.2 s); 2.8 s Enter (reload cut); 2.8–4.8 s hold on „Pasujące: 3” with Michał's and Łucja's cards readable, „podszed” highlighted.
* `b-scroll-results.mp4` (3.0 s): starts on the results; 0.0–0.6 s still; 0.6–1.6 s eased scroll (149 px); 1.6–3.0 s hold with all three cards fully visible, each with „19.12.2026” and its time (19:50, 19:25, 19:10), search box and „Pasujące: 3” still on screen.
* Limitations: the cards show the date and time but not the weekday — „sobota” has to come from the caption/overlay. In a only 2 of the 3 results fit, so b scrolls to show the third. The highlight covers only the typed letters („podszed” in „podszedł”).
