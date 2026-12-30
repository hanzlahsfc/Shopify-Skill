# Shopify Skill

Agent skill that guides a coding assistant to build a custom online store with a Dawn-style storefront, a Polaris-style admin, and a commerce backend.

![Storefront preview rendered from the bundled Dawn stylesheet](docs/storefront-preview.png)

![Admin preview rendered from the bundled Polaris stylesheet](docs/admin-preview.png)

The images above are local renders of `assets/dawn-base.css` and `assets/polaris-admin.css` with sample markup. They are not a deployed store.

## Features

- Skill playbook in `skills/shopify-store/SKILL.md` that routes to reference files for storefront, admin, backend, localization, and QA
- Dawn storefront rules: layout, product cards, product page, cart drawer, and standalone checkout
- Polaris admin rules: orders, products, media, inventory, customers, discounts, settings, and printable receipts
- Commerce backend contract: server-side pricing, per-variant stock, discount checks, cash on delivery, order email, and admin-only access
- Reusable assets: Dawn CSS, Polaris admin CSS, and an idempotent Supabase schema with row-level security
- Localization notes, including money formats and a Pakistan cash-on-delivery preset
- QA gate and a list of pitfalls recorded from earlier builds

## Tech stack

This repository is documentation, CSS, and SQL. The skill's default stack for a store built from it is:

- Next.js App Router with static export
- Vercel
- Supabase (Postgres, Auth, Storage, Realtime, Edge Functions)
- Resend for order email

The CSS and SQL assets are framework-agnostic.

## Setup

Install the skill into a coding agent. There is no app server to start in this repository.

### Devin

```bash
devin plugins install hanzlahsfc/Shopify-Skill
```

Or copy `skills/shopify-store` into `.devin/skills/` for one project, or `~/.config/devin/skills/` (`%APPDATA%\devin\skills\` on Windows) for all projects.

### Claude Code

```
/plugin marketplace add hanzlahsfc/Shopify-Skill
/plugin install shopify-skill@shopify-skill
```

Or copy `skills/shopify-store` into `~/.claude/skills/` or `.claude/skills/`.

### Other agents

Copy `skills/shopify-store/` into the agent's skills or instructions path and point it at `SKILL.md`.

## Use

```
/shopify-store sunglasses brand for Pakistan, COD, with admin backend
```

Or describe the store. Agents that support skill triggers can pick it up from that description.

## Environment variables

This repository does not read `.env` files. A store built from the skill should keep credentials in environment variables, using [`.env.example`](.env.example) as the placeholder list:

| Variable | Where it belongs |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Browser |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Browser |
| `NEXT_PUBLIC_SUPABASE_FUNCTION_URL` | Browser |
| `SUPABASE_SERVICE_ROLE_KEY` | Server only |
| `SUPABASE_DB_URL` | Server only |
| `RESEND_API_KEY` | Server only |
| `RESEND_FROM` | Server only |
| `VERCEL_DEPLOY_HOOK` | Server only |

Copy `.env.example` to `.env` in the store project and replace the placeholders. Do not commit `.env`.

## Tests

There is no automated test suite in this repository.

To check the schema asset, apply `skills/shopify-store/assets/schema.sql` twice against Postgres 16. The file expects Supabase objects for `auth`, `storage`, and the `supabase_realtime` publication. [CONTRIBUTING.md](CONTRIBUTING.md) describes a throwaway Postgres container for that check.

## Repository structure

```
.
├── .claude-plugin/           plugin and marketplace manifests
├── docs/                     README previews of the bundled stylesheets
├── skills/shopify-store/     the skill, references, CSS, and schema
├── .env.example
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
