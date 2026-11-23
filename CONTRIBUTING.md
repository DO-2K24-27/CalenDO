# Contributing to CalenDO

Thanks for your interest in CalenDO! Bug reports, ideas and pull requests are all welcome.

## Reporting bugs and suggesting features

Open an issue on GitHub. For a bug, include:

- what you did, what you expected, and what happened instead
- the page or API endpoint involved, and the browser or device if it's a frontend issue
- screenshots or logs when they help

Check the existing issues first, in case it has already been reported.

## Making changes

1. Fork the repository and create a branch from `main` (for example `fix/week-view-overlap` or `feat/ics-export`).
2. Make your changes, keeping each pull request focused on one thing.
3. Run the checks for the parts you touched (see below).
4. Open a pull request against `main` that explains what changed and why. Add screenshots for UI changes.

> **Important:** every push to `main` builds the Docker images and deploys to the production cluster. Changes reach `main` only through reviewed pull requests.

## Running the project locally

See the [README](./README.md#getting-started) for how to start the stack with Docker Compose, seed the database and run each component on its own.

## Checks to run before opening a PR

CI runs these on every component, so running them locally first saves a round trip:

| Component | Commands |
| --- | --- |
| `backend/` | `go build ./...` and `go test ./...` (or `make test`) |
| `ical-importer/` | `go build` and `go test ./...` |
| `frontend/` | `npm ci`, `npm run lint` and `npm run build` |
| `image-generator/` | `pip install -r requirements.txt`, then `flake8 .` |

Go code should be formatted with `gofmt`. If you change API handlers or their Swagger annotations, regenerate the docs with `make swagger` in `backend/` to check they still build.

## Commit messages

The project uses [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add a fullscreen display page
fix: events in multiple calendars rendering every week
ci: remove Cosign installation step
```

Common types are `feat`, `fix`, `docs`, `refactor`, `test`, `ci` and `chore`. Commit messages can be in English or French.

## Code style

- **Frontend:** TypeScript and React function components with hooks, styled with Tailwind CSS. Follow the ESLint config.
- **Go:** standard Go conventions, `gofmt`, and the existing `internal/` package layout (handlers, repository, models).
- **Python:** keep `flake8` clean.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](./LICENSE) that covers the project.
