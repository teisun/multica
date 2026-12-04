# Tomcat fork workflow

```text
multica-ai/multica (main)
          | fetch + fast-forward
          v
teisun/multica (main, upstream-only)
          | merge + resolve conflicts
          v
teisun/multica (feat/tomcat-agent, Tomcat integration)
```

Use `feat/tomcat-agent` for the Tomcat integration. The fork's default `main`
branch remains upstream-only; selecting the default branch does not select the
integration. These remotes are independent sources, not automatic synchronization.

Start with a clean working tree on `feat/tomcat-agent`.

## Changes from another machine

```sh
git fetch origin
git merge --ff-only origin/feat/tomcat-agent
```

If both sides have commits, inspect the differences, then use a normal
`git merge origin/feat/tomcat-agent`, resolve conflicts and validate. Do not reset
or force-push to discard either side's work.

## Updates from the source project

```sh
git fetch origin
git switch main
git merge --ff-only origin/main
git fetch --no-tags git@github.com:multica-ai/multica.git main
git merge --ff-only FETCH_HEAD
git push origin main
git switch feat/tomcat-agent
git merge --ff-only origin/feat/tomcat-agent
git merge main
# Resolve conflicts and validate before uploading.
git push origin feat/tomcat-agent
```

`origin` is `git@github.com:teisun/multica.git`; the source repository is
`git@github.com:multica-ai/multica.git`. Fetching the source URL does not require
an `upstream` remote. Stop and inspect any refused fast-forward rather than
resetting or force-pushing. Push only `main` and `feat/tomcat-agent`, not backup
references or tags.

## Runtime and database boundaries

- Use an ACP-enabled Tomcat CLI (minimum declared version `0.1.97`); version alone
  is not a capability check. `MULTICA_TOMCAT_PATH` and `MULTICA_TOMCAT_MODEL` select
  the executable and optional model. Tasks require an explicit absolute workspace.
- Runtime instructions and skills use `AGENTS.md` and `.agents/skills`. Existing
  user-authored sidecars must survive task cleanup.
- Back up the existing instance's database, configuration and uploads before
  upgrading. Rehearse migrations on a restored copy; never substitute an empty
  database for the existing instance.
- The Tomcat whitelist migration is `764_runtime_profile_add_tomcat`. Existing
  Tomcat entries at `584`, `607`, `660`, and `762` stay in the ledger. The runner
  keys by full filename stem, so upstream's migrations at `660` and `762` still run.
  This fork retains its existing protocol families, including MuseApp. Rolling
  back `764` preserves existing rows but stops accepting new Tomcat writes.
- A provider terminal response is not the same as confirmed cleanup. If the
  forwarder cannot acknowledge shutdown within the host's bounded handoff, the
  existing `cleanup_unconfirmed` path preserves the worktree and blocks automatic
  continuation. Check owned processes before manually retrying; do not restart a
  shared Tomcat service as a cleanup shortcut.

This branch targets local source-based development. It does not claim npm,
container-image, GitHub Release, mobile or upstream-PR release readiness. Keep
secrets, backups and private acceptance artifacts out of Git.
