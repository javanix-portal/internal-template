# CLAUDE.md

This repository was created from `javanix-portal/internal-template`. The baseline files are in `.github/`; the rules of the organization's CI,
releases and dependency updates are in the `internal-ci` repository (https://github.com/javanix-portal/internal-ci, `CLAUDE.md` and `docs/`).
Replace this file with the project's own, keeping the section below until the checklist is done.

## New repository checklist (delete when done)

1. **Releases** (skip for a repository nobody releases): connect it to the Release button, `internal-ci/docs/release.md`, "Connect a
   repository to the button". Decide per component the `tag-prefix`, the `changelog`, the `version-files` (files whose number the build reads,
   `[]` when the version comes from the tag) and the `readme-examples`; write `.github/release.json` and `.github/workflows/release.yml`
   from `internal-ci/templates/release/` (the `tag` job only when the publish workflow starts on a tag); add `## [Unreleased]` to the
   changelog. Nothing to do at the organization level: the release GitHub App covers every repository. Never write a version or push a
   tag by hand.
2. **Dependency updates:** `.github/dependabot.yml` needs the project's ecosystems (one entry per directory with a manifest). **If the project uses a shared component** (`com.javanix.portal:*`, the `portal-lib` chart, `@javanix-portal/widgets`), add it to `internal-ci/config/consumers.json` too, or it gets no update pull requests (the weekly audit opens an issue if you forget); a Gradle app with our libraries also needs the registry and `ignore` entries commented in that file. Details: `internal-ci/docs/dependencies.md`.
3. **CI:** an app calls `internal-ci/.github/workflows/app-ci.yml@v1` (guide `internal-ci/docs/app-ci.md`); never copy the gitleaks step.
4. **Branch protection:** the required status checks are the names that really arrive (`ci / backend`, `gitleaks / scan`...).
5. **LICENSE, README, CODEOWNERS:** the project's own.
