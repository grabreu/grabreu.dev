# grabreu.dev

[![Pipeline](https://github.com/grabreu/grabreu.dev/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/grabreu/grabreu.dev/actions/workflows/pipeline.yml)
[![License](https://img.shields.io/github/license/grabreu/grabreu.dev)](LICENSE)

My personal site: links out to what I've built and how to reach me.

Site: <https://grabreu.dev>

Docs: [`adr`](docs/adr).

## Architecture

```mermaid
flowchart LR
  visitor((Visitor)) --> site[Site<br/>Astro<br/>Cloudflare Workers]
  ci[GitHub Actions] -->|wrangler deploy| site
```

| Component | Stack                              | Path                               |
| --------- | ---------------------------------- | ---------------------------------- |
| Site      | Astro, Tailwind CSS                | [`src`](src)                       |
| Worker    | Cloudflare Workers (static assets) | [`wrangler.jsonc`](wrangler.jsonc) |

## Run

Requires Node.js 22.12+ and [pnpm](https://pnpm.io).

```powershell
pnpm install
pnpm dev
```

Local site: <http://localhost:4321>.

## Commands

```powershell
# checks
pnpm check
pnpm build

# update packages without major bumps
pnpm outdated
pnpm update
```

## Deploy

A merge to `main` builds the site and deploys it to Cloudflare Workers, authenticated by the `CLOUDFLARE_API_TOKEN` secret.

## License

Licensed under the [MIT License](LICENSE).
