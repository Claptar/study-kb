# Reaching the knowledge base

The knowledge base is an Obsidian vault at the root of **https://github.com/Claptar/knowledge-base**,
a **private** repository; its published part is the site **https://claptar.github.io/knowledge-base/**.
Layout and note shapes are in `kb-structure.md` in this directory. It is the source of truth for
what he has studied, where he got stuck and what is next. The ways to reach it, best first:

**Claude Code on his PC.** The vault is the working directory. Read and write the notes directly
and show a summary of what changed. **Do not commit notes and do not switch branches**: Obsidian Git
commits whatever is checked out and syncs every few minutes, so the checkout stays on `main`. Work
that wants its own branch — a skill change — goes in a separate worktree. Start by filing `inbox/`.

**The Code tab** (cloud Claude Code on the repository, from the Claude app). A clone on a branch of
its own. Start by filing `inbox/`, write the session exactly as on the PC, commit to that branch, and
end by asking him to tap **Create PR** into `main` — he merges from the phone, which publishes the
site; the PC pulls it in and Obsidian Sync takes it to the phone. The clone is GitHub as the PC last
pushed it: phone edits made while the PC was off — a record pasted into `inbox/` among them — are
not in it yet. Notes this session touches should not be edited in Obsidian
meanwhile, so the pull request merges cleanly.

**Read-only, by URL.** The repository is private, so its raw files are not fetchable — read the
site instead. **`https://claptar.github.io/knowledge-base/llms.txt`** lists every published note
with its question, its status and a link to its markdown source under `/raw/`, for example
`…/knowledge-base/raw/Backlog.md`; `…/static/contentIndex.json` holds the full text of every page.
`inbox/`, `private/`, `Sessions/` and `_archive/` are not published. So his session notes are out of
reach this way, and with them every `**Derived unaided.**` entry: what he holds shows only in the
topic notes' own sections, in his words — ask before building on anything else. The archive from
before the restart is out of reach too — ask him to paste what is needed. A GitHub connector that can read the private
repository reaches all of it, but read-only. Either way the session ends with the session record
from `kb-structure.md`, and you say plainly that nothing was saved.

**Chat with neither.** Ask him to paste or upload the relevant notes. The session ends with the
session record, and he is the transport layer: say so plainly rather than pretending the write
happened, and never leave him splicing fragments by hand.

**His profile** is `profile.md` in this directory, not in the vault: it travels with the skills, so
every route above has it.
