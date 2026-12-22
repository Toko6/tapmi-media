# Reel 30 — „Przy oknie strasznie zimno.” — same table, 3 guests (planned Mon 28 Dec 2026, 10:00)

Status: delivered 2026-12-22

Needed by: Sat 26 Dec (Daily Growth Check builds it by then so the 24 h window fits).

Hook idea: ONE sentence readable in frame 1 („Pyszne, ale przy oknie strasznie zimno.”) → search „okn” → „Pasujące: 3” → three different waiters, same spot in the room: fix the window seat, not the team.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel27/reel28. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings, mostly 4–5★. Kuba 3★ „Pyszne, ale przy oknie strasznie zimno.” (NEWEST rating, Otwarte), Zosia 3★ „Stolik przy oknie, siedzieliśmy w kurtkach.” (załatwione), Michał 2★ „Wieje od okna, szybko wyszliśmy.” (załatwione — „Zmiana stolika.”). No other comment contains „okn”.

## Shots
* `a-search-okno.mp4` (~4.5 s): „Oceny gości”, tab „Wszystkie”, empty search box, Kuba's 3★ card fully readable at the top of the list; 0.0–1.2 s still; 1.2 s tap the search box; 1.4–2.2 s type „okn” letter by letter; 2.4 s Enter (cut the reload); 2.4–4.5 s hold on „Pasujące: 3”, word highlighted.
* `b-scroll-results.mp4` (~3 s): starts on the results; short eased scroll until all three cards are fully visible; hold at least 1.3 s.

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a fresh throwaway SQLite database and dummy secrets (no Resend key, no push subscriptions, alerts and weekly digest off for the demo login); every non-local request blocked in the browser; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, Polish UI, rendered at exactly 3× (360×640 viewport, frame-by-frame screenshots of the real app). The tap on the search box is shown with a grey tap dot (1.2–1.53 s). Search reloads the page in the app; the reload is cut, so the results appear straight after Enter at the same scroll position.
* Seed: 29 fake ratings dated 15–21 Dec 2026, 26 of them 4–5★ (fillers with neutral comments or none). Kuba 3★ „Pyszne, ale przy oknie strasznie zimno.” (21.12, 20:40, newest, Otwarte), Zosia 3★ „Stolik przy oknie, siedzieliśmy w kurtkach.” (19.12, 19:30, załatwione — „Przeprosiliśmy, herbata gratis.”), Michał 2★ „Wieje od okna, szybko wyszliśmy.” (17.12, 18:15, załatwione — „Zmiana stolika.”). No other comment contains „okn”.
* `a-search-okno.mp4` (4.5 s): „Oceny gości (Ostatnie 7 dni)”, tab „Wszystkie”, empty search box, „Pasujące: 29”, Kuba's 3★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap on the search box (amber focus ring); „o” 1.4 s, „k” 1.8 s, „n” 2.2 s; 2.4 s Enter (reload cut); 2.4–4.5 s hold on „Pasujące: 3” with Kuba's and Zosia's cards readable and „okn” highlighted.
* `b-scroll-results.mp4` (3.0 s): starts on the results; 0.0–0.6 s still; 0.6–1.6 s eased scroll (150 px); 1.6–3.0 s hold with all three cards fully visible (Kuba, Zosia, Michał, „okn” highlighted in each, handling notes visible), search box and „Pasujące: 3” still on screen.
* Limitations: only 2 of the 3 results fit under the heading, search and chips at 360×640, so a shows two and b scrolls to show all three. The highlight covers only the typed letters („okn” in „oknie”/„okna”). The faint sticky tab bar („Alerty 1 · Statystyki · Obsługa · Oceny”) stays at the top, as in the app.
