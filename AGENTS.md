# AGENTS.md

Guidelines for AI coding agents working in this repository.
Humans: see [README.md](README.md).

## Project context

Personal portfolio site: the front door recruiters land on, linking out to published projects and contact info.

| Path        | What                                         | Stack                                                   |
| ----------- | -------------------------------------------- | ------------------------------------------------------- |
| `apps/site` | Pages, components, content and Worker config | Astro, Tailwind CSS, Cloudflare Workers (static assets) |
| `docs/adr`  | Decision records                             | Markdown                                                |

## Before you start

1. Read the README of the area you are changing.
2. Check `docs/adr` for decisions related to your change.

## Ground rules

- **Language:** all code, comments, docs, commit messages and PR descriptions in English.
- **Content:** all copy, experience and project entries (EN and PT) live in `apps/site/src/data/content.ts`, not in the `.astro` files.
- **No language tooling at the root:** each app keeps its own tooling and config files in its folder under `apps/`.
- **Secrets:** never commit secrets, tokens or `.env` files.
- **Dependencies:** do not add new packages without a clear reason stated in the PR.
- **Decisions:** add an ADR for a new pattern.

## Do not

- Push directly to `main`, force-push, or rewrite history.
- Edit workflows in `.github/workflows` unless the task is about CI/CD.
- Edit accepted ADRs. Supersede them with a new ADR instead.

## Verifying changes

Run the checks in the README of each area you changed.

## Conventions

- Commits: [Conventional Commits](https://www.conventionalcommits.org) with the area as scope, e.g. `content(site): add project entry`.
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
