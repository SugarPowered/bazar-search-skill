# 🔎 bazar-search

Searches Slovak second-hand marketplaces and returns **one merged, deduplicated table** of listings.

🛒 **Bazoš.sk** · 🏷️ **Bazar.sk** · 👕 **Vinted.sk**

## ✨ What it does

- 🧠 Parses your request: item, max price, location, must-haves
- 🌐 Searches all three sites in Claude's built-in browser
- 🧹 Filters out accessories, "kúpim" ads, parts and duplicates
- ⚠️ Flags suspicious listings (too cheap, prepayment only, no location)
- 📊 Returns a table sorted by price, plus short tips
- ⏰ Optional: daily watch that reports only new listings

## 🚀 Usage

Just ask in plain language:

```
/bazar-search iPad Air M3 with Apple Pencil Pro under 500 € near Žilina
```

```
find me a mountain bike up to 300 €, all of Slovakia
```

```
keep an eye on it and let me know when something new shows up
```

## ⚙️ Defaults

| Setting | Default |
|---|---|
| 📍 Location | Žilina (PSČ 01001), 50 km radius |
| 🏪 Sites | All three. Vinted is skipped for cars, furniture and large electronics |
| 🗣️ Language | Replies in Slovak |
| 📄 Results | Top ~15, offers a Sheet when there are more |

## 📋 Output

| Cena | Názov | Lokalita | Pridané | Stránka | Odkaz |
|---|---|---|---|---|---|
| 90 € | Apple Pencil Pro | Nitra | 30.11. | Bazoš | link |

Followed by 1–3 tips: best value pick, typical price range, red flags.

## 🧩 Requirements

- 🖥️ **Claude desktop app open.** Searches run in the built-in browser (Claude in Chrome is the fallback).
- 🚫 Plain fetching doesn't work: Bazoš blocks bots in robots.txt, Vinted blocks automated requests, and Bazar.sk couldn't be fetched either.

## 🔒 Safety

Read-only. The skill never logs in, messages sellers, or clicks buy / reserve.

## 💡 Tip

For passive alerts without Claude, use the sites' own features: Bazoš has **"Nové inzeráty e-mailom"** and Bazar.sk has **"Vyhľadávací agent"**.