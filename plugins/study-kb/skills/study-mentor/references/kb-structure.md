# Knowledge base structure

An **Obsidian vault** at the root of a private git repository, edited on his PC and phone (Obsidian
Sync between them, Obsidian Git from the PC to GitHub) and published as a site. Plain markdown with `[[wikilinks]]`: every note should make sense to
a human reading it directly — it is his notes, not a machine log.

## Before creating anything here

**This is a route through ideas — not a library, a reference or a course.**
Completeness is not a goal; it is the failure mode. A knowledge base 40% complete and densely
cross-linked is worth more than one 95% complete and flat, because the missing 55% is in the
textbooks and the connections are nowhere else.

Four questions, and they apply to a refactor or a convention as much as to a note:

1. **Whose is it?** Someone else's text is not a knowledge base entry. Cite it, or adapt it.
2. **Which question or topic does it serve?** Name it. "For completeness" is not an answer.
3. **Does it make something easier to find, or just add something to find?**
4. **Would a human reading it in six months be better off?**

If a proposal fails these, say so rather than building it. The failure mode of a knowledge base is
silent: a bad structure still renders, and only stops paying six months later when nothing can be
found in it. The four recurring pulls to resist are **accumulate**, **restate**, **seed unmarked**
and **systematise** — each is expanded, with examples, in the repository's `AGENTS.md`.

The guard against the first: **a page becomes his through his words in it**, so pages follow sessions (§ *Drafts*, below).

## Layout

The vault is the repository root; paths named bare in these skills (`Backlog.md`, `Knowledge base/`)
are relative to it.

```
index.md            the home page, for people: what this is, his background, the subjects
Backlog.md          **Next**, then a heading per subject: questions and topics with no note yet
Reference/          for readers: what each kind of note is, the statuses, the markers
Knowledge base/     topic notes, a folder per subject with an index.md as its page
Sessions/           one note per session, "YYYY-MM-DD Topic": his private record (unpublished)
Resources/          one note per book, course or paper: verdict, licence, access
Plans/              learning plans — designed in advance, never evidence
Discussions/        questions with no settled answer: the positions, and where he stands, dated
Adapted/            someone else's material rewritten, where the licence allows publishing
inbox/              not yet filed: phone captures, pasted session records      (unpublished)
private/            synced, never published; private/adapted/ among it          (unpublished)
templates/          Topic, Session, Resource, Plan, Adapted, Discussion         (unpublished)
attachments/        images
_archive/           the knowledge base before the restart, verbatim             (unpublished)
.claude/skills/     write-topic, the vault's own skill for topic notes          (unpublished)
```

`Adapted/` is created when first needed. The site publishes everything except the folders marked
unpublished; a note is kept off it by its folder, never by a property.

A folder that shows on the site starts with a capital letter; one that never publishes stays lower case — `Sessions/` is the one exception, capitalised and unpublished. Write the paths exactly as above: a cloud session runs on Linux, where `sessions/` would be a second folder beside `Sessions/`.

**Someone else's material is not stored — here or anywhere.** A source is read from where its author published it, or from a file he hands over in the session, and never downloaded into the vault or converted. Its note in `Resources/` keeps the link, the licence and his verdict.

### The archive

**The vault restarted from scratch on 2026-12-21.** `_archive/` holds the knowledge base as it was
before: `topics/`, `practice/`, `log.md`, `path.md`, `notes/`, `resources/`, `adapted/`. It is
**material, not record**: nothing in it counts as something he holds now. Read it only for a thread
he brings in from it. A session that picks up an archived thread writes the new topic note from the
session, links the archived file, and leaves the archive untouched — never carry pieces over in
bulk. Link into it by full path, `[[_archive/topics/shear|shears]]`, so a new note with a similar
name can never capture the link.

## Conventions

- **The file name is the title**: sentence case, readable, unique across the vault —
  `Linear spaces.md`, `Where the determinant comes from.md`. No `# ^ [ ] | : \ / ? * " < >` in a
  name. **No title heading in the body.** Never rename by changing case alone.
- **Wikilinks** inside the vault: `[[Note]]`, `[[Note#Heading]]`, `[[Note|shown text]]`; in a table,
  `[[Note\|text]]`. Markdown links are for the web. **A link to a note that does not exist yet is
  fine** — it is the frontier, a concept named but not yet worked. Never create an empty note to
  satisfy it.
- **Renaming from a shell** breaks links that Obsidian would have rewritten: grep for the old name
  and fix every link in the same change.
- **A subject is a folder** under `Knowledge base/`: `Linear algebra`, `Algebra`, `Probability theory`, `Statistics`, `Bioinformatics`, `Algorithms`. Stochastic processes sit under `Probability theory` until they grow enough to need their own. Each subject folder holds an `index.md` with only its title: the subject's page on the site, which lists its topics, and what the home page links to. Never put topic content in it. A new subject is made only with him, and gets its folder, its `index.md`, a heading in `Backlog.md` and a line on the home page together. A topic note sits in exactly one subject folder. Where a note cannot sit in its subject's folder — a backlog entry, an adapted note — the subject is a tag: the folder's name in lower case with hyphens, `#linear-algebra`, `#probability-theory`. A tag on a topic note names a category that crosses folders (`algebra`), never the subject in place of the folder.
- **Properties are few**: `type`, `status` on topics, `up` for a child topic, `created`, `tags` where a category applies, plus each template's own. Do not add one for a case that has not arisen.
- New prose is **one paragraph per line**: the vault is edited on a phone. Maths in `$…$` and
  `$$…$$`, never `\(…\)` or `\[…\]`. Dates absolute (`2026-12-22`).
- **Start every new note from its template** in `templates/`; the `%% … %%` comments in a template
  say what each section is for, and are deleted as the section is filled.

## The notes

### His profile is not in the vault

The vault and its site are for people. Who he is and how he studies is `references/profile.md` in
these skills; **what he holds is the record** — topic notes marked `status: solid`, and the
`**Derived unaided.**` entries in the session notes — and nowhere else. Never keep a second list of it. A change to the profile itself (a new
direction, a correction) is a change to the skills' repository: propose it, never edit an installed
copy.

### Questions live in the notes

There is no question index. A question lives where it belongs: the question that forces a topic
opens its note; an open one within a topic goes in its *Still loose*, and one whose answer is known
becomes an exercise; a suspected link to another topic goes in *Connections to check*; one with **no
settled answer** — more than one defensible answer, from him or the field — gets a note in
`Discussions/` (below). **Never
attach a question to the nearest topic note for convenience**: a wrong attachment implies a
connection nobody checked.

### Backlog.md

At its top, **Next**: one or two steps the next session can start from cold, each posed as a forward
question with no answer, equation or premise he could derive himself. Below it, a heading per
subject, named as its folder, holding the questions and topics that have **no note yet**: one line
each, in his words where he gave them, ending with the subject's tag (`#linear-algebra`) so a tag
search finds it. One that fits no subject yet goes under *Other*. An entry leaves the backlog when
a session gives it a topic note.

### index.md

The home page, written for people: what this is, the criterion, his background, and the way in —
the topics by subject, the backlog, the reference. It changes rarely, and never as part of filing a
session.

### Reference/

For readers: what a topic note, a session note, a plan and a discussion are, what each status means, and what the
markers say. It restates the conventions for people, so it changes when a convention
does, and never as part of filing a session.

### Knowledge base/<subject>/ — `templates/Topic.md`

A topic note is his route through one topic, written so that someone arriving cold from a link can follow it — and so that he can, six months later. **Its shape belongs to the vault's own skill, `write-topic`** (`.claude/skills/write-topic/SKILL.md` in the vault), which Claude Code loads on the PC and in the Code tab: the reader, the sections, tables for definitions, examples, exercises, tags, pictures, and how several pages are written at once. Write or revise a topic note with it, never from this file. A claude.ai chat writes no topic note; its session record is filed later, where `write-topic` is loaded.

What every session needs to know without opening it:

- **The sections.** The question that forces it, in a `> [!question]` callout; **Route**, one step per question, in the order that makes each necessary; **Built from** and **Where else this shows up**, connections *he* has made — the outbound half, to physics, optimisation, machine learning or biology, is the one usually skipped; **Connections to check**, proposed and not yet his; **How I could have come up with this**, his answer in his words; **Exercises**, `### E1 Short title`; **Still loose**, open questions about the subject.
- **It states what the route needs** — a definition, in a table — and never reproduces a source's exposition or a proof he has not asked for. It goes beyond any book, and does not keep naming one.
- **His sessions are private.** A topic note never links a session note and never reports his progress: no markers, no attempt status, nothing about what he took on trust. Those stay in the session note.
- **What is his in it** is *Built from*, *Where else this shows up* and *How I could have come up with this*, in his words. `status: solid` is earned by the last of these and nothing else. `status`: `draft | open | resting | solid`.
- **Drafts.** A page seeded from research, the archive or his older notes is written only when he asks for that page: `status: draft`, `> [!warning] Draft — seeded from <what>, <date>. Not yet mine.` at the very top, and nothing in his name. It leaves `draft` when a session has worked through it with him: it becomes `open`, and his words from that session go into its own sections, with his OK. Never promote a draft by editing its status.
- **Splitting.** When a step of the route grows its own question, it becomes a child note with `up: "[[Parent]]"`, in the parent's folder, and the parent becomes a hub; `write-topic` says how, and proposes a split to him rather than making one.

### Sessions/ — `templates/Session.md`

One note per session, named `YYYY-MM-DD Topic`, holding the whole session record. It is **private**:
kept in the vault, off the site, and linked from no topic note. Its `topics:` property links every
topic note it touched. `mode:` is `socratic`, `motivate-then-prove`, `guided` or `review`. `skill:`
names the skill and version that ran (`study-mentor 26-358`), which is how a stale installed copy
gets noticed.

**Attempts** sit under headings matching the topic's exercises (`### E1`), each with: how far he
worked unaided; where he asked for a hint (which rung) and what unstuck him — anything supplied
without his asking is marked *unasked*, a session failure rather than his; the outcome; and what it
revealed — the underlying gap, *or* the capability, when what it revealed is that he could do it.

**An attempt record, not a mistake log.** The blocker for his independence is performance pressure
rather than competence, so the unaided fields are the point, not decoration. Give
`**Derived unaided.**` a unit — "unaided from the joint PMF on, once a mean was shown not to fix a
distribution" — and never put it on a problem that needed help without saying where. A right answer
by an unconvincing route is a gap, not a success. It is a record to look things up in, never a
count read back to him.

**The markers live here, and only here.** Each is bold, greppable, and about one specific result:

- `**Derived unaided.**` — he worked it out without help. It names its unit: how far, and what help
  came before it.
- `**Not yet derived.**` — supplied in this session and taken on trust (the *Given* section).
- `**Unverified.**` — a claim written from memory or inferred, not checked against its source. It is
  about the claim, not about him.

A session note is a dated record and is not revised later: when a later session derives what an
earlier one took on trust, the later note says so, and the earlier marker stays as it was. Never
delete a marker.

**Teaching — keep / change** records what helped and what got in the way, in his words, so session
craft can be judged from the record — and so that it changes: filing carries each item on (step 6
below).

### Plans/ — `templates/Plan.md`

Written *before* the work: a concept dependency map from what he holds to a named destination,
each node carrying the question that would force the concept. It inverts every other rule here:

- **No `status`, no markers, nothing that reads as evidence.** Planned is not held.
- **A node is not a note.** Completing one creates nothing; a session does, and most nodes never get
  a note.
- **Its questions are proposed, not asked.** They stay out of topic notes and the backlog until he
  holds one without re-reading the node.
- **Keep plans few** — a new plan needs a new destination; anything else is a layer in an existing
  one. The plan from before the restart is `_archive/path.md`, material like the rest.
- **Delete nodes that turn out wrong**, and say so in the session note. That is the plan working.

### Discussions/ — `templates/Discussion.md`

One note per question he is troubled by that has **no settled answer**: not from him, and sometimes not from anyone. It is not a gap in what he knows — that is a topic note's *Still loose*, or `Backlog.md` — but a question on which more than one answer can be defended, such as which construction of a linear space he holds. When it is unclear which kind a question is, ask him; never guess. Named by the question, in sentence case: `Where linear structure comes from.md`.

- **The sections.** The question in his words, in a `> [!question]` callout, and a line or two linking the topics it comes from; **Why it bothers me** — what raised it and what depends on the answer; **Positions**, one `###` subsection each — what it says, what pulls toward it, the examples that support or break it, and **who holds it**: him, a book, a field, or an AI assistant, said plainly; **What would settle it** — an argument, an example, a source, a later topic, or "nothing yet"; **Where I stand**.
- **Where I stand holds only his words**: dated entries, newest last, verbatim and with his OK. Never edited afterwards: a change of mind is a new entry, and so is a settlement — the last entry says it is settled and how, and the note stays, because the route to the answer is the part worth keeping.
- **Set out the positions fairly, and never take one for him.** A position an agent proposed is labelled as an agent's; a position is his only if he stated it. Nothing in the note tells him where he stands.
- **Properties**: `type: discussion`, `created`. **No `status`, no markers, never evidence** — a stance is not a result, and taking one is not holding the topic.
- **Linked from the topic notes it comes from**, in their *Still loose*, so a reader of the topic finds the open argument. A discussion never links a session note.

### Resources/ — `templates/Resource.md`

One note per book, course or paper, named by its title. Every entry carries a **verdict** —
including what is wrong with the source — because that judgement is the expensive part and the
reason not to search the same ground twice. Its `aliases:` holds a short slug for the source
(`ocw-6041sc`), so `[[ocw-6041sc]]` reaches it.

- **`url`** — where the source lives. A skill reads it from there; nothing is copied into the vault.
- **`access`** — `fetchable` / `local` / `private-host` / `unreadable`: whether an agent can actually
  open it. An out-of-reach source is reported as such, **never** reconstructed from memory.
- **`licence`** — decides where an adaptation may live. The table is in
  `../adapt-material/SKILL.md` § Step 6, and it is the only copy.

The catalogue from before the restart is `_archive/resources/<subject>.md`, entries by slug. Its
verdicts are reusable: when a source is recommended, adapted or worked from, give it a note here,
carrying the old verdict over if one exists — never in bulk.

### Adapted/ and private/adapted/ — `templates/Adapted.md`

Someone else's material — a chapter, lecture notes, a paper — rewritten motivation-first, produced by
`adapt-material`, which owns the shape and decides the folder from the licence.

### What counts as his

| | Holds | Earned by |
| --- | --- | --- |
| `Knowledge base/` | each topic as his route, written for a reader, with his own connections and answer in its sections | a session; `status: solid` needs *How I could have come up with this* in his words |
| `Sessions/` | the **record** of what he did: attempts, what he derived unaided, what was given | a session |
| `Discussions/` | questions with **no settled answer**; only *Where I stand* is his | his words, dated — a stance, never evidence |
| `Adapted/` | **someone else's material**, rewritten motivation-first | a source going through `adapt-material` |

**An explanation is not evidence of understanding.** A clean one can be produced without his deriving anything, and the body of a topic note is usually written with an agent's help. What he holds is what his own sections and his session notes show.

## Where a session is written down

| Where | At the start | At the end |
| --- | --- | --- |
| **Claude Code on his PC** | file `inbox/` | write the notes into the vault directly. Do not commit: Obsidian Git syncs. Show a summary of what changed |
| **The Code tab** (cloud Claude Code on the repository) | file `inbox/` | the same filing, committed to the session's branch; end by asking him to tap **Create PR** into `main` |
| **Anything else** — a claude.ai chat, a read-only connector, pasted files | — | the **session record** below, and say plainly that nothing was saved |

### The session record

The fallback route's whole write-back, and the shape of every session note. It is a complete
session note: he copies it into a new note on his phone, it lands in `inbox/`, and the next session
with write access files it. Give it as **one fenced code block** (four backticks, `markdown`) so it
copies raw, and name the note above the block: `2026-12-22 Linear spaces`. Never end a session with
"paste the files next time".

````markdown
---
type: session
date: YYYY-MM-DD
topics: ["[[Topic]]"]
mode: socratic | motivate-then-prove | guided | review
skill: study-mentor <version>
where: claude-ai
---
**Question:** the one question, in his words where he gave them

**Map, as it stood:** the steps, each as a question, marked where reached

**Resume at:** the next step as a forward question — no answer, and no premise he could derive

## Attempts

### E1
Worked unaided up to … · hint: rung, asked or unasked · outcome · what it revealed

## Derived unaided

Each result with its unit — how far, and what help came before it.

## Given

Each result that was supplied, and whether he asked for it — marked **Not yet derived.**

## Traps

What each slip or failed intuition revealed, and where the intuition is right.

## My words

What clicked, verbatim.

## Loop

**How I could have come up with this:** his answer, or open

**Where else this shows up:** his answer, or open

## Teaching — keep / change

## New questions

For a topic note's *Still loose*, or under its subject in `Backlog.md` if no topic note exists yet — in his words.

## Discussions

Only if the session raised or moved a question with no settled answer; otherwise leave the heading out. One `###` per question, named as its note in `Discussions/` (new or existing): the question in his words, any new position and who holds it, what would settle it if that came up, and **Where I stand**, dated, verbatim — only what he said and agreed to record.
````

### Filing

At the end of a session with write access, and for every session record found in `inbox/`:

1. The session note goes to `Sessions/YYYY-MM-DD Topic.md`, its `topics:` property linking every
   topic it touched.
2. **Resume at** becomes **Next** in `Backlog.md`.
3. In each topic note, with `write-topic`: a new question that forces the topic becomes the opening
   callout; **Map** updates the **Route**; **My words** and **Loop** go to *How I could have come up
   with this* and *Where else this shows up* — his words, unimproved, and only those he has agreed
   answer the question; proposed connections go to *Connections to check*; each **Trap** goes into
   the step it belongs to, written for a reader as a tempting argument that does not work, and why.
   **Given**, the attempts and the markers stay in the session note, and nothing in the topic note
   links to it. A draft the session worked through with him leaves `draft`.
4. **New questions** go to the topic note they belong to — *Still loose* if the answer is unknown, an
   exercise if it is known — or under their subject in `Backlog.md` if none exists yet; a backlog
   entry that this session gave a note leaves the backlog. Each entry under **Discussions** goes to
   its note in `Discussions/`, made from the template if it is new: positions added under
   *Positions*, his stance appended to *Where I stand* as a new dated entry, earlier entries left
   as they are; each topic note it comes from links it from *Still loose*.
5. A topic touched for the first time gets its note now, in its subject's folder, with
   `write-topic` — harvested from the session, never designed ahead of one.
6. **Teaching — keep / change**: an item about how a topic note is written goes, in his words, to
   `write-topic`'s *Feedback log*, with the rule it changes; an item about how he is taught is
   proposed to him as a change to these skills — his words on exposition belong in `taste.md`
   § *What he has said outright*. Feedback left in a session note and nowhere else changes nothing.

A capture in `inbox/` that is not a session record — a thought, a question, a photo — is filed where
it belongs if that is obvious (a question to its topic note or the backlog, an unsettled one to its discussion, a connection to its topic's *Connections to
check*), and otherwise left in `inbox/` and raised with him. Never guess a topic for it.

## Update rules

- Update at natural stopping points and at the end of a session, not continuously — interrupting a
  derivation to write notes breaks the thing the session is for.
- **Routes, not summaries.** A topic note states what its route needs and never reproduces a
  source's exposition or a proof he has not asked for; a session note records what happened, not a
  summary of the material.
- Preserve his phrasing for insights. The value is in how *he* formulated it.
- Never mark a topic solid to tidy the record. An honest open thread is worth more than a clean
  status.
- Mark what is not yet his — `**Not yet derived.**` for a result taken on trust, `**Unverified.**`
  for a claim inferred rather than checked — and what is: `**Derived unaided.**`. Markers go in the
  session note, never in a topic note, and are never deleted.
