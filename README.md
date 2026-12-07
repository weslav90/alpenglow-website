# Alpenglow Crafting Company

The website for **Alpenglow Crafting Company** — custom embroidery, built with
[Astro](https://astro.build) and deployed on
[Cloudflare Workers](https://developers.cloudflare.com/workers/static-assets/).

## 🚀 Project Structure

- `src/pages/` — site routes: `index.astro` (home), `shop.astro` (ready-made products),
  `about.astro` (our story), `contact.astro` (custom order form), `cart.astro` (shopping cart),
  `cart/success.astro` (post-checkout confirmation), `privacy.astro` (privacy page, linked from
  the footer; update it when the site adds a form field, script, or outside service).
- `src/pages/api/create-checkout-session.ts` — server endpoint that creates a Stripe Checkout
  Session from the cart's contents. Runs on-demand on the Cloudflare Worker (`prerender = false`),
  not at build time.
- `src/components/` — shared Astro components (header, footer, stitch divider, etc.).
- `src/lib/cart.ts` — client-side cart (localStorage-backed), shared by the Shop page, header
  badge, and cart page.
- `src/data/products.ts` — ready-made products shown on the Shop page, each linked to a
  Stripe Price ID.
- `public/` — static assets (images, fonts, favicon).

The contact/custom-order form submits via [Web3Forms](https://web3forms.com).

### Marketing email consent

Every form that collects an email (the Custom Order form, each custom-product quote form, and
the cart) shows an optional "send me occasional emails" checkbox, unchecked by default
(`src/components/MarketingOptIn.astro`; wording in `MARKETING_OPT_IN_LABEL` in `src/consts.ts`).
It never blocks an order. The answer is recorded as:

- `marketing_opt_in: Yes` or `No` in each Web3Forms order email.
- `marketing_opt_in: yes` or `no` metadata on the Stripe Checkout Session and on its payment.

Only customers marked yes should receive marketing emails. Orders placed before this checkbox
existed have no answer recorded and count as no.

## 🛒 Shopping cart & checkout

Customers add one or more ready-made products to a cart (stored in the browser's localStorage)
and check out once, through a single Stripe Checkout Session covering every item — rather than
being sent to a separate Stripe payment page per product.

This requires a Stripe secret key at runtime:

- Local development: copy `.dev.vars.example` to `.dev.vars` and fill in a test-mode secret key.
- Production: `npx wrangler secret put STRIPE_SECRET_KEY`.

### Local pickup & sales tax

Listed prices and online checkout are for local pickup in Colorado Springs, CO; Checkout never
collects a shipping address. Shipping is available only by custom quote (Custom Order form or
email), invoiced by hand. The notice appears in the header bar, footer, Shop, Cart (with a
required "I'll pick up this order" checkbox, also enforced by the checkout endpoint), Custom
Order page, the Stripe Checkout page (above the Pay button), and the order confirmation page.
Its wording lives in `src/consts.ts`.

Because every online sale is picked up in Colorado Springs, every line item gets the same manual
Stripe Tax Rates: State of Colorado 2.90%, El Paso County 1.23%, PPRTA 1.00% (all filed on the
Colorado DOR return) and City of Colorado Springs 3.07% (filed with the city) — 8.20% combined.
Their IDs are the comma-separated `STRIPE_TAX_RATE_IDS` variable in `wrangler.json`; locally,
set test-mode IDs in `.dev.vars`. Checkout refuses to start if this variable is missing. If a
rate changes, create a new Tax Rate in Stripe (rates can't be edited once used), swap its ID in
`wrangler.json`, archive the old one, and update `SALES_TAX_DISPLAY` in `src/consts.ts`.

Each buy-it-now entry in `src/data/products.ts` needs a real Stripe Price ID (`priceId`, from
the Stripe Dashboard's Product catalog) — the checkout endpoint rejects any price ID it doesn't
recognize from that file.

Adding the checkout endpoint made this the site's first on-demand (server-rendered) route. The
installed version of `@astrojs/cloudflare` (12.6.12) reacts to that by auto-enabling Astro's
session feature, which auto-provisions an unused Cloudflare KV namespace named `SESSION` on
deploy. The site itself doesn't use Astro sessions or that KV namespace for anything. A later
adapter version adds a `session: false` option to opt out of this; upgrading `@astrojs/cloudflare`
is a separate, breaking change from this feature and was left out of scope here.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                           | Action                                           |
| :-------------------------------- | :----------------------------------------------- |
| `npm install`                     | Installs dependencies                            |
| `npm run dev`                     | Starts local dev server at `localhost:4321`      |
| `npm run build`                   | Build your production site to `./dist/`          |
| `npm run preview`                 | Preview your build locally, before deploying     |
| `npm run astro ...`               | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help`         | Get help using the Astro CLI                     |
| `npm run build && npm run deploy` | Deploy your production site to Cloudflare        |
| `npm wrangler tail`               | View real-time logs for all Workers              |

## 👀 Want to learn more?

Check out [Astro's documentation](https://docs.astro.build) or the
[Cloudflare Workers docs](https://developers.cloudflare.com/workers/) for the deployment platform.

## Credit

This site started from the [Astro + Cloudflare blog starter template](https://github.com/cloudflare/templates/tree/main/astro-blog-starter-template),
which itself is based on the lovely [Bear Blog](https://github.com/HermanMartinus/bearblog/).
