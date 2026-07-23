# Stock Scan — PWA

Barcode → stock, price, shelf location. Android + iPhone. Zero cost, forever.

## Files

| File | What |
|---|---|
| `index.html` | The whole app. ZXing scanner is **inlined** — no CDN, no internet needed after first load. |
| `sw.js` | Service worker — makes it work fully offline. |
| `manifest.webmanifest` | Makes "Add to Home Screen" behave like a real app. |
| `icon-192.png` / `icon-512.png` | App icons. |

## Put it online (free, one time, ~10 minutes)

The camera **requires HTTPS**. Opening the file from the phone's storage will not work.

1. github.com → **New repository** → name it `stockscan` → **Public** → Create.
2. **Add file → Upload files** → drag all 5 files in (not the folder — the files) → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. Wait ~1 minute. URL: `https://YOURNAME.github.io/stockscan/`

Free forever. No card, no store account, no review.

## Install on the phone

- **Android (Chrome):** open the link → menu ⋮ → *Add to Home screen*.
- **iPhone (must be Safari):** open the link → Share → *Add to Home Screen*.

Allow the camera when asked.

## Use

1. **Data** tab → *Choose CSV file* → pick the POS export.
   Import runs once. Data lives inside the phone. Repeat whenever stock changes.
2. **Scan** tab → *Open camera* → hold the label inside the amber frame.
   Beep + vibrate = read. Card shows in stock, total bought, price, and the shelf plate.
3. **Search** tab → type a code or part of the description when a label is torn or unreadable.

## Fields shown

| Card cell | POS column |
|---|---|
| In stock | first number of `Quantidade Em Stock` |
| Total bought | second number of `Quantidade Em Stock` |
| Price | `Preço` |
| With fitting | `DIRECT CUSTOMER MONTAGEM PRICE` |
| Zone / Box / UP / OD | parsed out of `Prateleira / Caixa` |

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

Re-upload the changed file to GitHub and bump the `CACHE` version string in `sw.js`. Phones pick up the new version on next open. The imported catalogue is
not affected.
