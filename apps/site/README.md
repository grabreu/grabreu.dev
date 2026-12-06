# site

Requires Node.js 22.12+ and [pnpm](https://pnpm.io). Run the commands from `apps/site`.

## Run

```bash
pnpm install
pnpm dev
```

Local site: <http://localhost:4321>.

## Checks

```bash
pnpm check
pnpm build
```

## Deploy

A merge to `main` builds the site and deploys it to Cloudflare Workers, authenticated by the `CLOUDFLARE_API_TOKEN` secret.
