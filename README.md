# Stock Bubbles
Mobile-first progressive web app for visualizing stock performance. No dependencies or build required. Demo data is fictional, not current quotes.

## Run
Open index.html or serve the directory with `python -m http.server 8000`. For mobile installation, deploy over HTTPS (GitHub Pages or Cloudflare Pages). On iOS, use Safari > Share > Add to Home Screen. On Android, use Chrome's install/add to home screen menu when available.

## Data
Import a JSON array of up to 100 objects, e.g. `[{"ticker":"ABC","name":"Example","sector":"Technology","day":2.5,"week":4,"month":-1,"cap":3.2,"volume":1.5}]`. Returns are percentages, cap in USD billions, volume in millions of shares. The example is fictional. Dense maps may omit some bubbles on smaller screens; use filters/search to isolate stocks.

## Next steps
Add a licensed market-data provider via a server-side proxy (never expose private API keys in browser JS), quote timestamps, market-cap filters, watchlists, and native packaging if required. This is an independent project, not affiliated with Bubblemaps or Crypto Bubbles.
