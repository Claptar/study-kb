# AGENTS.md

Instructions for any coding agent changing this repository. `CLAUDE.md` imports this file.

## What this is

The `study-kb` plugin: three skills that teach one person and file what happens into his Obsidian vault, [`Claptar/knowledge-base`](https://github.com/Claptar/knowledge-base) (private; its notes are published at <https://claptar.github.io/knowledge-base/>). The vault's own `AGENTS.md` holds the rules for writing notes; the skills carry the rules they need themselves, because an installed plugin loads neither repository's instruction files.

**Why it exists** is in his own words in `plugins/study-kb/skills/study-mentor/references/profile.md` § *How I study* — the criterion (*how could I have come up with this?*) and his four goals. Read it before changing a skill. The short version: the problem before the definition, the route kept visible, the decisive move left to him, connections recorded rather than coverage, and nothing that feels like assessment.

## Plan first, and disagree when there is something to disagree about

Present the plan for anything beyond a one-file edit and wait for agreement; interview him where the approach is unclear. If a request seems wrong, say so once, with the reason and the alternative, then do it his way. A change to a skill is a change to how he is taught, so it gets the same test as a note in the vault: **whose is it, which question or topic does it serve, does it make something easier to find or just add something, and would he be better off in six months?**

## The skills

- **`study-mentor`** — a live session. Ask which mode he wants, start from the problem rather than the definition, hold back the proof, close by asking *how could you have come up with this?*
- **`adapt-material`** — a written source in, a document out. **It owns the shape of an adapted document**, and the others defer to it rather than restating it. Its § Step 6 licence table is the only copy.
- **`adapt-recordings`** — a lecture recording in, a document out. Owns only what is specific to speech; hands the document shape to `adapt-material`.

Route by the shape of the output: a conversation is `study-mentor`, a file is one of the adapters.

- **No hardcoded install paths.** A skill refers to its own files as `references/<file>.md` and to a sibling's as `../<skill>/references/<file>.md`, so the same text works from any install.
- **The profile says who he is, never what he holds.** What he holds is the vault's topic notes (`status: solid`, `**Derived unaided.**`). An earlier profile listed books he had not studied, and adaptations cut material because of it. Add to the profile only what he states himself.
- **Frontmatter** must parse as YAML, with `name` equal to the skill's folder and a `description` of at most 1024 characters. The Check workflow enforces it; claude.ai refuses a skill that fails it.

## Versions and releases

Work on a branch and merge through a pull request. A change to a skill sets a new version in the same change: the version in `plugins/study-kb/.claude-plugin/plugin.json` **and** the `**Version:**` line of `study-mentor/SKILL.md` (the release job refuses a mismatch, because that line is how a session names the copy it ran on), and a `CHANGELOG.md` section with that version and the date. Accumulate entries under `## Unreleased` as you go.

**A version is the release date, `YY-DDD`**: two-digit year and zero-padded day of the year, so 2026-10-07 is `26-280`. A second release the same day is `YY-DDD.1`, a third `YY-DDD.2`:

```bash
date +%y-%j                       # today's version
git tag -l "$(date +%y-%j)*"      # anything listed: take the next .N instead
```

The number says *when*, not *how much*. A change that makes existing notes or installs wrong starts its `CHANGELOG` entry with **Breaking.**

`.github/workflows/release.yml` runs when a push to `main` touches the plugin or the changelog. If the version has no tag yet, it checks the version is a real date and matches study-mentor's `Version:` line, tags the commit, and publishes a GitHub release whose notes are that version's `CHANGELOG` section, with one zip per skill attached.

## Conventions

- Maths in LaTeX, `$…$` and `$$…$$`; never `\(…\)` or `\[…\]`.
- Dates absolute (`2026-12-21`).
- Commit messages say what changed for him, not "update skills".
