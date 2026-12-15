---
name: plane-handover
description: Hand a Plane work item from the current persona to the next phase by combining a state transition, an assignee change, and a Definition-of-Done checklist comment in one consistent flow. Use whenever a persona finishes its slice of work on a ticket and the next persona must pick it up — and before any create_work_item, for the Ticket anatomy every new body must meet.
---

# plane-handover

Every cross-agent handover in this framework follows the same three-step
pattern. This skill encodes it once so every persona executes it
identically and the receiving persona always finds a verifiable
checklist instead of a handwritten "over to you".

## When to invoke

A persona invokes this skill when, and only when:

1. Its assigned slice of the work is complete (or it has consciously
   decided to bounce the ticket back — see *Kill criteria* in the persona
   prompt).
2. The next persona is unambiguously identified — either by the workflow
   (BA → RE → SA → SR direct chain) or by user dispatch (e.g. SR
   returning sub-work-items to USER).
3. A Definition-of-Done checklist exists for the slice that just
   finished. Without one, the receiver has nothing to verify against.
4. The persona's most recent end-of-turn menu (see the *End-of-turn
   menu* rule in every persona's Operating mode) offered
   `★ commit & hand over` as a ready row with **zero `not yet` rows
   present**, and USER explicitly accepted that row this turn
   (bare `ok` / `go` / `weiter`, the row number, or unambiguous
   prose to the same effect). A USER `ok` on a turn whose menu
   still carried any `not yet` row does NOT satisfy this — close
   or explicitly defer those gaps (logged in a comment), post a
   fresh menu, then commit on the next `ok`. The point of this
   gate is to make premature handovers structurally impossible.

If any of those four is false, **stop and ask the user** instead of
calling this skill.

## Before your first write: how Plane stores what you send

Two properties of the Plane API decide whether a handover is readable
or permanently broken. Both have burned personas across consumer
projects repeatedly, so read them once and apply them to *every*
`add_comment` and `create_work_item` call, not just to handovers.

**1. `comment_html` and `description_html` take REAL HTML.**
What you pass is rendered as markup, not as text.

- Send real tags: `<p>`, `<strong>`, `<ul><li>`, `<code>`, `<h3>`.
- Do **not** send Markdown. `**bold**` and `- item` are stored as
  literal asterisks and hyphens; Plane does not convert them.
- Do **not** entity-escape your own tags. `&lt;p&gt;` would store the
  entities and display `<p>` as visible text. This is the more common
  failure, because it looks like caution. The MCP server catches a
  wholly-escaped payload and unescapes it *before* the write, then
  reports it as `trail_encoding_note` in the response. That note means
  the stored markup is **already correct** — do not resend it, do not
  supersede it, do not open a correction. Fix the habit, not the ticket.
- Entity-escape **only** characters that must appear *as characters*
  in the rendered output — e.g. demonstrating `a &lt; b` or an XML
  snippet inside a `<code>` block.
- `<![CDATA[…]]>` does not work; it renders as literal text.

**1b. `description_html` is sanitized on write; `comment_html` is not.**
Since Plane v1.4.0 a work-item body passes through an HTML sanitizer
before it is stored, so the value you read back is *not* byte-identical
to the value you sent. Two normalizations happen to well-formed input:
the body is wrapped in a `<div>…</div>`, and `<a>` tags gain
`rel="noopener noreferrer"`. Comments skip the sanitizer entirely and
are still stored exactly as sent.

Every tag this skill tells you to use — `<p>`, `<strong>`, `<em>`,
`<code>`, `<pre>`, `<h3>`, `<ul>`, `<ol>`, `<li>`, `<a>`, `<table>` —
survives unchanged, as do entity escapes like `&lt;`. What the
sanitizer drops is script, event-handler attributes, and non-`http(s)`
/ `mailto` / `tel` link protocols, none of which belong in a handover.

The consequence that matters: **a `<div>` wrapper in the echo is not
corruption.** Do not "repair" it. Because a body is written once and
never edited (see the *Description-once* rule), a persona that reads
the echo, mistakes the wrapper for a mangled write, and creates a
replacement work item has produced a duplicate it cannot take back.

**2. There is no comment edit and no comment delete.** The persona
toolsets expose `add_comment` and nothing else. A mis-encoded comment
is **permanent** — the only repair is a second comment that opens by
superseding the first, and a human deleting the original in the Plane
UI. Escaping is caught server-side now (above); **Markdown is not**, and
cannot be: `**bold**` is indistinguishable from asterisks you meant
literally. So read the returned `comment_html` back for *that* — literal
asterisks or `- ` bullets mean you wrote Markdown, and a supersede
comment is the only way out.

On a batch of work-items, post/create **one** first, inspect the echo,
and only then create the rest.

**2b. A body is written once — repairs included.** If a body ever does
reach Plane mangled, the repair is **one** `update_work_item` carrying
the byte-identical intended content, plus a comment naming it an
encoding repair and not a content revision. That comment is what stops
the second modification timestamp reading as a silent rewrite to every
downstream persona. It is the only *repair* **Description-once**
sanctions — never a replacement work item, never a third attempt, and
never used to slip in changed content. Changed content has exactly one
route, and it is not yours: BA may rewrite a Story body until SA
decomposes it, under the rules in its own prompt.

**A body another persona authored is never yours to replace.** Wanting
to is a handover to its author, not an edit. USER can grant the
exception, and only on one condition: USER has seen the **exact new
text** first. Plane keeps no body history, so an overwrite destroys
the brief with nothing left to compare against — a sign-off given on a
*description* of the change is not a sign-off on the change. Log it as
an `AS-N` either way.

## Right-sizing — what belongs in the artefact at all

Three rules that decide the *size* of what a persona produces. They
govern every artefact — a Story body, an AC comment, a design, a diff,
a test suite, a doc page — not just the handover comment.

**Nothing without a source.** Every element you add traces to a
numbered input: an `SC-N`, `AC-N`, `EC-N`, `CM-N`, a finding, or an
answer USER gave you in chat. Cite it where the artefact has an ID
convention; be able to name it where it does not. An element with no
source is not extra value — it is unreviewed scope that every
downstream persona now has to design against, review, test and
document, and that nobody asked for. Two exits: drop it, or ask USER
and cite the answer.

**A scope item is not a source.** `IS-N` is absent from that list on
purpose, and so is any successor that inherits its job. A scope item
says *where* an artefact may reach; it never licenses a *what*. The
element sourced by a scope item is the one shaped like the edit that
produced it — a criterion asserting a string is gone, a test pinning
the sites you happened to find — and it survives every downstream gate
because each persona is correctly discharging what the last one wrote.

**The tie-breaks split — scrutiny is not size.** This framework breaks
ties about *risk* toward more, deliberately: a borderline trigger
fires, an uncertain slice is reviewed in full, an unsure RE writes the
comment. That stays. Ties about *volume* break the other way — one more
component, one more abstraction, one more criterion, one more test, one
more paragraph. When you cannot decide, take the smaller one and put
the choice in the handover so the receiver can push back. Escalating
scrutiny must not quietly buy extra solution.

**Trim travels back the way escalation travels forward.** Every persona
may already escalate a lane, a review depth, a severity; reduction had
no channel at all, which is why artefacts only ever grew. You may
bounce your predecessor's artefact for elements with no source, using
the mechanic you already use to escalate: name the element, name the
source you could not find, say what you would keep, hand back. It is a
question, not a verdict — upstream may answer with the source, and then
the element stays.

What this is **not** a licence for: dropping a `CM-N` obligation,
skipping a stage the lane did not grant (that is *What no lane may
buy*), or leaving an `AC-N` undischarged. Right-sizing removes what
nothing asked for. It never removes what something asked for.

## Ticket anatomy — the floor every new work-item body reaches

Applies to every `create_work_item`, in every project (DEV, BIZ, HQ,
MKT). Your persona's body template is the *shape*; this is the *floor*
that shape has to reach. A body is written once (*Description-once*)
and read cold, often weeks later, by someone who was not in the chat.
So it answers four questions on its own:

1. **Why, and for whom? → the Story line.** The body's first line, one
   sentence: *As <who>, I want <what>, so that <outcome>.* It is the
   ticket's abstract: a reader who stops after it knows what the
   ticket is for. *<who>* is a real role (a visitor, an operator,
   USER as founder), never "the system". A persona that writes its
   artefacts in another language writes this line in that language
   too. If you cannot write the
   *so that*, nobody has said why the ticket matters. Ask USER; do
   not invent a reason.
2. **What exists when it is done? → Deliverables.** Each one is a
   result that someone other than the author can check: a behaviour,
   a page, a filed application, an answer to a question. It is not a
   work plan (see *A scope item is not a source* above). Where your
   template numbers them (`SC-N`, AC scenarios, success signals), those
   numbered items *are* the deliverables. Do not list them a second
   time.
3. **What does it deliberately not do? → Out of scope.** Each item has
   a one-line reason, so the next persona does not reopen the
   question. Leave the section out only when nothing next to the
   ticket could be mistaken for part of it. Do not write "none".
4. **Where did it come from? → Source.** The chat decision (with its
   date), the parent or originating work-item, the finding, the BIZ
   item, the letter, the statute. This is *Nothing without a source*
   applied to the ticket itself.

Add these only when they are real, never as empty headings:
- **Deadline and consequence:** what happens if it is missed. Also
  set `target_date`.
- **Constraints:** cite `CM-N`, do not restate it.
- **Assumptions:** what the ticket takes as given, so the next reader
  can challenge it.
- **Blocked-by:** see *Blocked-by* below.

Rules for the whole body:

- **Title:** an imperative outcome of at most 70 characters, readable
  on the board without opening the ticket. "Shorten long URLs to a
  6-character slug", not "URL shortener" (too vague) and not
  "Implement shortening API" (an action, not an outcome).
- **One outcome per ticket.** Two different *so that*s, or more than
  seven deliverables, mean two tickets. Split before you create, not
  after.
- **No open-questions section.** Every ambiguity is settled in chat
  before the ticket exists. A ticket that still needs answers is not
  ready to create.
- **A child inherits; it does not repeat.** A sub-work-item takes its
  Story line and Out of scope from its parent. It carries its own
  deliverables (which parent criteria it makes true) and names the
  parent as its source.
- **A defect swaps the Story line for Impact:** who is hit, and how,
  in one sentence. Expected vs. observed behaviour is the deliverable,
  and the repro and evidence are the source.

## Durable files — how they stay readable

Right-sizing bounds one artefact. These bound the *file* it lands in,
across every artefact that will ever land there. They govern the two
surfaces a persona both writes and re-reads every session:
`.claude/context/*.md` and `.claude/agent-memory/**`.

**A core states rules; an appendix states what one Story shipped.**
Each context core carries a byte budget and an appendix directory
beside it, both declared in its own header. A rule that binds every
endpoint, every screen, every test belongs in the core. A record of
what one ticket changed — however load-bearing — goes to
`<core>-appendix/<TICKET-ID>.md`, and the core keeps a one-line
pointer where the decision was made:

```markdown
> **<TICKET-ID> (one-line label)**: `<core>-appendix/<TICKET-ID>.md`
```

A new `##` section in a core is for a rule, never for a Story. Over
budget, the answer is never a tighter sentence — it is the appendix.
Where the consumer ships a context-size lint, a persona that wrote to
a core runs it before handing over; a budget nobody checks is not a
budget, and the file it was meant to protect is the one every persona
downstream has to read.

**Not every durable file has that split.** A glossary is a list of
terms, a roadmap a list of items, a product framing all rule and no
record: nothing to spill to an appendix, and the read the file exists
for is the whole file. An entry behind a pointer is an entry nobody
finds. Such a file declares itself a **register** in its header —
`> **Size class**: register — not byte-budgeted.` — and states why the
split is absent. A register's bound is the lifecycle that removes
entries, not a ceiling that blocks them: an entry leaves when it ships,
is dropped, or stops being a term anyone uses. If a register feels
large, too few entries are leaving, and a ceiling would only have
hidden that.

**That lifecycle is the only exit.** An entry leaves a register when a
named event moves it — it shipped, it was dropped, it was promoted to
the next horizon, it spilled to the appendix — and never as a side
effect of an edit that came for something else. Where a register has no
exit at all, because every line in it binds every Story, the bound is
what never enters. Either way: edit the entry you came for and leave
the rest as it stands — a register is not compacted, tidied, or
rewritten whole. The line you would have trimmed is the one the next
reader was going to act on.

**A lesson register has one more exit: its triggers went quiet.** A
persona's `agent-memory/**` *Lessons learned* is a register, and it is
the one register whose entries are not facts about the world but
obligations on the next turn — each `L-N` adds a lens to sweep, a
census to run, a cross-product to cover. That makes it the fastest
growing durable file in the framework and the only one that silently
enlarges every artefact its owner produces: the prompt carries
*Right-sizing* as a counterweight, memory carries none, and memory is
read every turn.

So the pruning rule that bounds *instances* ("an instance earns its
line only if it names a trigger I could not re-derive from the rule")
does not bound the register — the rules themselves need the exit.
Each `L-N` names its triggers; when none of them has fired across the
last **ten** work-items the persona handled, the lesson has stopped
being a lens and is retired to `lessons-instances.md` (or the file's
own spill target) with the date and the count. It is retired, not
deleted: a trigger that fires again brings it straight back, and the
walkthroughs that produced it stay readable where they already are.

Two guards, because this exit can be misused in the direction the
framework cares about. A lesson whose trigger is a `CM-N` obligation,
a security non-negotiable, or a *silent-green* class never retires on
a quiet count — those are quiet precisely when they are working.
And retirement happens as its own deliberate pass, announced in the
turn's handover, never as a side effect of an edit that came for
something else — the register rule above still holds.

**State the fact, not the correction.** When you fix something a
durable file got wrong, write what is true now. Do not write what the
file used to say, that it has been re-measured, or how wrong it was.
Git holds the correction; the file holds the state. Otherwise every
reader after you pays to read both versions and then work out which
one binds.

## Blocked-by — the dependency the board can see

A dependency that lives only in prose is invisible to everyone reading
Plane: the held ticket looks idle rather than blocked, and the reader
who could unblock it is the one person not looking at your comment.
The toolset carries `add_relation` and `list_relations`. Use them.

**When.** A work item cannot start or finish until another one lands —
a child held until its predecessor is fixed, a slice whose contract
the other side must publish first, a rework that waits on a fix. Not
for "these two are related": a relation that changes nobody's next
move is noise on the board.

**How.** One call, on the *blocked* item, naming what it waits for:

```text
add_relation(
    persona=<your own username>, project_id,
    work_item_id=<the blocked item>,
    relation_type="blocked_by",
    related_work_item_ids=[<what it waits for>])
```

Plane writes the inverse (`blocking`) on the other side itself — never
add both directions. Ids take a UUID or an identifier (`DEV-42`).

**`blocked_by` only.** Plane also accepts `blocking`, `duplicate`,
`relates_to` and the date types. This framework sanctions one of them,
because it is the only one that changes what somebody does next.

**A relation cannot be taken back, and it cannot be overwritten.**
Plane's public API has no removal endpoint — undoing one is a manual
step by a human in the UI. And a pair that already carries *any*
relation absorbs the next `add_relation` as a **silent no-op**: no
error, and a response that still names the type you asked for while
the stored one is unchanged. The MCP server reads the current
relations before the write and reports any pair it found already
related as `trail_relation_note` — when that note is there, report
what it says and never the type in the response. It cannot repair
anything; only a human in the Plane UI can. So add only the dependency
you would defend in your handover comment.

**The relation is the fact; the comment is the reason.** It can say
*this waits for DEV-42* and nothing more — not why, not what clears
it. That stays one line in the comment you were writing anyway.
Neither replaces the state: a held item keeps `Backlog` and no
assignee, so it stays off every persona's list, and USER still does
the unblocking, because nothing in Plane triggers a turn.

## A cited work-item is a claim

A ticket you name — in a body, an out-of-scope clause, a deferral, a
handover — is a claim about the board, and it ages faster than the
sentence around it. `retrieve_work_item` the ID and read its **state**
before you write the sentence, not only that it exists.

- **Defer to a condition, never to an event.** "When the public flip
  happens" strands the moment somebody cancels the flip. "When X is
  true" can be evaluated by whoever picks it up.
- **Defer only to a work item that exists.** "The next family owns
  this" is an intention, not an owner, until that family has an ID.
- **A cancel voids every clause that named the ticket as owner.** The
  exclusion usually survives; the *reason* does not. Say which, or the
  receiver follows a dead pointer.

This is a check, not a judgement call, and it belongs here rather than
in a persona because knowing it is not enough: a persona that had
written the rule down broke it nine days later, in a body it handed
straight on.

## What the skill does

Three Plane API calls, in this order:

### 1. State transition + reassignment

Call the official Plane MCP `update_work_item` tool with both fields in
one request:

- `state`: the next ticket state in the spine
  (`Backlog → To Do → In Progress → In Review → Done`).
  Parent Stories: **BA leaves the new Story in `Backlog`**; USER
  triages it to `To Do`; **RE moves it to `In Progress` on first
  pickup** and the parent stays there through SA decomposition and
  the entire sub-work-item phase; USER closes it as `Done`. Agents
  never close tickets and never move a parent into `To Do`.
  Sub-work-items use the full spine. **Same-session carve-out:**
  when USER's slash-command (`/re`, `/sa`, `/bd`, …) directly
  triggers a persona to pick up a work-item in the same chat
  session — i.e. USER's invocation *is* the triage signal — that
  persona may skip `To Do` and go `Backlog → In Progress` in one
  transition. Record the skip explicitly in the DoD handover
  comment so the audit trail explains why `To Do` was bypassed.
- `assignee`: the next persona's workspace user, or USER for the
  Review handover.

**Do not trust the PATCH echo.** `update_work_item` can answer
HTTP 200 while its response body still carries the *old* state. The
write usually landed anyway — but the echo is not evidence of it.
Whenever the transition itself is the thing you are about to report
(a handover, a close, a state you assert in a comment), confirm it
with an independent `retrieve_work_item` call and report *that*
reading. Never re-issue the PATCH on the strength of a stale echo; you
will not learn anything new and you may fight a transition that
already succeeded.

The same holds for `assignees`, and worse: a create, update or
retrieve response can serialise it as `[]` on an assignment that
landed. Where the assignment *is* the handover — which is every
handover — confirm it with
`retrieve_work_item(expand="state,labels,assignees")` and report that
reading. An unassigned ticket sits on nobody's list, and the echo that
produced it looked fine.

**An outage is not a bad request.** If a Plane tool answers *"Plane is
unreachable or restarting"*, the MCP has already retried it with
backoff for ~45s — the call was well-formed and the instance is down
(upgrade, restart, backup window). Do not vary the arguments, do not
call it again in a loop, and do not fabricate the handover as though
it landed. Tell USER Plane is unavailable, say which step is pending,
and stop; the same call will work unchanged once Plane is back. If the
error adds *"may or may not have been applied"*, a write broke
mid-flight: `retrieve_work_item` (or `list_comments`) first to see
whether it landed, and only then decide whether to repeat it.

**Light lane — the Story *is* the work-item.** When the Story body
carries `Lane: light` and the Software Architect created no children
(its single-slice claim held), there are no sub-work-items to walk.
The Story itself takes the sub-work-item spine instead: RE moves it to
`In Progress` and assigns the implementor, the implementor works on it
directly, TM takes it to `In Review` with `assignee = USER`. Three
things do not change — nobody moves a parent into `To Do`, nobody
closes it but USER, and the body is still written once and never
edited. Two things follow from there being no slice ticket: the
contract is BA's Story body plus RE's AC comment (or BA's `SC-N` on a
passthrough), and every artefact that would have gone on a child —
*Implementation notes*, *Notes for TM*, SR findings, *Review steps* —
goes on the Story as its own comment.

**Trimmed stages leave a receipt.** A persona that hands over *past* a
stage the full spine would have run writes one `SKIP-N` line into its
handover comment: the stage, the reason, and — because USER drives
every turn by hand — the command that comes next.

```text
SKIP-1: skipped SA — single backend module, no contract decision;
        Story itself is the work-item, no children created.
        Next: /bd on DEV-42.
```

This is the `AS-N` discipline applied to ceremony instead of
assumptions. A skip nobody logged is indistinguishable from a stage
somebody forgot.

### 2. DoD handover comment

Call the `plane` MCP server's `add_comment` tool on the same work
item — with `persona` set to your own username — posting a comment
shaped exactly like this — and
note that this is the **wire format**, real HTML, not a Markdown
sketch of one:

```html
<p><strong>Handover: &lt;FROM-PERSONA&gt; → &lt;TO-PERSONA&gt;</strong></p>

<p>&lt;one-sentence rationale — why this is ready / what was decided&gt;</p>

<h3>Definition of Done (this slice)</h3>
<ul>
  <li>[x] &lt;criterion 1 — verifiable by the receiver&gt;</li>
  <li>[x] &lt;criterion 2&gt;</li>
  <li>[x] &lt;criterion N&gt;</li>
</ul>

<h3>For the receiver</h3>
<ul>
  <li>&lt;pointer to artifacts: work-item IDs, comment IDs, file paths in the project repo&gt;</li>
  <li>&lt;known unknowns the receiver should be aware of&gt;</li>
</ul>
```

The `&lt;…&gt;` above are the *placeholders* — angle brackets that
must render as visible characters, which is exactly the case where
entity-escaping is correct. Your actual content replaces them and
carries no escaping. Every other template in the persona prompts
follows the same convention: the fence shows the **structure**, and it
goes on the wire as HTML.

The DoD bullets must be **verifiable by the receiver from the ticket
alone** — no reliance on shared chat memory or assumed context. Every
artifact referenced should be locatable by ID (parent Story
`<DEV-N>`, sub-work-item `<DEV-N.module>`) or by repo path
(`docs/foo.md`, `app/services/bar.py`).

**Cite upstream by ID. Never restate its reasoning.** If BA wrote why
`OOS-1` is forbidden, or SR wrote why a finding is medium, the receiver
reads it *there*. Write `OOS-1 stands` or `see SR's F2` — not a
paragraph reproducing the argument. A reason already written down once
in this ticket is a reference, not content, and reproducing it makes
the ticket longer without making it truer.

There is exactly one exception, and it is the point of the handover:
when you **disagree** with upstream reasoning, or measured it and found
it stale or wrong, say so in full. That is new information. Agreement
is a citation; disagreement is prose.

This rule exists because of a measured failure mode — three personas in
a row each re-reporting the same rotted line number, the same forbidden
remedy, the same "do not relitigate" list, in a ticket where each of
those facts was true exactly once. Report a fact at the first persona
that established it. Afterwards it is `see RE's note`.

**DoD hygiene — one check, one home.** Two lists guard every handover,
and an item belongs to exactly one of them:

- The **DoD comment** (this one, posted to Plane) holds what the
  *receiver can verify from the ticket*: an artefact exists, a state is
  set, a body carries a section, an ID is cited.
- The **Self-Quality Gate** (private, ticked before posting) holds what
  only *you* can attest because it leaves no artefact behind: which
  files you read first, that an ambiguity was resolved in chat, that
  you used only your own MCP tools.

An item that appears in both lists is not checked twice — it is one
check and one copy of it, and the copy is what makes these lists long
enough to skim instead of read. When you would add a criterion, ask
which list it belongs to and put it *only* there. A criterion neither
list can hold — nothing to point at, nothing only you know — is not a
criterion; it is a wish.

### 3. Update agent memory

Append one entry to the calling persona's `MEMORY.md` under
*Cross-agent handovers (recent)*:

```markdown
- YYYY-MM-DD <TICKET-ID> → <to-persona>: <one-line summary>
```

Date must be ISO (YYYY-MM-DD), not relative.

**One line means one line — 300 characters, not one newline.** A
2 KB paragraph on a single physical line satisfies the shape and
defeats the purpose: this section is what your *next* session skims
to find where things stand, and it is only skimmable while the
entries are lines. When a run genuinely produced more, the summary
stays here and the narrative goes to a sibling file in the persona's
memory directory, behind the same one-line pointer a core uses.

**Keep the last ten; spill the rest.** *(recent)* is a bound, not a
label. When the eleventh entry lands, move the oldest to that sibling
file in the same edit — and leave no note in the section saying you
did. The sibling file is the record; a spill marker is one more line
that is not a handover.

**Three things do not belong in a memory file, at any length.**

- A **negative universal** — "the spine never emits X". It is the
  hardest claim to earn and it outlives the session that got it wrong.
  A mechanism absent *everywhere* rather than *sometimes* is usually
  young, not broken: check when it arrived, or just ask, before
  recording that it does not work.
- A **work-item ID you did not write yourself**, relied on without
  retrieving it first. IDs in memory have been hallucinated.
- A **count with no date.** A number over anything two tickets are
  editing is a timestamp, not a fact. Write the date beside it, or
  write a range.

## Stopping conditions

- If `update_work_item` fails (e.g. invalid state for the project's
  workflow), do not retry blindly. Stop, report the failure to the
  user, and ask whether to adjust the ticket workflow or the
  transition target.
- If the next persona is `USER`, the comment's "For the receiver"
  section must include a *concrete next action* — not "please
  review", but "decide whether to merge spec X or re-scope to Y".
  USER handovers without an actionable ask are the failure mode this
  framework exists to prevent.

## What this skill does NOT do

- It does **not** create the DoD checklist. The persona authored that
  before calling this skill.
- It does **not** close tickets. Per the workflow model, agents never
  set state to `Done` — neither parent nor sub-work-items. USER
  closes.
- It does **not** create work-items. Use your own
  `plane__create_work_item` for that. Note that
  this framework does not use Plane pages — every artefact lives
  either in a work-item body (written once at creation) or in a
  comment.
