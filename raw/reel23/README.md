# Reel 23 — „1★ sprzed 5 minut. Co robisz?” — fresh low rating → note → Załatwione (planned Mon 14 Dec 2026, 10:00)

Status: requested

Hook idea (Reel #9/#18 pattern): the complaint text readable in frame 1, then ONE owner action, then a visible number result („0 czeka”). Motion from 0.3 s.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a tap indicator dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel8–reel20. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~25 ratings in the last 7 days, all handled („załatwione”) except ONE new 1★ dated a few minutes before recording, staff Michał, comment „Pizza przyszła zimna i twarda.” (open, not handled). The dashboard top should show the open-rating prompt (e.g. „1 ocena czeka na Twoją reakcję”, whatever the app shows).

## Shots
* `a-fresh-low.mp4` (~3 s): top of the dashboard with the open-rating prompt and the 1★ card (comment „Pizza przyszła zimna i twarda.”, time a few minutes ago) fully readable from 0.0 s; hold 0–1.2 s; 1.2 s tap the card / its action to start a reaction (whatever the app uses for notes + „Załatwione”); hold to 3.0 s on the opened state.
* `b-note-done.mp4` (~5 s): 0.3–2.3 s type the note „Nowa pizza, przeprosiny przy stoliku.” letter by letter; 2.6 s tap „Załatwione”; cut any reload; 3.0–5.0 s hold on the result: card marked załatwione with the note, counter/prompt showing nothing left (e.g. „Wszystko załatwione!”).
