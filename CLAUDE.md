# Acute medicine paper digest — instructions for Claude Code

## What this project is

A weekly automated digest of potentially relevant papers for acute
medicine clinicians. Pipeline: PubMed API → n8n (fetch, score, summarize
via LLM) → Notion (dashboard) + email. Clinician feedback collected in
Notion feeds back into `feedback-log.md`, which is used to revise
`prompts/relevance-scoring.md` over time. Full context in `README.md`.

## First-time setup

If the Notion and n8n MCP servers aren't connected yet, walk me through
connecting them before doing anything else:

1. **Notion** — ask whether I want the hosted server (OAuth, no key
   needed — just opens a browser to authorize) or the self-hosted one
   (needs an internal integration token from notion.so/my-integrations,
   stored as `NOTION_API_KEY`). Recommend hosted unless I say otherwise.
2. **n8n** — ask for my n8n instance URL and API key (from the n8n
   instance's settings), stored as `N8N_HOST` and `N8N_API_KEY`.

Never write these values into any file that gets committed. Use
environment variables or the MCP client config only. Confirm `.env` (or
wherever the values land) is covered by `.gitignore` before proceeding.

## Working conventions

- Build and test n8n workflows in a **deactivated** state first. Don't
  activate the schedule trigger until I've reviewed a manual test run.
- After any change to the n8n workflow, export the updated workflow JSON
  to `n8n/workflow-backup.json` and commit it.
- The scoring prompt (`prompts/relevance-scoring.md`) is the main thing
  that should evolve over time — treat it as the "tunable" part of this
  project, and everything else as comparatively stable infrastructure.
- Ask before making structural changes to the Notion database schema
  (adding/removing properties) — I want a heads-up since clinicians will
  be looking at it directly.
