# Reel 20 — „Nowa osoba: 9 ocen. Oceniasz już?” — per-person view for a new staff member (planned Wed 9 Dec 2026, 10:00)

Status: requested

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
