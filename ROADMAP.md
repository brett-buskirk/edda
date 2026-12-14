# Roadmap

_What's planned for edda — check items off as they ship. Each phase is a version milestone and a
focused PR._

## Shipped
- [x] **v0.1.0 — the v1 verb surface** · one self-contained script built to the locked design:
  `init` · `new` · `edit` · `add` (plain / `-t` timestamp / `-` stdin) · `read` (glow → bat →
  minimal → cat, pipe-safe) · `list`/`ls` (with label filtering) · `search`/`grep` · `path`. The
  `env > config > default` vault ladder, the closed frontmatter schema, verb-first grammar with the
  bareword fast-path, two-level help, a `NO_COLOR`/non-TTY-aware palette, the `shellcheck` CI gate,
  and a throwaway-vault test harness.
- [x] **v0.1.1 — search fallback parity** · the `grep -r` fallback is now case-insensitive + extended
  regex (`-iE`), so `search` behaves the same whether or not `rg` is installed.
- [x] **v0.2.0 — `rm` (soft-delete)** · `edda rm <note>` moves a note to `$EDDA_VAULT/.trash/` (never
  a hard delete), behind the `confirm()` `/dev/tty` gate or `--force`; a repeat delete of the same
  name is timestamp-suffixed, never clobbered.
- [x] **v0.3.0 — `labels`** · `edda labels` lists every label in use with counts; `edda labels <note>
  -a/-r` adds/removes labels, rewriting the closed `labels:` field in place (no YAML library).
- [x] **v0.4.0 — `mv` / `rename`** · re-slug a note's file and update its `title:` in sync; a
  same-slug rename is a title-only change; never overwrites a different existing note.
- [x] **v0.4.1 — render fix** · `read` renders straight to the terminal so `glow`/`bat` colorize
  (it had been capturing their output, which made them fall back to plain text).
- [x] **v0.5.0 — `backup`** · archive the vault to a timestamped `.tar.gz` (dir / file / stdout).
  Stays offline — edda makes the archive; the upload is delegated (a synced folder, `rclone`, cron).

- [x] **v0.6.0 — `completion`** · `edda completion bash` prints a tab-completion script (commands,
  note names, labels, options) to source from `~/.bashrc`; edda installs nothing itself.

## Next
- [ ] **`open`** · hand a note to the OS opener (respecting the offline, editor-delegation posture).

## Maybe someday (nice-to-have, not planned)
- `daily` / `template` — scaffold a note from a template or a dated journal entry.
- `export` — render a note (or the vault) to HTML/PDF via an external renderer, still offline.
- Links & backlinks between notes (`[[wikilink]]`-style).
- Completion for `zsh` / `fish` (bash ships in v0.6.0).

## Out of scope (by design)
These aren't backlog — they're deliberately not what edda is for.

- **Anything networked.** No `gh`, no `curl`, no sync-over-the-wire, and no cloud upload baked in —
  not even in `backup`. The vault is a plain directory; point `EDDA_VAULT` at a synced/versioned dir,
  or hand a `backup` archive to `rclone`/a Drive folder/cron, and let *that* tool own the network.
- **A general YAML/markdown engine.** The frontmatter schema is small and closed on purpose; edda
  will not grow arbitrary-YAML parsing.
- **A bespoke TUI editor.** Editing delegates to `$VISUAL`/`$EDITOR`; quick capture is `add`'s job.
- **Any hard delete of a note.** There is no code path that unrecoverably removes your prose.
