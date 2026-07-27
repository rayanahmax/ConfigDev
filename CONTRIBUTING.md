# Contributing to ConfigDev

Thank you for your interest in contributing. ConfigDev is a local-first tool suite — every contribution must preserve the core guarantee: no user data ever leaves the browser.

---

## Core Rule

No tool may make any outbound network request after the page has loaded. All processing must use browser-native APIs only. If a proposed feature requires a server call, it does not fit this project's architecture.

---

## Reporting Bugs

Open an issue and include:

1. A clear title describing the problem
2. Steps to reproduce
3. What you expected vs. what happened
4. Your browser and OS

When reporting issues with specific tools (e.g. a regex false-positive in the PII scrubber, a Base64 edge case in the K8s sanitizer), include a minimal reproduction input using dummy data. Do not paste real secrets, logs, or PII into issue reports.

---

## Suggesting New Tools

A good candidate tool for ConfigDev:

- Solves a real, recurring DevOps or infrastructure problem
- Can be implemented entirely in the browser using standard APIs
- Produces a deterministic output from a given input (no randomness, no external dependencies)
- Is not a thin wrapper around an existing browser feature

To suggest a tool, open an issue with the label `enhancement` and describe the problem the tool solves, the expected input/output format, and how it fits the local-first constraint.

---

## Pull Requests

For bug fixes and minor improvements:

1. Fork the repository
2. Create a branch: `git checkout -b fix/your-fix-description`
3. Make your changes
4. Run `npm run lint` — must pass with zero errors
5. Run `npm run build` — must complete successfully
6. Push and open a pull request against `main`

For new tools or significant features, open an issue first to discuss the approach before writing code.

### Branch naming

| Type | Pattern | Example |
|---|---|---|
| New tool | `feature/tool-name` | `feature/jwt-decoder` |
| Bug fix | `fix/description` | `fix/cidr-broadcast-edge-case` |
| Documentation | `docs/description` | `docs/update-readme` |
| Chore / config | `chore/description` | `chore/bump-astro-version` |

### Commit format

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add JWT decoder tool page
fix: correct base64 trailing newline in k8s sanitizer
docs: update README with CIDR programmatic routes
chore: bump astro to v7.1
```

### Adding a new tool — checklist

- [ ] React component in `src/components/tools/YourTool.tsx`
- [ ] Astro page in `src/pages/your-tool-slug.astro`
- [ ] Component imported with `client:load` in the page
- [ ] Page includes: `<Layout>` wrapper, canonical-compatible `title` and `description` props, JSON-LD structured data (`WebApplication`, `FAQPage`, `BreadcrumbList`), breadcrumb nav, privacy assurance badge, educational content sections, FAQ, `<RelatedTools>`
- [ ] Tool added to `toolsConfig`, `toolsPrivacy`, or `toolsNetwork` array in `src/pages/index.astro`
- [ ] Tool added to the correct category in `toolCategories` in `src/components/shared/Navbar.astro`
- [ ] Tool added to hero tools list in `astro.config.mjs` for sitemap priority 1.0
- [ ] `robots.txt` requires no changes (tool pages should be crawlable)
- [ ] Stats counter in `index.astro` incremented
- [ ] `npm run lint` passes with zero errors
- [ ] `npm run build` completes successfully

---

## Code Style

The project does not use a separate ESLint config — `astro check` (`npm run lint`) handles type checking across `.astro` and `.tsx` files. Match the existing style:

- Tailwind utility classes for all styling — no inline `style` attributes, no CSS modules
- Functional React components with TypeScript, no class components
- `useId()` for form element ID/label associations
- `aria-label`, `aria-labelledby`, and semantic HTML on all interactive elements
- No `console.log` left in committed code

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
