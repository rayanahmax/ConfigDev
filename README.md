# ConfigDev

**Live site: [https://configdev.com](https://configdev.com)**

Modern, client-side developer utilities for DevOps engineers, cloud architects, SREs, and backend developers. Every tool runs entirely inside the browser — no uploads, no server round-trips, no data egress.

---

## The Local-First, Privacy-First Philosophy

Pasting sensitive data — stack traces, Kubernetes manifests, API keys, server logs — into random online utilities is a real security risk. Most tools process your input on a backend server, meaning your production secrets transit infrastructure you don't control.

ConfigDev eliminates this entirely:

- **Zero Ingress** — Data never leaves your machine. All parsing, encoding, and scrubbing runs inside your browser's V8 sandbox.
- **No Backend** — No databases, no history, no analytics on your input.
- **Offline Capable** — Once the page loads, disconnect from the internet. Every tool keeps working.
- **Verifiable** — Open DevTools → Network tab while using any tool. Zero outbound requests.

---

## Tools

### Security & DevSecOps

| Tool | URL | Description |
|---|---|---|
| PII Masker & Log Scrubber | [/pii-masker-log-scrubber](https://configdev.com/pii-masker-log-scrubber) | Strip emails, IPs, JWTs, credit cards, and secrets from raw logs locally before sharing with LLMs or issue trackers |
| K8s Manifest Sanitizer | [/k8s-manifest-sanitizer](https://configdev.com/k8s-manifest-sanitizer) | Base64 encode/decode Kubernetes Secret data blocks, convert stringData to data, and scrub manifests for safe Git commits |

### Infrastructure & Config

| Tool | URL | Description |
|---|---|---|
| Crontab to Systemd Converter | [/cron-to-systemd-converter](https://configdev.com/cron-to-systemd-converter) | Translate legacy crontab expressions into production-ready systemd `.service` and `.timer` unit files |
| Env to JSON Converter | [/env-to-json](https://configdev.com/env-to-json) | Parse standard `.env` key-value files into clean, formatted JSON objects ready for any pipeline |
| JSON to Env Converter | [/json-to-env](https://configdev.com/json-to-env) | Flatten nested JSON objects into standard `.env` key-value lines with configurable delimiter formatting |

### Networking & Data

| Tool | URL | Description |
|---|---|---|
| CIDR Subnet Calculator | [/cidr-subnet-calculator](https://configdev.com/cidr-subnet-calculator) | Compute subnet boundaries, usable host ranges, broadcast addresses, and network masks for any IPv4 block |
| CSV to JSON Schema Builder | [/csv-to-json-schema](https://configdev.com/csv-to-json-schema) | Inspect CSV column structures and auto-generate a valid JSON Schema Draft-07 specification file |

---

## Architecture

All tools follow the same pattern: a static Astro page wraps a React component mounted with `client:load`. The Astro layer handles all static output — layout, SEO metadata, JSON-LD structured data, educational content, and FAQ sections. The React component handles all interactive state — inputs, transformations, copy/download actions.

No tool makes any outbound network request after page load. Transformations use only browser-native APIs: `btoa`, `atob`, `TextEncoder`, `URL`, `FileReader`, `Blob`. You can verify this by opening DevTools Network tab while using any tool.

### CIDR Programmatic Routes

The CIDR Subnet Calculator generates a static detail page for every IPv4 prefix from `/3` to `/32` using Astro's `getStaticPaths`. Each page at `/cidr-subnet-calculator/[n]-subnet` is pre-rendered at build time from `src/data/cidr-subnets.json`, which contains pre-computed values for each prefix: subnet mask, binary mask, usable host count, AWS reserved IP count, default range seed, common use case, and a ready-to-copy Terraform block.

The `CIDRCalculator` component accepts optional `defaultIp` and `defaultCidr` props so each detail page pre-loads the calculator with the correct seed values for that prefix.

---

## Tech Stack

| Layer | Choice |
|---|---|
| Framework | [Astro](https://astro.build/) v7 — static output, zero-JS by default |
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
| Security & DevSecOps | PII Masker & Log Scrubber, K8s Manifest Sanitizer |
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
│       ├── CIDRCalculator.tsx    # Accepts defaultIp, defaultCidr, subnet props
│       ├── CronToSystemd.tsx
│       ├── CsvToSchema.tsx
│       ├── EnvToJson.tsx
│       ├── JsonToEnv.tsx
│       ├── K8sManifestSanitizer.tsx
│       └── PiiScrubber.tsx
├── data/
│   └── cidr-subnets.json         # Pre-computed specs for all /3-/32 prefixes
├── layouts/
│   └── Layout.astro              # HTML shell, canonical URL, meta tags, GA/Yandex
├── pages/
│   ├── index.astro               # Homepage: category grid, search/filter tabs
│   ├── cidr-subnet-calculator.astro
│   ├── cidr-subnet-calculator/
│   │   └── [subnet]-subnet.astro # Generates /3-subnet through /32-subnet at build time
│   ├── k8s-manifest-sanitizer.astro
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
├── robots.txt                    # Crawl directives, error/legal pages blocked
├── llms.txt                      # LLM-readable tool manifest
├── _redirects                    # Cloudflare Pages redirect rules
├── favicon.svg
└── icon.png
astro.config.mjs                  # Site URL, sitemap priorities, build format, integrations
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

The build emits flat `.html` files (`/page-name.html`, not `/page-name/index.html`) because `build.format` is set to `file` in `astro.config.mjs`. This eliminates the trailing-slash duplicate URL problem in Google Search Console.

---

## Environment Variables

Copy `.env.example` to `.env` and fill in values as needed. Both variables are optional — the site builds and runs fully without them.

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `PUBLIC_GA_ID` | Google Analytics 4 measurement ID (e.g. `G-XXXXXXXXXX`) |
| `PUBLIC_YANDEX_VERIFICATION` | Yandex Webmaster verification token |

These are injected into `Layout.astro` at build time via `import.meta.env`. The `PUBLIC_` prefix makes them safe for client-side exposure in Astro.

---

## Deployment

The project deploys to Cloudflare Pages.

- Build command: `npm run build`
- Output directory: `dist/`
- Node version: 22

Set `PUBLIC_GA_ID` and `PUBLIC_YANDEX_VERIFICATION` in the Cloudflare Pages environment variables dashboard if needed.

Manual deploy via Wrangler:

```bash
npm run deploy
```

This runs `wrangler pages deploy dist --project-name configdev --commit-dirty=true`.

---

## CI Pipeline

GitHub Actions runs on every push to `main` and every pull request targeting `main`.

Two jobs run sequentially:

1. **Lint** — runs `npm run lint` (`astro check`) to catch type errors and Astro diagnostics
2. **Build** — runs `npm run build` after lint passes; uploads `dist/` as an artifact (7-day retention)

Both jobs use Node 22 and `npm ci` for reproducible installs. In-progress runs for the same branch are cancelled when new commits arrive.

---

## SEO & Crawlability

- Sitemap generated at `/sitemap-index.xml` by `@astrojs/sitemap`
- All 7 tool pages: `priority 1.0`, `changefreq weekly`
- Homepage and about: `priority 0.8`, `changefreq monthly`
- Error pages (`/404`, `/500`) and legal pages (`/terms`, `/privacy`, `/contact`) excluded from sitemap and blocked in `robots.txt`
- Every tool page includes JSON-LD structured data: `WebApplication`, `FAQPage`, and `BreadcrumbList`
- CIDR detail pages include `TechArticle`, `WebApplication`, and `BreadcrumbList` structured data
- Canonical URLs set via `<link rel="canonical">` in `Layout.astro`

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

MIT — see [LICENSE](LICENSE).
