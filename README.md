# ConfigDev

**Live site: [https://configdev.com](https://configdev.com)**

A collection of free, client-side infrastructure utilities for DevOps engineers, cloud architects, SREs, and backend developers. Every tool runs entirely inside the browser — no uploads, no server round-trips, no data egress.

---

## Tools

### Security & DevSecOps

| Tool | URL | Description |
|---|---|---|
| PII Masker & Log Scrubber | `/pii-masker-log-scrubber` | Redact emails, IPs, JWTs, API keys, and secrets from raw log dumps using local regex execution |

### Infrastructure & Config

| Tool | URL | Description |
|---|---|---|
| Crontab to Systemd Converter | `/cron-to-systemd-converter` | Translate legacy crontab expressions into production-ready systemd `.service` and `.timer` unit files |
| Env to JSON Converter | `/env-to-json` | Parse standard `.env` key-value assignment files into clean, formatted JSON objects |
| JSON to Env Converter | `/json-to-env` | Flatten nested JSON objects into standard `.env` key-value lines with configurable delimiter formatting |

### Networking & Data

| Tool | URL | Description |
|---|---|---|
| CIDR Subnet Calculator | `/cidr-subnet-calculator` | Compute subnet boundaries, usable host ranges, broadcast addresses, and network masks for any IPv4 block |
| CSV to JSON Schema Builder | `/csv-to-json-schema` | Inspect CSV column structures and auto-generate a valid JSON Schema Draft-07 specification file |

---

## Architecture

All tools follow the same pattern: a static Astro page wraps a React component mounted with `client:load`. The Astro layer handles all static output — layout, SEO metadata, JSON-LD structured data, educational content, and FAQ sections. The React component handles all interactive state — inputs, transformations, copy/download actions.

No tool makes any outbound network request after page load. Transformations use only browser-native APIs: `btoa`, `atob`, `TextEncoder`, `URL`, `FileReader`, `Blob`. You can verify this by opening DevTools Network tab while using any tool.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | Astro v7, static output mode |
| Interactive components | React 19 with `client:load` hydration |
| Styling | Tailwind CSS v4 |
| Deployment | Cloudflare Pages |
| Sitemap | `@astrojs/sitemap` with per-page priority config |
| Type checking | TypeScript via `@astrojs/check` |

---

## Navigation Categories

The site organises tools into three categories used consistently across the navbar dropdown, homepage filter tabs, and homepage section headings:

| Category | Tools |
|---|---|
| Infrastructure & Config | Crontab to Systemd, Env to JSON, JSON to Env |
| Security & DevSecOps | PII Masker & Log Scrubber |
| Networking & Data | CIDR Subnet Calculator, CSV to JSON Schema Builder |

These category labels are defined in two places:

- `src/components/shared/Navbar.astro` — `toolCategories` array drives the desktop dropdown and mobile menu
- `src/pages/index.astro` — filter tab labels and section `<h2>` headings

---

## Project Structure

```
src/
├── components/
│   ├── shared/
│   │   ├── Navbar.astro          # Site-wide nav, tools grouped by category
│   │   ├── Footer.astro
│   │   └── RelatedTools.astro    # Cross-linking widget on every tool page
│   └── tools/
│       ├── CIDRCalculator.tsx
│       ├── CronToSystemd.tsx
│       ├── CsvToSchema.tsx
│       ├── EnvToJson.tsx
│       ├── JsonToEnv.tsx
│       └── PiiScrubber.tsx
├── layouts/
│   └── Layout.astro              # HTML shell, canonical URL, meta tags, GA/Yandex
├── pages/
│   ├── index.astro               # Homepage: category grid, search/filter tabs
│   ├── cidr-subnet-calculator.astro
│   ├── pii-masker-log-scrubber.astro
│   ├── cron-to-systemd-converter.astro
│   ├── csv-to-json-schema.astro
│   ├── env-to-json.astro
│   ├── json-to-env.astro
│   ├── about-us.astro
│   ├── contact.astro
│   ├── privacy.astro
│   ├── terms.astro
│   ├── 404.astro
│   └── 500.astro
└── styles/
    └── global.css
public/
├── robots.txt
├── llms.txt
├── _redirects
├── favicon.svg
└── icon.png
astro.config.mjs
```

---

## Development

**Prerequisites:** Node.js >= 20.0.0

```bash
# Install dependencies
npm install

# Start local dev server (http://localhost:4321)
npm run dev

# Type-check all Astro and TSX files
npm run lint

# Production build (outputs to dist/)
npm run build

# Preview production build locally
npm run preview
```

---

## Environment Variables

Copy `.env.example` to `.env`. Both variables are optional — the site builds and runs fully without them.

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `PUBLIC_GA_ID` | Google Analytics 4 measurement ID (e.g. `G-XXXXXXXXXX`) |
| `PUBLIC_YANDEX_VERIFICATION` | Yandex Webmaster verification token |

---

## Deployment

The project deploys to Cloudflare Pages.

- Build command: `npm run build`
- Output directory: `dist/`
- Node version: 22

Manual deploy via Wrangler:

```bash
npm run deploy
```

---

## CI Pipeline

GitHub Actions runs on every push to `main` and every pull request targeting `main`.

Two jobs run sequentially:

1. **Lint** — runs `npm run lint` (`astro check`) to catch type errors and Astro diagnostics
2. **Build** — runs `npm run build` after lint passes; uploads `dist/` as an artifact (7-day retention)

Both jobs use Node 22 and `npm ci` for reproducible installs. In-progress runs for the same branch are cancelled when new commits arrive.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).
