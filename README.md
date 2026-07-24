# Stock Scan — PWA

Scan a barcode, see stock, price and shelf location — across every shop at once.
Android + iPhone. Zero cost, forever.

## Files

| File | What |
|---|---|
| `index.html` | The whole app. The barcode decoder is **inlined** — no CDN, works offline. |
| `sw.js` | Service worker — makes it work offline. |
| `shops.json` | **The shop list.** Edit this to add, rename or remove a shop. |
| `manifest.webmanifest` | Makes "Add to Home Screen" behave like a real app. |
| `icon-192.png` / `icon-512.png` | App icons. |
| `robots.txt` | Keeps the app out of search engines. |
| `stock-intendente.csv` | **You upload this daily.** Intendente stock. |
| `stock-odivelas.csv` | **You upload this daily.** Odivelas stock. |

## The shop list

`shops.json` controls everything:

```json
{
  "shops": [
    { "id": "intendente", "name": "Intendente", "file": "stock-intendente.csv" },
    { "id": "odivelas",   "name": "Odivelas",   "file": "stock-odivelas.csv" }
  ]
}
```

- `name` is what staff see on screen.
- `file` is the exact filename you upload for that shop.
- To add a third shop, add a third line and start uploading its file. Nothing else changes —
  every phone picks up the new shop by itself.
- `id` must stay the same once chosen; changing it makes phones treat it as a new shop.

## Put it online (free, one time, ~10 minutes)

The camera **requires HTTPS**. Opening the file from the phone's storage will not work.

1. github.com → **New repository** → name it `stockscan` → **Public** → Create.
2. **Add file → Upload files** → drag all the files in (the files, not the folder) → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. Wait ~1 minute. URL: `https://YOURNAME.github.io/stockscan/`

Free forever. No card, no store account, no review.

## Install on the phone

- **Android (Chrome):** open the link → menu ⋮ → *Add to Home screen*.
- **iPhone (must be Safari):** open the link → Share → *Add to Home Screen*.

Allow the camera when asked. The app then asks which shop the person is in — they must
pick one before they can start. That choice stays on the phone.

## Which shop am I in?

- **First time on a phone:** the app blocks until a shop is picked. Nobody starts scanning
  with the wrong shop by accident.
- **Every day after:** the shop name sits in the top-right corner the whole time. Tapping it
  changes shop in one step.
- **First open of a new day:** a small bar asks *Still working at Odivelas? — Yes / Change shop*.
  It does not block anything; scanning works while it sits there. Answer it once and it goes
  away for the rest of the day.

Getting this wrong is not dangerous — every shop's stock is shown on every scan either way.
The setting only decides which shop appears first and carries the amber bar.

## The morning job

For each shop:

1. Export the stock from that shop's POS.
2. Rename the file to exactly the name in `shops.json` — `stock-intendente.csv` or
   `stock-odivelas.csv`. The POS filename changes every day; the app looks for a fixed name.
3. GitHub repo → **Add file → Upload files** → drop both files in → *Commit changes*.
   Confirm when it asks about replacing.

About a minute later every phone shows `Updated 23 Jul 09:14 · 5,689 items` and works
offline for the rest of the day. Nobody imports anything. A new colleague only needs the link.

Each shop's file is checked separately, so uploading only one shop's export updates only
that shop — the other keeps its previous data until you replace it.

## Use

1. **Scan** tab → *Open camera* → hold the label inside the amber frame.
   Beep + vibrate = read.
2. The card shows the price at the top, then **one block per shop**: in stock, total bought,
   and the shelf plate. Your own shop comes first with an amber bar. A shop that doesn't
   carry the part says *not listed*.
3. **Search** tab → type a code or part of the description when a label is torn.
   Results show stock in every shop, e.g. `ODI 4 · INT 0`.

## When each phone refreshes

- when the app is opened
- when it comes back from the background
- when it reconnects to the internet
- **Data → Check for update now**

Files are fingerprinted, so an unchanged file is never downloaded twice.

## Fields shown

| Card cell | POS column |
|---|---|
| In stock | first number of `Quantidade Em Stock` |
| Total bought | second number of `Quantidade Em Stock` |
| Price | `Preço` |
| With fitting | `DIRECT CUSTOMER MONTAGEM PRICE` |
| Zone / Box / UP / OD | parsed out of `Prateleira / Caixa` |
| All shops | every shop's stock added together |

If one shop prices a part differently, that shop's own price is shown on its block.

## Expected CSV

Semicolon-separated, exactly as the POS exports it:

```
"ID";"Código De Barras";"Descrição";"Preço";"DIRECT CUSTOMER MONTAGEM PRICE";"Quantidade Em Stock";"Total Price";"Prateleira / Caixa";
```

Column names are matched by name, not position — reordering columns is safe.
UTF-8 and ANSI/Windows-1252 exports are both handled.

## Barcode formats read

CODE 128 (your labels), CODE 39, CODE 93, EAN-13, EAN-8, UPC-A, UPC-E, ITF, Codabar, QR.

On Android Chrome the phone's own native decoder is used (very fast). On iPhone the
inlined ZXing decoder runs instead (~0.5–1.5 s per read).

## Updating the app later

Re-upload the changed file to GitHub and bump the `CACHE` version string in `sw.js`.
Phones pick up the new version on next open. Stored catalogues are not affected.
