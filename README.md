# Heritage Walk Bangladesh

A planner for 64 heritage sites across Bangladesh's 8 divisions — with a map, search, division filters and a tool to plan your own walking route. A single file (`index.html`), runs directly from main/root on GitHub Pages.

Live demo: https://nafiz-xd.github.io/heritage-walk-bd/

## What's in it

- **64 sites, 8 divisions** — Dhaka, Chattogram, Khulna, Rajshahi, Barishal, Sylhet, Rangpur, Mymensingh; 7–12 in each division (Rajshahi most, with 12 — including 4 in Pabna). The 3 UNESCO World Heritage sites (Somapura Mahavihara, Sixty Dome Mosque, Sundarbans) are marked with badges.
- **Photos** — one Wikimedia Commons photo per site (63 of 64; Handial Jagannath Temple has no free photo yet), each credited with author + licence on the card.
- **Map (Leaflet + OpenStreetMap)** — markers from each site's real coordinates. Chosen sites show as numbered pins.
- **Places near me** — uses the browser's geolocation API to sort sites by distance. If permission is off, it shows a polite message like Bus Finder (asks you to open it in Safari/Chrome if you opened it inside Facebook).
- **Walking route** — pick 2 or more sites and it draws an animated route on the map; the order is arranged by nearest neighbour to keep backtracking low. Shows total distance (haversine) and estimated walking time. The list is kept in localStorage.
- **Search & filter** — search by name (Bangla/English) or district, division chips.
- **EN/BN toggle** — Bangla default, English available.
- **Dark mode** — a separate palette, defaults to your system preference.

## Honesty notes (limits of the data)

- **Entry fees:** fees for 26 sites could not be verified — those show **"verify locally"** and no number was made up. The 4 Rajshahi fees (Somapura ৳100, Mahasthangarh ৳50, Puthia ৳20, Bagha free) come from a travel guide — the cards say "verify before going".
- **Opening hours** were not collected — no times were made up anywhere.
- **Approximate locations:** sources disagree on the coordinates of Bhimruli Floating Market and Begum Rokeya Memorial Centre — the cards say "location approximate".
- Descriptions are newly written; photos are Wikimedia Commons images under free licences, credited on every card.

## Design

- Palette: terracotta brick `#9A3412` + ochre `#B45309`, warm paper background `#FFFBEB` (from the terracotta family in UI UX Pro Max colors.csv; teal `#0F766E` and violet `#7C3AED` were not used).
- Fonts: Baloo Da 2 everywhere (Hind Siliguri removed — its ১ renders too faint at small sizes).
- Token-based CSS, RAM card grid, `clamp()` fluid type, only transform/opacity animation, no `transition: all`.

## Running it

Open `index.html` in a browser (the map tiles and fonts need the internet). GitHub Pages: just serve it from the root of the main branch.

## Sources

Data: 64 sites, researched 2026-11-29 — verified from Wikipedia, UNESCO World Heritage Centre, Bangladesh Tourism Board, Banglapedia and travel guides.
