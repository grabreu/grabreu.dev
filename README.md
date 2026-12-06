# grabreu.dev

[![site](https://github.com/grabreu/grabreu.dev/actions/workflows/site.yml/badge.svg?branch=main)](https://github.com/grabreu/grabreu.dev/actions/workflows/site.yml)
[![License](https://img.shields.io/github/license/grabreu/grabreu.dev)](LICENSE)

My personal site: links out to what I've built and how to reach me.

Site: <https://grabreu.dev>

## Architecture

```mermaid
flowchart LR
  visitor((Visitor)) --> site[Site<br/>Astro<br/>Cloudflare Workers]
  ci[GitHub Actions] -->|wrangler deploy| site
```

| Component | Stack               | Path                     |
| --------- | ------------------- | ------------------------ |
| Site      | Astro, Tailwind CSS | [`apps/site`](apps/site) |

Decisions are recorded in [`docs/adr`](docs/adr).

## License

Licensed under the [MIT License](LICENSE).
