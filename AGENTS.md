# Repository Guidelines

## Project Structure

- `app/api.py` serves the FastAPI endpoints and the web UI in `app/static/`. `app/ingest.py` loads, chunks, and embeds documents. `app/rag.py` handles retrieval and answer generation, and `app/utils.py` configures models and the vector store.
- `data/` contains source documents. Keep them under category folders such as `data/faqs/` because ingestion uses the top-level folder as category metadata.
- `init-db/init.sql` initializes the pgvector schema. `seed/qna_test.json` holds reference questions and answers for the unfinished RAGAS evaluator in `app/eval_ragas.py`.

## Build and Run Locally

Set `DATABASE_URL` and `OPENROUTER_API_KEY` in a root `.env` file. Use the Compose service hostname `postgres` in the database URL and check the driver prefix against the installed `langchain-postgres` version.

- `docker compose up -d --build` builds the app image and starts FastAPI and PostgreSQL. Open `http://localhost:8000` to use the UI.
- `docker compose logs -f app` streams app logs while you exercise ingestion and retrieval.

## Coding Style

Use four spaces for Python indentation, `snake_case` for functions and variables, `PascalCase` for classes, and `UPPER_SNAKE_CASE` for constants. Follow the existing async patterns for API and database calls. The repository has no configured formatter or linter.

## Testing

The repository has no automated test suite or coverage threshold. For ingestion or retrieval changes, start ingestion with `POST /ingest` and poll `GET /ingest/status` until it reports success. Send a question from `seed/qna_test.json` to `POST /ask` and check the answer and its sources. Also try a question the documents cannot answer and verify the assistant replies “I don't know.”

## Commits and Pull Requests

Recent commits use short, lowercase subjects. Keep the subject specific, for example `fix ingestion status reporting`. In the pull request, explain what changed, record the checks you ran, link related issues when available, and include screenshots for UI changes.

## Configuration and Data

Keep credentials in the ignored `.env` file. Use documents approved for processing by OpenRouter. Keep `EMBEDDING_DIMENSIONS` aligned with the schema. Changes to the initialization SQL require a separate schema update on existing database volumes.
