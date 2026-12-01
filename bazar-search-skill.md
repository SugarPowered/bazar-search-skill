---
name: "bazar-search"
description: "Search Slovak second-hand marketplaces (Bazoš.sk, Bazar.sk, Vinted.sk) for an item and return one merged, deduplicated table of listings. Use when the user wants to find something used/second-hand or asks to check bazoš, bazar or vinted."
---

# Bazar search (Bazoš.sk + Bazar.sk + Vinted.sk)

Goal: one search request → one clean table of relevant listings from all three sites. Talk to the user in Slovak.

## 1. Parse the request
Extract (ask only if the item itself is unclear; otherwise use defaults):
- **query** – item keywords. Also prepare 1–2 synonyms / Slovak+Czech variants (e.g. "bicykel" / "bicyklel horský" / "kolo").
- **price_max** (and optional price_min) in EUR.
- **location** – default Žilina, PSČ 01001, radius 50 km. "Celé Slovensko" = no location filter.
- **must-haves / exclusions** – size, brand, condition, "nie na diely", etc.
- **sites** – default all three. Vinted only makes sense for clothing, shoes, kids' stuff, books, small items; skip it for cars, furniture, big electronics unless asked.

## 2. Build search URLs
**Bazoš.sk** (works with plain URL params):
`https://www.bazos.sk/search.php?hledat=<query>&rubriky=www&hlokalita=<PSČ>&humkreis=<km>&cenaod=<min>&cenado=<max>&order=&kitx=ano`
- `rubriky=www` = all categories; a specific one is e.g. `mobil`, `pc`, `auto`, `deti`, `sport`, `nabytok`, `elektro`, `obleceni`.
- Leave `hlokalita`/`humkreis` empty for the whole of Slovakia.
- Results are paginated by 20 (`&crz=20`, `&crz=40`, …). Read at most 3 pages.
- Fast path (verified): with a bazos.sk tab open, run several queries at once via javascript_tool — `fetch('/search.php?...')` + DOMParser; each listing is `.inzeraty` with `h2 a` (title/URL), `.inzeratycena`, `.inzeratylok`, `.popis`, `.velikost10` (date).
- Bazoš full-text search is loose (e.g. "m3" matches BMW parts); run 2–4 query variants and filter hard.

**Vinted.sk**:
`https://www.vinted.sk/catalog?search_text=<query>&price_to=<max>&price_from=<min>&order=newest_first`
- Vinted has no location filter that matters (shipping). Note shipping cost in the result if visible.
- Always set a sensible `price_from` (e.g. ~50 % of expected price), otherwise accessories flood the results.
- `get_page_text` hides titles; use `find` with the item name (e.g. "Pencil Pro,") — the image alt text holds title, condition, price and price incl. buyer fee, and the sibling link holds `/items/<id>-...`.
- Don't call Vinted's internal `/api/v2/...` from the page (blocked by the permission classifier). Many listings are from Poland/Czechia (non-Slovak titles) → shipped only.

**Bazar.sk**:
- Search URL (verified): `https://www.bazar.sk/vyhladavanie/?p[keyword]=<query+with+plus>&p[location]=<PSČ or empty>`
- A cookie dialog appears on first load; choose "Pokračovať s nevyhnutnými cookies" (top-right of the dialog).
- "Žiadne výsledky" is followed by unrelated "najnovšie inzeráty" — ignore everything after it.

## 3. Fetch results
Order of tools:
1. **Built-in browser** (`mcp__remote-devices__Claude_Browser__*`; load them all in one ToolSearch call). Open each search URL in its own tab with `preview_start`, then read listings with `get_page_text` (prefer it over screenshots). This is the only reliable way for Vinted, which blocks plain fetches.
2. If the built-in browser is unavailable, use Claude in Chrome.
3. WebFetch only as a last resort for Bazoš/Bazar (cloud fetches to these sites are often blocked).

Never log in, message sellers, or click "buy" / "reserve". Read-only.

For each listing capture: site, title, price (EUR; "dohodou"/"zadarmo" as text), location, date posted (if shown), short note on condition, URL.

## 4. Filter and merge
- Drop listings over price_max, clearly irrelevant hits (accessories when searching the main item, "kúpim" ads, "na diely" unless wanted), and anything violating must-haves.
- Deduplicate: same seller posting the same item on multiple sites, or the same item re-posted (same title + price + location) → keep one, list both URLs.
- Flag suspicious listings (price far below market, no photos/location, "len cez kuriéra, platba vopred" style text) with ⚠️.

## 5. Output
Reply in Slovak, no preamble:
1. One line: what was searched (query, price, location, sites) and how many relevant listings were found.
2. Markdown table sorted by price ascending: | Cena | Názov | Lokalita | Pridané | Stránka | Odkaz |
   Keep it to the top ~15; mention how many more exist.
3. 1–3 bullet "tipy": best value pick, typical price range observed, anything suspicious.
4. If a site couldn't be searched (blocked, no browser), say which in one sentence.

If there are more than ~15 results or the user wants to keep the list, offer to put it into a Sheet.

## 6. Optional: recurring watch
If the user wants to be notified about new listings ("stráž mi to", "daj vedieť keď sa objaví"):
- Create a scheduled task (create_trigger, `requires_local_device: true` because it uses the built-in browser) running daily at a non-round time in Europe/Bratislava, e.g. `CRON_TZ=Europe/Bratislava 47 18 * * *`.
- The task prompt must be standalone: include the full query, price, location, sites, must-haves, and the instruction to use this skill and report only listings newer than the previous run (compare by URL against the last run's list, kept in a memory or artifact the task reads/writes; if none, report everything from the last 24 h by posted date).
- Tell the user in one sentence which approval setting the task got.