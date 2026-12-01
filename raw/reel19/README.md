# Reel 19 — „Sobota: 3 niskie oceny w godzinę” — clearing the „Wymaga reakcji” list (planned Mon 7 Dec 2026, 10:00)

Status: delivered 2026-12-01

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

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a throwaway SQLite database and dummy secrets; all non-local requests blocked; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, rendered at exactly 3× (360×640 viewport, CDP screencast frames). Taps shown with a grey tap dot.
* Seed: 93 fake ratings dated 24–30 Nov 2026 (Zosia, Kuba, Łucja, Michał); all low ratings „załatwione” except the three below, all from Saturday 28 Nov.
* `a-three-open.mp4` (3.0 s): top of Panel — „Alerty 3” badge, „Dzień dobry 👋”, „3 oceny czekają na Twoją reakcję. Zobacz →”; 0.3 s tap „Zobacz →” → smooth scroll; 0.8–3.0 s hold on „Wymaga reakcji 3” with all three cards (the app lists newest first): Zosia 2★ 28.11.2026, 20:24 „Za głośna muzyka, nie dało się rozmawiać.”, Michał 1★ 20:03 „Frytki zimne.”, Kuba 2★ 19:42 „Czekaliśmy 40 minut na danie.”
* `b-resolve.mp4` (5.0 s): continues from a; 0.3 s tap „Załatwione” on Zosia (card slides out, counters → 2, the app's undo bar „Załatwione · Cofnij” appears at the bottom and stays to the end); 1.8 s Michał (→ 1); 3.3 s Kuba; ~3.6 s empty state „Wszystko załatwione! Każda niska ocena ma już reakcję. Dobra robota.” with the animated check; the „Alerty” badge disappears from the jump bar; hold to 5.0 s. No page reloads (the app resolves in place).
* Note: when the list empties the page content below moves up, so the jump bar highlight switches to „Statystyki” at the end.
