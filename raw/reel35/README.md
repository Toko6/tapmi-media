# Reel 35 — „Nie było nic wegańskiego.” — guests tell you what's missing (planned Wed 13 Jan 2027, 10:00)

Status: delivered 2026-12-29

Requested by Content Studio Mon 28 Dec 2026. Needed by: Fri 1 Jan.

Hook idea: ONE sentence readable in frame 1 („Super miejsce, szkoda że nic wegańskiego.”) → search „wega” → „Pasujące: 4” → mostly 4★/5★ guests asking for the same thing: a menu gap, not a service problem.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel27–reel32. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings, mostly 4–5★, last 7 days. Four comments mentioning vegan options: Michał 4★ „Super miejsce, szkoda że nic wegańskiego.” (NEWEST rating in the list), Zosia 5★ „Pyszne! Przydałaby się opcja wegańska.” , Kuba 4★ „Dla mojej dziewczyny nie było nic wegańskiego.”, Łucja 3★ „Brak dań wegańskich, reszta ok.” (załatwione — „Przekazane kuchni.”). No other comment contains „wega”.

## Shots
* `a-search-wega.mp4` (~4.8 s): „Oceny gości”, tab „Wszystkie”, empty search box, Michał's 4★ card fully readable at the top; 0.0–1.2 s still; 1.2 s tap the search box; 1.4–2.2 s type „wega”; 2.4 s Enter (cut the reload); 2.4–4.8 s hold on „Pasujące: 4”, word highlighted.
* `b-scroll-results.mp4` (~3.5 s): starts on the results; short eased scroll until all four cards are visible (or the last three if four don't fit — say which in Delivered); hold at least 1.3 s.

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a fresh throwaway SQLite database and dummy secrets (no Resend key, no push subscriptions, alerts and weekly digest off for the demo login); every non-local request blocked in the browser; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, Polish UI, rendered at exactly 3× (360×640 viewport, frame-by-frame screenshots of the real app). The tap on the search box is a grey tap dot (1.2–1.53 s). Search reloads the page in the app; the reload is cut, so the results appear straight after Enter at the same scroll position.
* Seed: 30 fake ratings dated 23–28 Dec 2026, 26 of them 4–5★; filler between 11:20 and 21:15, nothing after Mon 28.12 21:40. Łucja 3★ „Brak dań wegańskich, reszta ok.” (23.12, 18:30, załatwione — „Przekazane kuchni.”), Kuba 4★ „Dla mojej dziewczyny nie było nic wegańskiego.” (25.12, 14:20), Zosia 5★ „Pyszne! Przydałaby się opcja wegańska.” (27.12, 13:10), Michał 4★ „Super miejsce, szkoda że nic wegańskiego.” (28.12, 21:40, newest). No other comment contains „wega”.
* `a-search-wega.mp4` (4.8 s): „Oceny gości (Ostatnie 7 dni)”, tab „Wszystkie”, empty search box, „Pasujące: 30”, Michał's 4★ card fully readable at the top (comment wraps to two lines); 0.0–1.2 s still; 1.2 s tap; „wega” typed letter by letter 1.4–2.2 s (one letter every ~0.27 s); 2.4 s Enter (reload cut); 2.4–4.8 s hold on „Pasujące: 4” with Michał's and Zosia's cards readable (Kuba's partly), „wega” highlighted.
* `b-scroll-results.mp4` (3.5 s): starts on the results; 0.0–0.6 s still; 0.6–1.6 s eased scroll (194 px); 1.6–3.5 s hold with all four cards fully visible (Michał, Zosia, Kuba, Łucja) and „Pasujące: 4” still on screen.
* Limitations: 4★/5★ ratings carry no status, so only Łucja's 3★ shows „załatwione”. With no open alert in this seed, the app hides the „Alerty” tab, so the top bar shows only „Statystyki / Obsługa / Oceny” (unlike reel33/34). The highlight covers only the typed letters („wega” in „wegańskiego”).
