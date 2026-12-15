# Reel 28 — „Muzyka za głośna.” — 3★ also matters: tap 3★ → the same complaint 3× (planned Wed 23 Dec 2026, 10:00)

Status: delivered 2026-12-15

Hook idea: ONE 3★ comment readable in frame 1 („Jedzenie super, ale muzyka za głośna.”), then ONE owner action (tap the 3★ chip, then search „muzy”), number result („Pasujące: 3”) + insight: 3★ isn't „ok” — it's a fixable complaint.

## Specs (all clips)
* MP4 (H.264), 30 fps, vertical 1080×1920, no audio
* No browser chrome, address bar, tabs, cursor or notifications (a grey tap dot is fine)
* Polish UI; owner dashboard in dark mode (light only if a dark-mode bug makes a needed element unreadable — say so in Delivered)
* Demo data only (fake venue "Bistro Pod Lipą", fake staff Zosia, Kuba, Łucja, Michał, fake comments). No real venue, guest or staff data; send no real email or push.
* Render at 3× pixel density (360×640 viewport) like reel8–reel24. Deliver to this folder and change the status line to `Status: delivered <date>` with a short "Delivered" section (timings + any app limitations).
* If a part does not exist as described, record what the app shows and note it in Delivered. Do not fake UI. Never use raw/reel2/a-tap.mp4.
* Seed ratings dated within the last 7 days of the recording day.
* Seed: ~30 ratings in the last 7 days, mostly 4–5★. Four 3★ ratings, all with comments: Łucja 3★ „Jedzenie super, ale muzyka za głośna.” (NEWEST rating), Zosia 3★ „Muzyka tak głośna, że krzyczeliśmy.”, Michał 3★ „Fajnie, tylko ta muzyka…”, Kuba 3★ „Porcje mogłyby być większe.” No 1★/2★ ratings open. No other comment contains „muzy”.

## Shots
* `a-three-star.mp4` (~4.5 s): „Oceny gości”, tab „Wszystkie”, chips visible; 0.0–1.2 s hold with Łucja's 3★ card „Jedzenie super, ale muzyka za głośna.” fully readable at the top of the list (no movement); 1.3 s tap the „3★” chip; 1.6–4.5 s hold on the filtered list: „Pasujące: 4” and as many of the four 3★ cards as fit.
* `b-search-muzy.mp4` (~4 s): continues with the 3★ chip still on; 0.3 s tap the search field; 0.5–1.5 s type „muzy” letter by letter; 1.7 s press Enter; 2.0–4.0 s hold on „Pasujące: 3” with the three music comments readable and the word highlighted.

## Delivered

* App run locally from nfc-reviews (master 50a1523) with a fresh throwaway SQLite database and dummy secrets; every non-local request blocked in the browser; no email or push sent. 1080×1920, H.264, 30 fps, no audio, faststart, no browser chrome or cursor, dark mode, Polish UI, rendered at exactly 3× (360×640 viewport, CDP screencast frames). Taps shown with a grey tap dot. Search and the star chips reload the page in the app; each reload is cut, so the result appears straight after the action.
* Seed: 30 fake ratings dated 8–14 Dec 2026, 26 of them 4–5★, no 1★/2★. Four 3★ with comments: Łucja „Jedzenie super, ale muzyka za głośna.” (14.12, 20:15, newest, Otwarte), Zosia „Muzyka tak głośna, że krzyczeliśmy.” (13.12, 19:45), Michał „Fajnie, tylko ta muzyka…” (12.12, 20:30), Kuba „Porcje mogłyby być większe.” (11.12, 20:10); the last three are załatwione. No other comment contains „muzy” (Michał's handling note „Ściszyliśmy muzykę.” does, but notes are not searched or highlighted).
* `a-three-star.mp4` (4.5 s): „Oceny gości”, tab „Wszystkie”, chips visible, „Pasujące: 30”, Łucja's 3★ card at the top of the list fully readable; 0.0–1.3 s still; 1.3 s tap on the „3★” chip; ~1.45 s (reload cut) the chip is on (amber), „wyczyść filtry” appears, „Pasujące: 4”; hold to 4.5 s with Łucja's and Zosia's cards fully readable and Michał's card header at the bottom edge (2½ of 4 cards fit).
* `b-search-muzy.mp4` (4.0 s): 3★ chip still on; 0.3 s tap on the search box; 0.5–1.5 s „muzy” typed letter by letter; 1.7 s Enter (reload cut); 1.7–2.25 s „Pasujące: 3” with Łucja and Zosia readable; 2.25–2.9 s short eased scroll (~95 px) so Michał's card is fully in view; 2.9–4.0 s hold with all three music comments readable, „muzy” highlighted in each, „Pasujące: 3” and the chips still on screen.
* Limitations: with the heading, tabs, search and chips on screen only 2½ cards fit at 360×640, so in a the fourth 3★ card (Kuba) is not visible, and b needs a small scroll to show the third result. The highlight covers only the typed letters („muzy” in „muzyka”).
