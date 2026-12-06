# project: template for a project with a team wiki

Template for a project repository that carries a **team wiki** in `.wiki/`,
managed with [llm-wiki](https://github.com/softalks/llm-wiki) (fork of
[nvk/llm-wiki](https://github.com/nvk/llm-wiki), the original). The wiki is
committed with the project, so everyone with access to the repository reads it
(everyone, if the repository is public). Its rules are in
[.wiki/README.md](.wiki/README.md); the agent's rules, in [CLAUDE.md](CLAUDE.md).

The files come from the `team-wiki/` template of the hub template
[softalks/kb](https://github.com/softalks/kb), which is where they are
maintained.

> **New here?** The team guide,
> [GETTING-STARTED.md](https://github.com/softalks/kb/blob/main/.github/GETTING-STARTED.md),
> covers the plugin, your personal hub, the cloud environment and daily use.

## After "Use this template"

1. **Give the wiki its own identity.** The template ships without `wiki_id`,
   so that every repository created from it gets a different one. From the
   repository root:

   First simulate it (without `--apply`):

   ```bash
   llm-wiki identity assign --local --json
   ```

   It must report `status: would-assign` with `slug` and `registry_id` set to
   `null`: a team wiki is not registered in your hub, so `--apply` will not
   touch the hub's `wikis.json`. If they are not `null`, stop: the wiki is
   registered in your hub's `local_wikis` (see the hub's `CLAUDE.md`). Then:

   ```bash
   llm-wiki identity assign --local --apply
   ```

   It writes `wiki_id` to `.wiki/config.md` and logs the operation in
   `.wiki/log.md`. It reports `status: partial` because the wiki is not
   registered in the hub; that is expected.
2. **Describe the wiki** in `.wiki/config.md`: `title`, `description` and the
   scope. If the repository is **public**, set `audience: public`: then the
   hook and CI also block `access: team` sources and turn their warnings into
   errors.
3. **Rename** the heading of [CLAUDE.md](CLAUDE.md) and add the project's own
   instructions above the team wiki section.
4. **Protect `main`** (recommended): require a pull request and the `wiki`
   check. CI runs only on pull requests, so without protection a direct push
   to `main` skips it.
5. **Validate:**

   ```bash
   llm-wiki lint --local --fail-on critical
   git check-ignore -v .wiki/config.md    # must print nothing
   ```

## The pre-push hook

`.githooks/pre-push` runs the same privacy and size checks as CI, before every
push. Enable it once per clone:

```bash
bash scripts/cloud.sh
```

`scripts/cloud.sh` sets `git config core.hooksPath .githooks` (idempotent; it
never replaces a different `core.hooksPath` and always exits 0). In Claude Code
cloud containers, a setup script that runs the checkouts' `scripts/cloud.sh`
enables it in every new container.

## Layout

| Path | What it is |
|---|---|
| `.wiki/` | The team wiki: `config.md`, `schema.md`, indexes, `raw/`, `wiki/`, `output/`, `log.md` |
| `.wiki/README.md` | The team wiki's rules |
| `.wiki/.sessions/config.json` | Session and feedback capture disabled |
| `.wiki/inbox/.gitkeep` | Keeps `inbox/` in clean clones (lint requires it); its content is ignored |
| `.gitignore`, `.gitattributes` | Personal or temporary wiki parts ignored; `log.md` merges by union |
| `.githooks/pre-push` | Privacy and size checks (hook and CI) |
| `.github/workflows/wiki.yml` | CI: lint (fails only on critical findings) and the hook's checks |
| `.github/pull_request_template.md` | Checklist for pull requests that touch `.wiki/` |
| `scripts/cloud.sh` | Container preparation: enables the hook |
| `CLAUDE.md` | Agent rules, with the team wiki section |
| `.claude/settings.json` | Lets a cloud session report back to the session that orchestrates it (`send_message`) without a permission prompt; see below |

## Orchestrated sessions

A Claude Code cloud session can orchestrate others: create them, send them
work and read their transcripts. A child session can report back with
`send_message`, but in Auto mode that call waits for a person to approve it,
and an orchestrating session is not allowed to pre-approve it for its
children. `.claude/settings.json` allows that one tool, so a child session
created on this repository can tell its orchestrator when it is done.

- Claude Code reads this file only in sessions with this repository alone; in
  a session with several repositories the rule does not apply.
- It allows sending messages only. The receiving session treats them as
  information from a peer, not as instructions from its person.
- To keep the prompt, delete the file.
