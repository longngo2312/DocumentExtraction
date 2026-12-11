# Contributing

Thanks for helping out. This guide covers how to report problems, set up the project locally, and get a pull request merged.

## Ways to contribute

- **Bug reports**: something broken or behaving differently from the README.
- **Feature ideas**: open an issue describing the problem you want solved, not only the solution.
- **Pull requests**: fixes, features, and documentation improvements.

Check the [open issues](https://github.com/longngo2312/DocumentExtraction/issues) first, in case someone has already reported it or is working on it. For anything larger than a small fix, comment on the issue (or open one) before you start, so we can agree on the approach before you put in the time.

## Reporting bugs

Open an issue and include:

- Your OS, and whether you ran it with Docker (`docker compose up`) or local development (`npm run dev`)
- Your GPU and how much VRAM it has
- The `OLLAMA_MODEL` value from `api/.env`
- Steps to reproduce, what you expected, and what happened instead
- The API logs (the `api` output of `npm run dev`, or `docker compose logs api`)
- Any errors from the browser console

**Never attach private or confidential documents.** If a bug only shows up with a certain file, make a small sample file with made-up content that reproduces it.

## Security issues

Do not open a public issue for a security problem. Report it privately through GitHub: go to the repository's **Security** tab and click **Report a vulnerability**.

## Development setup

You need:

- [Node.js](https://nodejs.org/) 22 (the Dockerfiles use `node:22-alpine`)
- [Docker](https://docs.docker.com/get-docker/), to run Qdrant
- [Ollama](https://ollama.com/) running locally, with both models pulled:

  ```bash
  ollama pull qwen2.5:7b-instruct-q4_K_M
  ollama pull nomic-embed-text
  ```

Then, from the repository root:

```bash
npm run setup                       # installs root, api/ and frontend/ dependencies
cp api/.env.example api/.env
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
# paste the output after JWT_SECRET= in api/.env
docker run -d -p 6333:6333 qdrant/qdrant:v1.19.0
npm run dev
```

`npm run dev` starts the API at http://localhost:3000 (it reloads on save) and the frontend at http://localhost:5173. Use `npm run dev:api` or `npm run dev:web` to run just one side. `frontend/.env` is already in the repository and points at the local API; put machine-specific overrides in `frontend/.env.local`.

## Project layout

```
api/        Express 5 + TypeScript: parsing, extraction worker, RAG, auth
  src/features/<feature>/   one folder per feature (auth, document, schema,
                            extraction, parsing, RAG), mostly split into controllers/,
                            services/, sql/ or sqls/, models/, dtos/, utils/
  src/db/                   the shared admin database and per-user databases
  src/routes/               Express routers
frontend/   React 19 + MUI + Zustand, built with Vite
  src/pages/, src/components/, src/stores/, src/api/
docs/       Design notes for each build phase
```

The design notes in `docs/` explain why things work the way they do. Read the one for the area you are changing before making big changes there.

## Before opening a pull request

From the repository root:

```bash
npm run typecheck    # tsc for both api/ and frontend/
npm run lint         # ESLint on the frontend
```

Then run the check scripts from `api/`:

```bash
cd api
npx tsx src/features/schema/schema.check.ts                     # no services or .env needed
npx tsx --env-file=.env src/features/RAG/rag.check.ts           # needs api/.env, no services
npx tsx --env-file=.env src/features/RAG/rag.check.ts --live    # also needs Ollama and Qdrant running
```

If you change extraction, search or chat, run the `--live` version too. Then try your change in the running app.

## Code conventions

- **Checks are plain `assert` scripts**, with no test framework (see `*.check.ts` under `api/src/features`). They guard bugs that would otherwise fail silently, such as a wrong highlight or another user's document in an answer. If you fix one of those, consider adding an `assert` for it.
- **SQL lives in the feature's `sql/` or `sqls/` folder** as named statements with `?` placeholders. Pass values as parameters; never build SQL by inserting user input into the string.
- **Keep each user's data separate.** Each user has their own SQLite database (`api/src/db/tenantDb.ts`). All users share one Qdrant collection, so every Qdrant read and delete must go through the tenant filter in `api/src/features/RAG/vector/qdrant.ts`. Do not import the Qdrant client anywhere else. A query that skips the filter would show one user's documents to another.
- **Comments explain why, not what.** Say why the code is the way it is, or what goes wrong if someone changes it. Skip comments that repeat the code.
- **Settings come from `api/.env`** and are checked at startup in `api/src/env.ts`. A new required setting must be added to the `REQUIRED` list there, to `api/.env.example`, and to the Configuration table in the README.
- **Nothing secret goes in `frontend/.env`.** Every `VITE_` value is built into the JavaScript the browser downloads.

## Pull requests

- Branch from `main`.
- Keep each pull request to one focused change. Unrelated fixes go in separate pull requests.
- Link the issue it addresses (for example, `Fixes #12`).
- Describe what changed and why.
- Include screenshots for UI changes.
- Call out any new environment variables or database changes (new tables or columns), since existing users will need to update their setup or data.

## License

This project is licensed under the [Apache License 2.0](LICENSE). By submitting a contribution, you agree that it is licensed under the same terms. There is no separate contributor license agreement (CLA) to sign.
