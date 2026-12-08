# Reel 24 — „Goście piszą imię Zosi. 5 razy.” — search a staff name in comments → praise for the team briefing (planned Wed 16 Dec 2026, 10:00)

Status: delivered 2026-12-08

Hook idea: a number + a name on screen in frame 1, ONE owner action (search), number result („Pasujące: 5”), insight („pochwała na odprawie z imienia”). Motion from 0.3 s.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a tap indicator dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel8–reel20. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~40 ratings in the last 7 days; FIVE of them mention „Zosia” in the comment text (all 4–5★, e.g. „Zosia była super, polecała świetne wino!”, „Dzięki Zosi czuliśmy się jak w domu.”, „Pani Zosia — szybka i uśmiechnięta.”, „Zosia pamiętała o alergii dziecka.”, „Obsługa Zosi na 5!”), staff on those ratings = Zosia. Keep Zosia with 20+ ratings so the team table compares her (not „x/15”).

## Shots
* `a-search-zosia.mp4` (~4 s): „Oceny gości” with the empty search box („Szukaj w komentarzach…”) in view; 0.3 s tap the box; 0.5–1.5 s type „zosi” letter by letter; 1.7 s Enter; cut any reload; 2.2–4.0 s hold on „Pasujące: 5” with the first 2–3 results readable and „Zosi” highlighted.
* `b-scroll-praise.mp4` (~3 s): from the results, 0.3–1.8 s slow scroll through all 5 results; hold to 3.0 s.
* `c-team-zosia.mp4` (~3 s): „Oceny obsługi” team table with Zosia's row (ratings, Średnia, „vs zespół” value) in the middle; hold 3.0 s (no taps).

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a throwaway SQLite database and dummy secrets; all non-local requests blocked; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, rendered at exactly 3× (360×640 viewport, CDP screencast frames). Taps shown with a grey tap dot.
* Seed: 45 fake ratings dated 2–7 Dec 2026, all 17:00–22:00; Zosia 21 (avg 4,6), Kuba 8, Łucja 8, Michał 8. The five Zosia comments from the brief are on Zosia's ratings (4–5★); no other comment contains „zosi”.
* `a-search-zosia.mp4` (4.0 s): „Oceny gości (Ostatnie 7 dni)” with the empty box „Szukaj w komentarzach, np. cze…”; 0.3 s tap; 0.5–1.5 s „zosi” typed; 1.7 s Enter, reload cut; 1.7–4.0 s „Pasujące: 5” with „Zosia była super, polecała świetne wino!” and „Dzięki Zosi czuliśmy się jak w domu.” readable (third card partly visible), „Zosi” highlighted in each.
* `b-scroll-praise.mp4` (3.0 s): starts on the results; 0.3–1.8 s eased scroll down to the last card, all 5 results (Zosia 7.12, 6.12, 5.12, 4.12, 2.12) on screen at the end; hold to 3.0 s.
* `c-team-zosia.mp4` (3.0 s, no taps): „Oceny obsługi” comparison bars (Zosia +0,2, others 8/15) and the team table; Zosia's row mid-screen: 21 ratings, Średnia 4,6, „vs zespół (te same godziny)” +0,2 (green), 14% niskich.
* Limitations: the search highlights only the matched letters („Zosi” inside „Zosia”, „Zosi”). With ~40 ratings the other three people show 8/15 in the „vs zespół” column instead of a value, because the app needs 15 ratings per person. Zosia's row is the first row of the table, below the chart and header, at mid-screen. The table is wider than the phone, so the „Trend” column is cut at the right edge, as the app shows it.
