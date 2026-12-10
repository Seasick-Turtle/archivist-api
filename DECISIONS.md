# Decisions

## Template

### API-ADR-000: Title

- **Context:**
- **Options:**
- **Decision:**
- **Consequences:**

## Entries

### API-ADR-001: Two repositories

- **Context:** Archivist has a FastAPI backend and a Next.js frontend.
- **Options:** A single repository, or separate API and web repositories.
- **Decision:** Separate repositories: `archivist-api` and `archivist-web`.
- **Consequences:** Independent CI, deploys, and history, but a change spanning API and UI needs two pull requests.
