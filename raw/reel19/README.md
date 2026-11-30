# Reel 19 — „Sobota: 3 niskie oceny w godzinę” — clearing the „Wymaga reakcji” list (planned Mon 7 Dec 2026, 10:00)

Status: requested

Hook idea (Reel #9 pattern, which holds best): a concrete bad moment on screen in second 1 — three low ratings waiting — then the owner clears them one by one. Motion from 0.3 s.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a tap indicator dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel8–reel18. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: 3 open (not yet handled) low ratings from one evening, ~20 min apart, different staff: 2★ Kuba „Czekaliśmy 40 minut na danie.”, 1★ Michał „Frytki zimne.”, 2★ Zosia „Za głośna muzyka, nie dało się rozmawiać.” All other low ratings already „Załatwione”.

## Shots
* `a-three-open.mp4` (~3 s): top of the dashboard (Panel) with the line „3 oceny czekają na Twoją reakcję” (or whatever the app shows for 3) and the „Alerty 3” badge visible; 0.3 s tap „Zobacz →”; 0.6–3.0 s hold on „Wymaga reakcji” with all three cards readable (stars, staff name, time, comment).
* `b-resolve.mp4` (~5 s): continue from a; 0.3 s tap „Załatwione” on the first card; ~1.8 s tap „Załatwione” on the next one; ~3.3 s on the last one; hold to 5.0 s on the empty state / counter at 0 (show whatever the app shows when nothing is left). Cut page reloads.
