<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# AGENTS.md

Anweisungen für KI-Coding-Agenten stehen in **[`CLAUDE.md`](CLAUDE.md)** — bitte
zuerst vollständig lesen. Kurzfassung der wichtigsten Regeln:

- Zwei Apps: `static-site/` (öffentliche Seite) und Root-App (`src/`, `prisma/`, intern).
- Nie direkt auf `main` pushen; immer Branch + Pull Request mit grüner CI.
- `static-site/data/groups.json` nie von Hand ändern (wird aus der DB erzeugt).
- Keine `.env`-Dateien, Backups oder Secrets lesen/committen; keine Verbindung zu
  Produktivsystemen; Migrationen nur lokal.
- Quiz-Matching nur mit verifizierten Gruppen (`getMatchableGroups`).
- Aufgaben-Anleitungen: [`docs/runbooks/`](docs/runbooks/README.md); offene Aufgaben: `TODO.md`.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
