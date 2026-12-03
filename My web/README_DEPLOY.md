# Quiz & Study Hub — GitHub + Render

## Run locally (Windows)
```bat
py -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000. For local Admin uploads, set the environment variables listed in `.env.example` in your terminal/IDE run configuration.

## GitHub repository
1. Extract this project and upload its contents to your GitHub repository (not the ZIP itself).
2. Keep the `notes/` folder in the repository.
3. Do not upload `.env`, `.venv`, database files, private uploads, certificates or private student documents.

## Admin Login + GitHub Notes
1. Deploy the project on Render using the included `render.yaml`.
2. In Render → your service → Environment, set `ADMIN_ID` and `ADMIN_PASSWORD` to a unique ID and strong, unique password. These are server-side environment variables, not values embedded in browser code.
3. Create a GitHub fine-grained personal access token restricted to this repository, with **Contents: Read and write** permission. Store it as `GITHUB_TOKEN` in Render. Never put the token in HTML, JavaScript, screenshots or a public repository.
4. Set `GITHUB_REPO` to `YOUR_USERNAME/YOUR_REPOSITORY`. Set `GITHUB_BRANCH` to your default branch (usually `main`).
5. Open `https://YOUR-SERVICE.onrender.com/admin`, sign in, choose an optional folder such as `Class-10/AI`, select a PDF and upload it. The server commits the PDF to `notes/` using GitHub's API.
6. The existing Notes Library is at `/viewer`. If Render auto-deploy is enabled, the GitHub commit may also trigger a redeploy. The upload is also copied into the running instance so it can appear immediately; the committed repository copy is the durable copy.

## Important storage notes
No database or persistent disk is required for the notes feature: GitHub is the durable storage. The GitHub repository must permit the token to write to the selected branch. GitHub API uploads through this dashboard are limited to PDFs smaller than 24 MB. GitHub repositories have size and bandwidth limits, so avoid treating GitHub as unlimited file storage.

The app's existing SQLite database, certificates and runtime uploads are separate from GitHub notes. Without a persistent disk, those runtime-generated files may be lost on instance replacement/redeploy. Notes committed to GitHub remain in the repository.

## Security
- Use a unique admin password; do not share it.
- Keep `GITHUB_TOKEN` and `SECRET_KEY` private in Render Environment settings.
- The public Notes Library serves PDFs committed to the repository. Only upload material you are allowed to publish.
