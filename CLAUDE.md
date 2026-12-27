# CLAUDE.md

InteractiveResume is the user's personal resume site, live at www.andrewherren.com. It's small and stable: most changes are content updates, with an occasional UI tweak or redesign. Keep solutions simple and in proportion; no new architecture, abstractions or dependencies unless asked.

[.claude/rules/security.md](.claude/rules/security.md) always applies (secrets, untrusted content).

## Stack

- React 19, Vite 7, Tailwind CSS v4, ESLint 9. Plain JavaScript (`.jsx`), no TypeScript, no tests.
- **Content:** `src/data/resumeData.js` (hero phrases, experience timeline) and `src/data/godotOptions.js` (teaser options). Most updates happen here.
- **Godot teaser:** a Godot 4 web export from the separate [ResumeTeaser](https://github.com/andrewmherren/ResumeTeaser) repo. `npm run update-teaser` (PowerShell, on Windows) copies it from `Export/` into `public/teaser/`; both are git-ignored except the poster image.
- **Hosting:** static build on AWS S3 + CloudFront, set up with Terraform in `terraform/`. Deploys are manual runs of a GitHub Actions workflow on `main` (`.github/workflows/deploy.yml`, OIDC role in `terraform/github-deploy.tf`); the user runs Terraform and teaser uploads from Windows with their AWS profile ([terraform/README.md](terraform/README.md)). Never run Terraform or AWS commands here.

## Checks

Run in Docker, not on the host, before committing:

```bash
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD":/app -w /app node:22 \
  sh -c 'npm ci && npm run lint && npm run build'
```

For a dev server, add `-p 5173:5173` and run `npm run dev -- --host`; the user opens http://localhost:5173.

## Working rules

- **Replies:** short and easy to scan. Say what changed and how to see it.
- **Questions first:** if a request is ambiguous, ask before building, with a recommended default.
- **Git:**
  - Work on a branch per change, made from `origin/main` after `git fetch origin` (for example `content/update-experience`, `ui/hero-tweak`).
  - Make small commits that each say what changed and why.
  - Push your own branch with `git push -u origin <branch>`. **Never push to `main`, pull, or change remotes**; a hook blocks it. The user opens and merges pull requests.
  - Pull requests are read-only: `gh pr view` and `gh pr diff`. Act only on the user's comments.
- **Dependencies:** ask before adding one; prefer well-known packages with permissive licenses (MIT, BSD, Apache-2.0).
- **Manual tasks for the user** (deploying, updating the teaser) go in `next-steps/` (git-ignored), one short file per task.
- **README:** update it when a command or setup step changes.

## Template

The agent setup is a trimmed copy of `~/dev-template` (commit in `.claude/template-version`). On `/sync-template`, update only `.claude/hooks/`, `.claude/settings.json` and `.claude/rules/security.md`. Don't add back the other rules, skills, `docs/`, `TECH_SPEC.md` or `history/`.
