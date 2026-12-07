# Reel 24 — „Goście piszą imię Zosi. 5 razy.” — search a staff name in comments → praise for the team briefing (planned Wed 16 Dec 2026, 10:00)

Status: requested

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
