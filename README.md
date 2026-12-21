# study-kb

Claude skills for one person's study of mathematics and computational biology: a study mentor, and two adapters that rewrite other people's material into the form he learns from. They read and write an Obsidian vault of topic and session notes, published at <https://claptar.github.io/knowledge-base/>.

The criterion they serve, in his words: *I can say that I understand something only when I can answer **how could I come up with this solution / problem / question / approach on my own?*** The full statement, and what it asks of a tutor, is in [the profile](plugins/study-kb/skills/study-mentor/references/profile.md#how-i-study--in-his-words).

| Skill | Takes | Gives |
| --- | --- | --- |
| `study-mentor` | a question, a proof, "what next?" | a live session — problem before definition, the route kept visible, the proof left to him — filed into the vault |
| `adapt-material` | a chapter, lecture notes, a paper | a document rewritten motivation-first, proofs turned into exercises with hints |
| `adapt-recordings` | a lecture recording or transcript | the same, with spoken maths reconstructed and every reconstruction marked |

Finding and converting sources is the companion `study-library` plugin in [knowledge-base-library](https://github.com/Claptar/knowledge-base-library).

## Install

**Once, on claude.ai** — the route to use. *Customize → Plugins → Add → Add marketplace*, enter `Claptar/study-kb`, then install `study-kb`. A plugin on the account reaches claude.ai chats, Claude Code on any machine signed in to it, and Code-tab cloud sessions, so this is the only copy to keep current.

**Claude Code alone:**

```
/plugin marketplace add Claptar/study-kb
/plugin install study-kb@claptar-study
```

**By hand:** every [release](https://github.com/Claptar/study-kb/releases) attaches one zip per skill. Upload all three — the adapters read study-mentor's `references/`.

Keep exactly one installed copy. A stale one runs old rules wherever it triggers, and every session note names the skill version that ran (`skill:`), so a stale copy shows up in the first session after it.

## Layout

```
.claude-plugin/marketplace.json        the marketplace: one plugin, study-kb
plugins/study-kb/.claude-plugin/       the plugin manifest, with the version
plugins/study-kb/skills/               the three skills
  study-mentor/references/             profile, taste, the vault's structure, access, the library
CHANGELOG.md                           one section per release
```

Changes and releases: [AGENTS.md](AGENTS.md).
