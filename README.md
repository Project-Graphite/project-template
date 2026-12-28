# Project name

One sentence on what this is and who it is for.

*Put a picture here. Keep it in `.images/`.*

In a few sentences, tell readers what inspired the project and what you built.

## What it does

- Three to six things it does, the most useful first.

## How it works

A small diagram, and anything unusual about how the parts fit together.

## Run it

```sh
docker compose up
```

Then open http://localhost:8080.

## Project layout

| Folder | What it is |
| :--- | :--- |
| `web/` | Replace with the real services |

Part of [Project Graphite](https://project-graphite.com).

---

## Starting a new project

This is [Project Graphite](https://project-graphite.com)'s template. Create the repository from it
with **Use this template** in the Project-Graphite organisation, then work through this list and
delete everything from this line down, and the placeholder text above.

1. **Name the services.** Every top-level folder with a `Dockerfile` is a service, even in a
   one-service project. Rename `web/`, and in `.github/dependabot.yml` point the `docker` entry's
   `directory` at each service folder, one entry per service. Images are published as
   `ghcr.io/project-graphite/<repo>/<service>`.
2. **Give each service its checks.** A folder with `package.json` runs `npm ci`, then its `lint`,
   `test` and `build` scripts when they exist. A folder with a `Makefile` must provide `install`,
   `lint` and `test` targets.
3. **Edit `compose.yaml`.** It is for local development only: bind mounts, hot reload and dev ports.
   Production is described in `platform`.
4. **Add the project to Graphite.** Create it in Studio at `/studio/projects/new`. Open a pull request in [platform](https://github.com/Project-Graphite/platform) with `deploy/<slug>/deployment.yml`, using the lowercase repository name for `<slug>`.
   - For containers, add `compose.yaml` and `values`. Extend the service definitions in `shared/`.
   - For a static site, set `kind` to `pages`, define the build in `source` and keep only `IMAGE_TAG` in `values`.
   - Ask an organisation owner to enter any `${NAME:?}` secrets in the console. Merging the platform pull request deploys the project.
5. **Fill in the README above.** Start with a picture and why the project exists, then the live link, the stack and
   how to run it. [PixelPocket](https://github.com/Project-Graphite/pixelpocket) and [Strata](https://github.com/Project-Graphite/strata)
   show two ways to do it.

## How CI works

`.github/workflows/pipeline.yml` calls `reusable-pipeline` from [actions](https://github.com/Project-Graphite/actions).

- Pull requests run checks, build images without pushing them, scan for secrets and apply size and path labels.
- Pushes to `main` publish images and update `IMAGE_TAG` in `platform/deploy/<slug>/values` to trigger deployment.

Until the platform pull request in step 4 merges, the `Deploy` job fails on `main`. Checks and image builds still run.

Turn a stage off with its switch, for example `with: { deploy: false }`. The switches are `checks`,
`deploy`, `secrets-scan` and `conventions`. Labels from `.github/labeler.yml` mark changes to
`.github` as `ci` and Markdown as `docs`.

Pull request titles follow `type(scope): summary`, using one of `feat fix chore refactor docs test ci
perf revert style build`.
