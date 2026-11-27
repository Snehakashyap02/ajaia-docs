# Ajaia Docs

A lightweight collaborative document editor built for the Ajaia AI-Native Full Stack Developer assignment. The project deliberately focuses on a complete, testable product slice rather than recreating Google Docs.

## Features

- Create, rename, edit, save and reopen documents.
- Rich text: bold, italic, underline, title/headings, bulleted lists, numbered lists, undo/redo and clear formatting.
- Import `.txt`, `.md` and `.docx` files into editable documents (UTF-8 text, maximum 2 MB).
- Seeded demo accounts and signed session cookies.
- Share documents with another seeded user as editor or viewer; owners can revoke access.
- Owned and shared document sections.
- Server-side authorization on document read, update, delete and share routes.
- HTML sanitization before content is persisted.
- SQLite persistence locally; configurable database URL for hosted Postgres.
- Health endpoint at `/health`.

## Local setup

Requires Python 3.11 or newer.

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set a session secret (recommended even locally)
# macOS/Linux
export SESSION_SECRET="replace-with-a-long-random-secret"
# Windows PowerShell
$env:SESSION_SECRET="replace-with-a-long-random-secret"

# 4. Start the app
uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000.

### Demo accounts

| User | Email | Password |
|---|---|---|
| Sneha Demo (owner) | `sneha@ajaia.demo` | `sneha123` |
| Alex Reviewer (collaborator) | `alex@ajaia.demo` | `alex123` |

Suggested sharing demo:

1. Sign in as Sneha.
2. Create a document and add some formatted text.
3. Select **Share**, invite `alex@ajaia.demo`, and choose **Can edit** or **Can view**.
4. Sign out and sign in as Alex to see the document under **Shared with me**.
5. With viewer access, editing is disabled and API writes return HTTP 403.

## Tests

```bash
pytest -q
```

The main integration test verifies login, document creation, persistence, sharing, and server-side read-only enforcement for a viewer.

## Deployment (Render)

The repository includes `render.yaml` for a Render web service. The included SQLite disk is persistent but requires a paid Render service/disk. For a no-disk deployment, provision a managed PostgreSQL database and set `DATABASE_URL` to its SQLAlchemy URL (for example `postgresql+psycopg://...`). The PostgreSQL driver is included in `requirements.txt`.

Required environment variables:

- `SESSION_SECRET`: long random secret; do not use the development default.
- `COOKIE_SECURE=true`: enable secure cookies behind HTTPS.
- `DATABASE_URL`: optional; defaults to local SQLite.

After deployment, verify `/health`, sign in with the demo accounts, create a document, share it, and test the viewer permission. Rotate or replace demo credentials before exposing the app publicly. This demo intentionally seeds fixed accounts for reviewer convenience; it is not production identity management.

## Scope and known limitations

- The editor uses the browser's built-in `contenteditable` and formatting commands to keep the build dependency-light. It is not a full ProseMirror/TipTap editor; toolbar behavior can vary slightly by browser.
- No real-time simultaneous editing, comments, version history, export, password reset, email invitations, or enterprise identity provider.
- Sharing is limited to seeded users. There is no public link sharing.
- DOCX import extracts paragraph text; complex tables, embedded images and advanced styles are not preserved.
- SQLite is suitable for this small demo. Use managed Postgres and migrations for a larger production workload.
- The seeded accounts and fixed demo passwords are for evaluation only.

## Product decisions

See [ARCHITECTURE.md](ARCHITECTURE.md) and [AI_WORKFLOW.md](AI_WORKFLOW.md).
