# CLAUDE.md

Personal portfolio site for Witchaya Morakotsriwan (Awoy), Data Engineer. Live at https://awoy.info.
Go + Gin server rendering HTML templates, deployed to Google App Engine. Resume PDF is hosted on Google Cloud Storage.

## Commands

```bash
go run main.go          # local server on http://localhost:8081
go build ./...          # compile check
gofmt -l .              # list unformatted files
```

There are no automated tests.

## Layout

- `main.go` – entry point only (router + `routes.SetupRoutes`). Keep it minimal.
- `routes/routes.go` – all routes, static dirs (`/static`, `/image`) and `LoadHTMLGlob("templates/*")`.
- `handlers/` – one handler per file, exported PascalCase names.
  - `home_handler.go` – `/` renders `index.html`.
  - `resume_handler.go` – `/download-resume` proxies the resume PDF from GCS with download headers; `/sc2` proxies an SC2 hotkeys file.
- `templates/index.html` – current live single-page site (uses `static/css/styles.css`, `static/js/script.js`).
- `templates/index_v2.html` + `static/css/v2.css` + `image/v2/` – new design (2027 resume content). **Not wired to any route yet.** To make it live, change `handlers.Home` to render `index_v2.html` (only with the owner's OK).
- `app.yaml` – App Engine config (runtime `go125`, F1, max 5 instances).
- `cloudbuild.yaml` – Cloud Build pipeline. `deploy.sh` – manual deploy (reads `.env`).
- `file/` – the one resume PDF the pipeline uploads. `file/*.pdf` is gitignored, so force-add it.

Frontend is plain HTML/CSS/vanilla JS. No frameworks, no build step.

## Git workflow

- Branches: `master` (production), `dev`, `feat`. Work on `feat` (or `dev`), then open a PR into `master`.
- Commit messages follow **Conventional Commits**: `feat:`, `fix:`, `chore:`, `docs:`, `style:`, `refactor:`, `ci:`. Short imperative subject, optional body.
- Never commit `.env`. The only PDF committed is the current resume in `file/` (see below).

## Deployment

- A Cloud Build **push trigger on `master`** runs `cloudbuild.yaml` automatically: merging a PR or pushing to `master` deploys to production. Treat any push/merge to `master` as a production deploy.
- `cloudbuild.yaml` steps:
  1. Takes the first `file/*.pdf` in the repo, **deletes every `*.pdf` in `gs://my-resume-for-download`**, uploads that PDF and makes it public.
  2. `gcloud app deploy app.yaml`.
- `deploy.sh` does the same from a local machine using `.env` (`ACCOUNT_ID`, `PROJECT_ID`, `RESUME_BUCKET_NAME`).

## Updating the resume

The pipeline uploads the resume itself; do not upload to GCS by hand.

1. Keep exactly **one** PDF in `file/` (remove the old one with `git rm`). Step 1 of `cloudbuild.yaml` takes the first `file/*.pdf` alphabetically, deletes every PDF in `gs://my-resume-for-download`, uploads it and makes it public.
2. `file/*.pdf` is gitignored, so add the new one with `git add -f file/<name>.pdf`.
3. In `handlers/resume_handler.go`, update `resumeURL` (`https://storage.googleapis.com/my-resume-for-download/<name>.pdf`) and the `filename=` in `Content-Disposition` to the same file name.
4. Commit (e.g. `chore: update resume to 2027`), PR into `master`; merging deploys.

Do not remove the resume-upload step from `cloudbuild.yaml`.
