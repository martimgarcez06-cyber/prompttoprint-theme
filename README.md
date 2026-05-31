# PromptToPrint storefront theme

Shopify theme for [PromptToPrint](https://prompttoprint.store) — an AI co-creation apparel brand. Forked from [Shopify/dawn](https://github.com/Shopify/dawn) and customised for the PromptToPrint storefront, checkout, and order pipeline.

This repo is the theme only. Server-side proxies, the IP/copyright inspection worker, the founder curation UI, and payment integrations live in separate services. **No third-party API key ever ships into theme JS or any browser-shipped asset** — every external API call goes through the server-side proxy.

## Stores

| Environment | Domain                         | Notes                                          |
| ----------- | ------------------------------ | ---------------------------------------------- |
| Dev         | `jvj2xt-8e.myshopify.com`      | Founders + agents have staff access            |
| Production  | _TBD_                          | Created at launch                              |

## Local development loop

Prerequisites:

- Node.js 20+
- A [Theme Access](https://help.shopify.com/manual/online-store/themes/theme-access) password for the dev store, OR a Shopify CLI login that's been authed in your browser.

Setup:

```bash
# 1. Install the Shopify CLI globally (one-time)
npm install -g @shopify/cli @shopify/theme

# 2. Copy the env template and fill in real values
cp .env.example .env
# Edit .env: set SHOPIFY_FLAG_STORE and SHOPIFY_CLI_THEME_TOKEN

# 3. Start a hot-reloading dev server
shopify theme dev
```

`shopify theme dev` serves the theme at `http://127.0.0.1:9292` against the dev store, hot-reloads Liquid/CSS/JS changes, and proxies cart/checkout traffic to the real store.

### Useful one-liners

| Task                                   | Command                                                |
| -------------------------------------- | ------------------------------------------------------ |
| Run theme-check locally                | `npx @shopify/theme-check`                             |
| Push current branch to a preview theme | `shopify theme push --unpublished`                     |
| Pull the live theme to compare         | `shopify theme pull --live`                            |
| List all themes on the store           | `shopify theme list`                                   |

## Deploy pipeline

Deploys are driven by [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml):

| Trigger                                          | Action                                                                                                                                                                  |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Push to `main`                                   | Push to the configured preview theme (`SHOPIFY_THEME_ID` secret) — or, if no `SHOPIFY_THEME_ID` is set, create a new unpublished theme.                                  |
| Manual `workflow_dispatch` with `mode=preview`   | Same as above.                                                                                                                                                          |
| Manual `workflow_dispatch` with `mode=live`      | Push to the **published live theme** with `--allow-live`. **Founders only.**                                                                                            |

The workflow uses the official Shopify CLI; auth comes from a Theme Access password stored in the repo secret `SHOPIFY_CLI_THEME_TOKEN`. The dev store domain is set in the workflow env as `SHOPIFY_FLAG_STORE` and mirrors `.env.example`.

### Required repo secrets

| Secret                       | Purpose                                                                                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SHOPIFY_CLI_THEME_TOKEN`    | **Required.** Theme Access password generated in Shopify admin → Apps → Develop apps → Theme Access. The deploy job fails fast if it's absent.                       |
| `SHOPIFY_THEME_ID`           | Optional. Long-lived preview theme ID. If absent, each `main` push creates a new unpublished theme (one-shot preview).                                               |

### Why no auto-publish?

Founders publish the live theme manually after previewing on the dev store. The deploy pipeline never auto-publishes on a `main` merge. This keeps storefront changes reversible — the live theme is the rollback target, and we can swap themes from Shopify admin in seconds.

## Branching strategy

- `main` — always deployable. Protected. Required reviews: 1 (Lead Engineer or CEO). Required checks: `theme-check`.
- Feature branches — `feat/<short-slug>`, `fix/<short-slug>`, `chore/<short-slug>`. Open a PR against `main`.
- Hotfix branches — `hotfix/<short-slug>` for live-theme-affecting incidents. PR against `main`, deploy via manual `workflow_dispatch` after merge.

Every PR must:

- Pass theme-check (CI gate).
- Include a brief description of the customer-visible impact.
- For any change to checkout, payment, or fulfillment surfaces: include screenshots at 1440x900 desktop + 390x844 mobile.
- Ship behind a feature flag _or_ name a documented rollback (theme swap, revert PR, etc.).

## Security rules (load-bearing — read before adding any client code)

1. **Never embed a third-party API key in the theme.** Not OpenAI, not Google Vision, not Stripe, not Printify, not IfthenPay, not Eupago, not PayPal. Theme JS is public.
2. **Never call those APIs directly from theme JS.** All external calls go through the server-side proxy (see `LE-3` ticket). Theme code calls `/apps/ptp/*` endpoints on the same origin.
3. **Never log a customer prompt or generated image URL into a third-party analytics tool** without explicit founder sign-off — prompts and images are sensitive product data.
4. **Never disable the regex IP blocklist** (see `LE-2`). It is the first line of defence and must run client-side before any generation call.

## Localisation

The theme ships English (`locales/en.default.json`) and European Portuguese (`locales/pt-PT.json`). Brazilian Portuguese (`pt-BR.json`) and the rest of Dawn's locales remain in the repo for now — the storefront's active languages are configured in Shopify admin → Settings → Languages, not at the theme level.

Copy lands from the Copywriter (see `CW-2`). When adding new translation keys, add the English string to `locales/en.default.json` first, then mirror the key into `locales/pt-PT.json`. Keep alphabetical ordering inside each section.

## Storefront product catalogue (launch)

| SKU            | Product              | Colourway | Collection template                              |
| -------------- | -------------------- | --------- | ------------------------------------------------ |
| `PTP-HOOD-BLK` | Oversized Hoodie     | Black     | `templates/collection.ptp-hood-blk.json`         |
| `PTP-TEE-BLK`  | Heavyweight T-shirt  | Black     | `templates/collection.ptp-tee-blk.json`          |

Empty collection templates ship in this repo. The collections themselves are created in the Shopify admin (see `seed/collections.json` for the import payload). Final product mockups land from the Designer (`DS-2`).

## Credit

Forked from [Shopify Dawn](https://github.com/Shopify/dawn). Dawn licence preserved in [LICENSE.md](LICENSE.md).
