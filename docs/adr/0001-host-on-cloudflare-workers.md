# 0001. Host on Cloudflare Workers

- **Status:** accepted
- **Date:** 2026-12-06

## Context

The site is static (Astro) and needs hosting on Cloudflare, where the domain already lives. Cloudflare offers Pages and Workers with static assets. Cloudflare publishes a [guide to migrate from Pages to Workers](https://developers.cloudflare.com/workers/static-assets/migration-guides/migrate-from-pages/) and recommends Workers for related features such as Durable Objects and Workflows. For a static site both work the same today.

## Decision

Deploy the built site as a Worker with static assets, using `wrangler deploy` from CI. Workers avoids a later migration and keeps a single platform if the site ever needs dynamic code.

## Consequences

- The deploy config is `wrangler.jsonc`, with no Pages project.
- The custom domain was attached in the Cloudflare dashboard and is not declared in `wrangler.jsonc` (TODO: declare it as a `custom_domain` route).
