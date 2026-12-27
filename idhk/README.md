# Optional IDHK tools

Both options are off in a fresh checkout. Run these commands at the repository
root. They affect only this checkout. Keep the local changes out of commits
and disable them before syncing. Neither option requires the other.

## GitNexus skills

These are Markdown skills, not an MCP server or an index. Use a client with
GitNexus already configured and a current index for this checkout. Index
refreshes can generate files, including agent instructions. Review those
changes separately.

Copy the seven folders inside [gitnexus](gitnexus) directly into
`.agents/skills/` for Zed or Codex, or `.claude/skills/` for Claude Code.
Zed requires a [flat layout](../docs/src/ai/skills.md). To install in Bash
(including Git Bash), choose one destination and run the block below.
It checks for existing names before copying.

```bash
(
  set -eu
  dest=.agents/skills  # For Claude Code use .claude/skills
  for src in idhk/gitnexus/gitnexus-*; do
    target="$dest/${src##*/}"
    if [ -e "$target" ] || [ -L "$target" ]; then
      echo "Already present: $target" >&2
      exit 1
    fi
  done
  mkdir -p "$dest"
  cp -R idhk/gitnexus/gitnexus-* "$dest/"
)
```

In Zed, check **AI > Skills** for the project, then invoke
`/gitnexus-workflow` for the original IDHK impact and pre-commit checks.
The six reference skills are also available individually. The workflow
replaces the former always-on GitNexus section of `.rules`. It uses the
current index instead of embedding a snapshot of its statistics.

To disable after installation, remove only the copies you installed.
Use the same destination below. Locally edited files are left in place.

```bash
(
  set -eu
  dest=.agents/skills  # For Claude Code use .claude/skills
  for src in idhk/gitnexus/gitnexus-*; do
    target="$dest/${src##*/}"
    if [ ! -L "$target" ] && cmp -s "$src/SKILL.md" "$target/SKILL.md"; then
      rm "$target/SKILL.md"
      rmdir "$target" || echo "Kept extra files in $target" >&2
    fi
  done
)
```

## Cargo watch task

Requires zsh, Cargo, cargo-watch and the normal Zed build prerequisites.
Apply the [task patch](cargo-watch.patch) to add one entry to the local
`.zed/tasks.json`. This leaves an unstaged edit. If the check fails, inspect
the file for a previous installation or changed upstream context.

```bash
git apply --check idhk/cargo-watch.patch && git apply idhk/cargo-watch.patch
```

Use **Task: Spawn** and select **cargo watch --profile release-fast**.
The task opens its own terminal and runs `cargo watch -x "run --profile release-fast"`.
Stop it with Ctrl+C. To remove the entry, reverse just the patch.

```bash
git apply -R --check idhk/cargo-watch.patch && git apply -R idhk/cargo-watch.patch
```

From a clean checkout, `git status --short` should be empty again after both
options are removed. No change to upstream `AGENTS.md` or Zed source is needed.
