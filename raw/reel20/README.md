# Reel 20 — „Nowa osoba: 9 ocen. Oceniasz już?” — per-person view for a new staff member (planned Wed 9 Dec 2026, 10:00)

Status: delivered 2026-12-01

Hook idea: a number on screen in second 1 plus the fairness rule (TapMi compares a person only from 15 ratings). Motion from 0.3 s.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a tap indicator dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel8–reel18. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: add a 5th fake staff member „Ola” (new, started this week) with 9 ratings in the last 7 days (mostly 4–5★, one 2★ „Długo czekaliśmy na kartę.”); the other four keep 20+ ratings each.

## Shots
* `a-team-ola.mp4` (~3 s): „Oceny obsługi” team table already in view with Ola's row visible and her count shown as „9/15” (or what the app shows below 15); 0.3 s slow scroll so Ola's row sits in the middle; hold to 3.0 s.
* `b-tap-ola.mp4` (~4 s): 0.3 s tap „Ola” → dashboard filtered („Tylko: Ola”); cut the reload; hold 1 s on the Statystyki card showing „Za mało ocen do porównania” (or what the app shows); ~2.0 s tap „Oceny” in the jump bar → Ola's ratings list with comments; hold to 4.0 s with the 2★ comment readable.

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a throwaway SQLite database and dummy secrets; all non-local requests blocked; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, rendered at exactly 3× (360×640 viewport, CDP screencast frames). Taps shown with a grey tap dot; the page reload after the „Ola” tap is cut.
* Seed: 99 fake ratings dated 24 Nov – 1 Dec 2026; Zosia 24, Kuba 22, Łucja 21, Michał 23; new person „Ola” with 9 ratings (30 Nov – 1 Dec, average 4,3, one 2★ „Długo czekaliśmy na kartę.”).
* `a-team-ola.mp4` (3.0 s): „Oceny obsługi” table in view, Ola's row at the bottom showing „9” ratings, „4,3*” and „9/15” in the „vs zespół” column; 0.3–1.6 s slow eased scroll until Ola's row sits mid-screen; hold to 3.0 s.
* `b-tap-ola.mp4` (4.5 s): 0.3 s tap „Ola” (reload cut at 0.56 s) → filtered dashboard; 0.8–1.3 s short scroll to „Tylko: Ola — pokaż wszystkich”; 1.3–2.3 s hold on the Statystyki card: „Średnia ocena 4,3 — Za mało ocen do porównania — Ostatnie 7 dni”, „2 Przejścia do opinii”, „9 Oceny”; 2.3 s tap „Oceny” in the jump bar → smooth scroll; ~3.2–4.5 s hold on Ola's list: 5★ 30.11.2026 20:15 „Ola świetnie doradziła wino.” and 2★ 30.11.2026 19:31 „Długo czekaliśmy na kartę.” (załatwione — „Napój gratis, gość zadowolony.”). Made 4.5 s instead of ~4 s so the 2★ comment is readable for over a second.
* Limitations: on the filtered dashboard, „Za mało ocen do porównania” on the Statystyki card means there are no ratings in the previous 7 days to compare with, not the 15-rating fairness rule; the 15-rating rule shows in the team table as „9/15” (shot a). The team table is wider than a phone screen, so its last column („Trend”) is cut at the right edge — that is how the app shows it.
