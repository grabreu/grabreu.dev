# AGENTS.md

Guidelines for AI coding agents working in this repository.
Humans: see [README.md](README.md).

## Project context

Personal portfolio site: the front door recruiters land on, linking out to published projects and contact info.

| Path             | What                                 | Stack                              |
| ---------------- | ------------------------------------ | ---------------------------------- |
| `src`            | Pages, components and content        | Astro, Tailwind CSS                |
| `public`         | Favicons, Open Graph images, résumés | Static assets                      |
| `wrangler.jsonc` | Worker config                        | Cloudflare Workers (static assets) |
| `docs/adr`       | Decision records                     | Markdown                           |

## Before you start

1. Read the README.
2. Check `docs/adr` for decisions related to your change.

## Ground rules

- **Language:** all code, comments, docs, commit messages and PR descriptions in English.
- **Content:** all copy, experience and project entries (EN and PT) live in `src/data/content.ts`, not in the `.astro` files.
- **Secrets:** never commit secrets, tokens or `.env` files.
- **Dependencies:** do not add new packages without a clear reason stated in the PR.
- **Decisions:** add an ADR for a new pattern.

## Do not

- Push directly to `main`, force-push, or rewrite history.
- Edit workflows in `.github/workflows` unless the task is about CI/CD.
- Edit accepted ADRs. Supersede them with a new ADR instead.

## Verifying changes

Run the checks in the README.

## Conventions

- Commits: [Conventional Commits](https://www.conventionalcommits.org) e.g. `content: add project entry`.
- Branches: `<type>/<short-description>`, e.g. `docs/update-readme`.
- Docs: update the README when behavior, commands or configuration change.

## Astro

Consult the docs before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
