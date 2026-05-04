---
marp: true
theme: default
paginate: true
header: "Ruby Nepal · Parallel Rails"
footer: "@jonathanclarke"
style: |
  section {
    font-family: 'Inter', sans-serif;
    font-size: 26px;
    padding: 50px 70px;
  }
  h1 { font-size: 1.8em; }
  h2 { font-size: 1.3em; margin-bottom: 0.4em; }
  code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.78em;
  }
  pre {
    font-size: 0.72em;
    line-height: 1.35;
    padding: 0.6em 0.8em;
    margin: 0.5em 0;
    border-radius: 6px;
    overflow: auto;
  }
  pre code { font-size: 1em; }
  li { margin: 0.15em 0; }
  p  { margin: 0.4em 0; }
  table { font-size: 0.9em; }
  .small { font-size: 0.75em; }
  .muted { color: #888; }
  /* Use `<!-- _class: tight -->` on slides that still feel cramped */
  section.tight pre { font-size: 0.62em; }
  section.tight { font-size: 22px; }
---

# Parallel Rails
## Worktrees, OpenSpec, Beads, and AI Agents

Jonathan Clarke · Ruby Nepal

<!--
Hook: I'm going to show you how one developer can have 3+ features in flight at once:
all runnable, all tested, all shippable. No context-switching tax. No "let me just stash this".
By the end you'll have a concrete recipe you can steal on Monday.
-->

---

## About me

**Jonathan Clarke**

You may know me from:

- Director of Engineering @ **Houzz.com**
- Founder / CTO @ **conx.co**
- Founder of **Vayu Technology**

<span class="small muted">
github.com/jonathanclarke · mastodon.ie/@jonathanclarke
</span>

<!--
Keep this short: 30 seconds max. The audience is here for the content, not the CV.
-->

---

## What this looks like

![w:1100](images/three-worktrees.png)

Three features. Three ports. Same laptop. Same Postgres.

<!--
Screenshot in images/three-worktrees.png should show three browser tabs side-by-side on :3042,
:3015, :3033 each running a different feature of the app.
-->

---

## The problem

Traditional Rails workflow:

```
git checkout feature-a
  → work
  → context switch needed
git stash
git checkout feature-b
  → lost mental model
  → DB is in the wrong state
  → which migration was I on?
```

**Branch switching is a tax on flow.**

<!--
Every Rails dev has felt this. For solo work it's annoying. For AI agents it's fatal:
they can't hold mental state across switches at all.
-->

---

# Part 1: Worktrees

<span class="muted">Parallel workspaces for parallel work</span>

---

## What if branches were... places?

Not states your working directory moves between.

Actual directories. Actual running apps. In parallel.

```
workspace/vayu/
  neo/                  ← main (never work here)
  neo-42-feat/          ← issue #42: avatars
  neo-15-fix/           ← issue #15: login bug
  neo-33-refactor/      ← issue #33: billing
```

---

## One vocabulary, three places

[**Conventional Commits**](https://www.conventionalcommits.org): a small set of types:
`feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`, `style`, `revert`

```
commit:   feat(avatars): add upload endpoint
branch:   42-feat/add-avatars
worktree: neo-42-feat/
```

Same type in all three. One branch = one type = one scope of change.

<!--
You're not inventing a new taxonomy for branches or worktrees: you're reusing the
Conventional Commits vocabulary everywhere. Bonus: CHANGELOG + semver tooling all
hang off the same types.
-->

---

## Why it matters for this workflow

- **Cohesion**: a `-feat` branch contains feature commits, not mixed changes
- **Scanability**: `ls ~/workspace/vayu/` tells you what's in flight *and what kind of work it is*
- **Tool-friendly**: `bin/dev` parses the dir name; so can your CI, changelog, semver tools
- **Review signal**: a `feat` PR invites different scrutiny than a `fix` PR

The naming isn't bureaucracy. It's metadata the tooling reads.

---

## Git worktrees

One git repo. Many checked-out working directories.

```bash
cd ~/workspace/vayu/neo
git worktree add ../neo-42-feat main -b 42-feat/add-avatars
```

You get:
- A new directory with its own checkout
- A new branch tracking `main`
- **Shared** `.git`: no duplicated history, no extra disk

<!--
Worktrees have been in git since 2015. Almost nobody uses them. They're the single
highest-leverage git feature most devs don't know about.
-->

---

## The Rails-specific problem

Worktrees alone aren't enough for a Rails app.

Two worktrees, one Postgres:
- Worktree A runs migration #42
- Worktree B's tests now see schema from a feature that isn't in its branch
- 💥

Same for dev servers: both try to bind `:3000`.

---

## Solution: isolate by worktree

**Database isolation**: each worktree gets its own dev **and** test DBs:

```
neo_development              ← main dev
neo_test                     ← main test

neo_development_wt_42_feat   ← worktree dev
neo_test_wt_42_feat          ← worktree test
```

Run specs in one worktree while another is mid-migration. No collisions.

**Port isolation**: `3000 + issue#`. Deterministic, memorable, collision-proof.

<!--
The convention "neo-<issue>-<type>" encodes everything: which branch, which DB,
which port. Your tooling reads the directory name and does the right thing.
-->

---

<!-- _class: tight -->

## `config/database.yml` reads the dir name

```erb
<% suffix = begin
     dir = File.basename(File.expand_path("..", __dir__))
     dir == "neo" ? "" : "_wt_" + dir.delete_prefix("neo-").downcase
   end %>

development:
  database: neo_development<%= suffix %>

test:
  database: neo_test<%= suffix %>
```

One ERB block. No new gem. Rails reads `database.yml` fresh on boot.

---

<!-- _class: tight -->

## `bin/dev` derives the port

Main (`neo/`) → `:3000`. Worktree (`neo-42-feat`) → `:3042`.

```sh
DIR=$(basename "$(pwd)")
ISSUE=$(echo "$DIR" | sed -n 's/^neo-\([0-9]*\).*/\1/p')
export PORT=$((3000 + ${ISSUE:-0}))

exec foreman start -f Procfile.dev "$@"
```

Every process that respects `$PORT` (Puma, Vite, Lookbook) inherits it.
One env var drives the whole worktree.

---

## Creating a worktree

```bash
# From main checkout
git worktree add ../neo-99-feat main -b 99-feat/cool-thing

cd ../neo-99-feat
bundle install         # only if Gemfile changed
bin/rails db:prepare   # creates worktree-specific DBs
bin/dev                # starts on :3099
```

Done. New feature, fully isolated, 30 seconds.

---

# Part 2: OpenSpec

<span class="muted">Specs before code</span>

---

## Now I have the space. What do I build?

Parallel workspaces are a force multiplier.
But only if each one has a **clear contract** for what goes in it.

Freeform prompts to an agent produce freeform code.

**We need specs first.**

---

## Specs before code: OpenSpec

Three commands. One contract between human and agent.

```
/opsx:explore  →  think through the problem, shape the change
/opsx:propose  →  write proposal.md, design.md, tasks.md
/opsx:apply    →  implement the tasks, one by one
```

Real example from the Neo repo: **email-change-confirmation-ui**

<!--
The spec is the contract. Agent and human both read the same spec.
No "the AI misunderstood" — misunderstandings surface at proposal review,
not after an hour of wrong code.
-->

---

## 1. Explore

> *"Users change their email and nothing visible happens: Devise silently stores `unconfirmed_email` and sends a link, but the profile page gives no feedback."*

Explore is a **thinking partner**, not a code writer.

- What's the actual problem?
- What does Devise already do for free?
- What's in scope vs. out of scope?
- What are the edge cases? (pending change + re-change? cancel?)

Output: a shared understanding. **No files written.**

<!--
This is the step most AI workflows skip. Jumping straight to "write code" means
misunderstandings compound. Explore surfaces them while they're still cheap.
-->

---

## 2. Propose

`/opsx:propose` writes three files under `openspec/changes/<name>/`:

```
openspec/changes/email-change-confirmation-ui/
├── proposal.md   ← why + what changes + impact
├── design.md     ← how (decisions, alternatives considered)
└── tasks.md      ← concrete implementation checklist
```

Human reviews, edits, accepts. **No code yet.**

---

<!-- _class: tight -->

## Proposal excerpt

```markdown
## Why
Devise silently stores `unconfirmed_email`: the profile
page gives no feedback that confirmation is pending.

## What Changes
- Pending-verification banner on profile page
- "Resend" button to re-send confirmation
- "Cancel change" button to clear pending email

## Impact
- Views:  accounts/profiles/show.html.haml
- Ctrl:   Accounts::ProfilesController
- Routes: DELETE /account/profile/email
- Tests:  request specs for resend, cancel, flash
```

<!--
Every file that will change is named up front. The human can catch "wait, that should
live in a service, not the controller" *before* an hour of code is written.
-->

---

<!-- _class: tight -->

## 3. Apply

`/opsx:apply` turns the task list into beads and implements them.

```markdown
## 1. Route and Controller
- [x] 1.1 Add DELETE /account/profile/email route
- [x] 1.2 Add cancel_email_change action
- [x] 1.3 Differentiate email-change flash from generic

## 2. Profile View
- [x] 2.1 Pending email banner (pending_reconfirmation?)
- [x] 2.2 Resend button (POST /users/confirmation)
- [x] 2.3 Cancel change button

## 3. Tests
- [x] 3.1–3.6 Request specs for each behaviour
```

Each checkbox → a bead → a commit.

<!--
This is where the agent is actually writing code, but always against a named task
from an accepted spec. The human reviews commits, not free-form AI output.
-->

---

# Part 3: Beads

<span class="muted">A queryable task graph</span>

---

## From tasks.md to a graph

`/opsx:apply` creates a **Bead** for each checkbox in `tasks.md`.

A flat checklist becomes a dependency graph:

```
bd-42    Feature: email change confirmation UI
├── bd-42.1  Route + controller action   (no deps)
├── bd-42.2  Profile view banner         (depends on 42.1)
└── bd-42.3  Request specs               (depends on 42.2)
```

Order is enforced. Parallel work is discoverable.

---

## So what is Beads?

A **local-first issue tracker** with a dependency graph.

- Single binary (`bd`), no server to run
- Backed by **SQLite** for fast local queries
- Round-trips losslessly to **JSONL**, which you commit to git
- Built for the command line (and for AI agents)

Think: *GitHub Issues, but on disk, with proper dependencies.*

github.com/gastownhall/beads

<!--
The SQLite DB is the working store, but it's disposable. The source of truth is the
JSONL file in the repo. No "beads server" to run, no state to back up, and the graph
is always in sync with the code it describes.
-->

---

## What you actually do with it

```bash
bd create --title="Task" --type=task --priority=2  # add
bd list --status=open                              # see
bd ready                                           # what's next
bd show bd-42.1                                    # details + deps
bd dep add bd-42.2 bd-42.1                         # 2 depends on 1
bd update bd-42.1 --status=in_progress             # claim
bd close bd-42.1                                   # done
bd export > .beads/issues.jsonl                    # commit
```

Eight commands. That's the whole tool.

---

## The killer command: `bd ready`

![w:900](images/bd-ready.png)

Only shows unblocked work. Sorted by priority.

**"What should I do next?" is now a single command.**

<!--
Screenshot in images/bd-ready.png should show the terminal output of `bd ready`
in the Neo repo. The graph removes decision fatigue: first time many devs see
*queryable* task state.
-->

---

## Tying it together: one bead → one worktree

```bash
bd update bd-42.1 --status=in_progress
git worktree add ../neo-42-feat main -b 42-feat/avatars
cd ../neo-42-feat
# ...work...
bd close bd-42.1
```

Each worktree holds exactly **one claimed task**.
No ambiguity about what's being worked on where.

---

## SQLite for speed, JSON for truth

Beads keeps a **SQLite database** locally for fast queries.
The **source of truth** is `.beads/issues.jsonl`, in git.

```bash
bd export > .beads/issues.jsonl      # SQLite → JSONL
git add .beads/issues.jsonl
git commit -m "chore: sync beads"

# On another machine / worktree
bd import < .beads/issues.jsonl      # JSONL → SQLite
```

Lose the SQLite? Just re-import. The graph lives in the repo.
**Git-friendly diffs, portable, agent-readable.**

---

<!-- _class: tight -->

## What a bead looks like

```json
{
  "id": "neo-09w",
  "title": "Build theme toggle Stimulus controller",
  "status": "closed",
  "priority": 2,
  "issue_type": "task",
  "owner": "hi@jonathanclarke.ie",
  "created_at": "2026-02-17T20:15:04Z",
  "closed_at":  "2026-02-17T20:21:06Z",
  "dependencies": [
    { "depends_on_id": "neo-tiu", "type": "blocks" }
  ]
}
```

Stable schema. Obvious fields. No proprietary format.

---

## Querying beads with `jq`

```bash
# Ready, unblocked, high-priority tasks
jq -c 'select(.status=="open" and .priority==1)' \
  .beads/issues.jsonl

# All tasks blocking bd-42.1
jq -c 'select(.dependencies[]?.depends_on_id=="neo-42.1")' \
  .beads/issues.jsonl

# How many closed last week?
jq -c 'select(.closed_at > "2026-04-08")' \
  .beads/issues.jsonl | wc -l
```

Same data, any question.

---

# Part 4: AI Agents

<span class="muted">Filling in the structure</span>

---

## Now: add AI agents

Everything so far works great solo.

It gets **much** more interesting with agents, because we already have:

1. **A clear, bounded task** (Beads)
2. **An isolated workspace** (Worktrees)
3. **A shared spec so they don't guess** (OpenSpec)

The agent's job is no longer "what should I build?" — it's "execute bd-42.1 against the spec, in `neo-42-feat/`".

---

## Agents read the JSON directly

```
You are implementing bd-42.2. Read .beads/issues.jsonl
for full context on blockers, siblings, and parent features.
```

No MCP server. No custom tool. Just `cat` + JSON.

The agent sees exactly what you see: structured, complete, current.

<!--
Every agent invocation in any worktree starts from the same source of truth.
No "I didn't know that was blocked". The commit-the-JSONL ritual is what makes
this work across machines and sessions.
-->

---

## Teaching Claude the workflow

Claude Code reads `CLAUDE.md` and `.claude/rules/*.md` on every session.

That's where I put the workflow rules:

```
CLAUDE.md                          → top-level conventions
.claude/rules/git-workflow.md      → worktree naming + commands
.claude/rules/task-management.md   → beads workflow
.claude/rules/architecture.md      → Rails stack overview
.claude/rules/testing.md           → RSpec conventions
```

No prompting. No fine-tuning. Just markdown in the repo.

<!--
You don't have to re-teach Claude the workflow every session. The rules are in the
repo, Claude reads them on boot, and every action is consistent with them.
-->

---

<!-- _class: tight -->

## Example: `.claude/rules/task-management.md`

```markdown
## Workflow

1. Read the GitHub Issue. `bd list` to check existing breakdown.
2. Breakdown: parent linked to GitHub URL.
   bd create --title="Feature: [Title]" --type=feature
   bd create --title="[Sub-task]" --type=task
   bd dep add [child_id] [parent_id]
3. Claim before any code: bd update [id] --status=in_progress
4. Execute only the claimed task. bd ready if unsure.
5. Close: bd close [id]
6. Communicate in beads IDs ("Finished bd-42.1").
7. Re-sync on change: close obsolete tasks, add new ones.
```

Claude reads this once. Then behaves this way every session, forever.

---

## The full agentic flow

```
1. Human opens GitHub Issue #42
2. Claude reads CLAUDE.md + rules
3. Claude: bd list (check existing work)
4. Claude: /opsx:propose → writes spec
5. Human reviews + accepts
6. Claude: /opsx:apply → creates beads from tasks.md
7. Claude: bd update bd-42.1 --status=in_progress
8. Claude: git worktree add ../neo-42-feat ...
9. Claude: implements, commits, pushes, opens PR
10. Claude: bd close bd-42.1
11. Human reviews PR and merges
```

Every step references a named artifact: an issue, a spec, a bead, a worktree, a PR.
**Nothing is ever ambiguous.**

---

## Why this works

Agents don't fail because they're dumb.
Agents fail because they're **given ambiguous context**.

This workflow makes ambiguity impossible:

- "Which task?" → `bd ready` returns one
- "Which directory?" → `neo-<issue>-<type>`
- "What's the spec?" → `openspec/changes/<name>/`
- "Which conventions?" → `.claude/rules/*`

The human work is building the **structure**.
The agent work is filling it in.

---

# Part 5: Putting it together

---

## The full loop

```
GitHub Issue
    ↓   (human: what & why)
OpenSpec proposal
    ↓   (human reviews, accepts)
Beads task graph
    ↓   (agent: claims bd-X.Y)
Worktree neo-X-feat
    ↓   (agent: implements against spec)
PR on :3X branch
    ↓   (human reviews)
Merge → close bead → remove worktree
```

Every step is **explicit, inspectable, reversible.**

---

## Three worktrees, three streams

A typical working day with this setup:

- `:3042`: agent implementing avatars against a spec
- `:3015`: me debugging a login bug
- `:3033`: another agent extracting billing service

I'm only *actively* on one at a time.
The others run when they have ready work.

Context switches cost **seconds**, not minutes.

---

## What you don't need

You don't need AI agents for any of this to be worth it.

- Worktrees alone: **massive** quality-of-life win
- OpenSpec alone: catches misunderstandings before code
- Beads alone: removes "what's next?" decision fatigue

AI agents make the investment pay back faster.
They don't create the value: the structure does.

<!--
Key takeaway. Audience members who are skeptical of AI get a clean exit ramp:
"fine, ignore the agents section: the first half still makes your life better".
-->

---

## Steal this on Monday

1. Adopt Conventional Commits: `feat`, `fix`, `refactor`... one type per branch
2. `git worktree add ../yourapp-<issue>-<type> main -b <branch>`: try it on one feature this week
3. Add per-worktree DB + port convention to your `bin/dev`
4. Try `bd` (beads) for one feature breakdown: even without agents
5. Use `bv` to visualise your graph (next slide)
6. If you use AI: give it a *spec* and a *bead*, not a prompt

---

## Bonus: `bv` — the beads viewer

![w:1000](images/bv-screenshot.png)

A terminal UI for the beads graph. See dependencies, status, and ready work at a glance.

```bash
bv                    # launch the viewer
bv --filter=ready     # only unblocked work
```

Makes the graph *feel* real. Very useful when the backlog gets big.

<!--
Screenshot in images/bv-screenshot.png: a capture of `bv` running in the Neo repo
showing the graph view. Ideally highlight a ready task and a blocked one.
-->

---

## Don't be afraid of AI

It's a tool. Like every tool we've ever adopted.

- We learned `git` without replacing the engineer
- We learned Rails without replacing the architect
- We learned CI without replacing the reviewer

AI is the next tool. Same pattern.

The engineers who thrive are the ones who **build a workflow around it**:
clear tasks, isolated environments, written specs, reviewable commits.

Everything in this talk is that workflow.

Go build things.

<!--
Deliver this slide slowly. This is the emotional beat of the talk. Land it, then
move to links. Don't rush into Q&A.
-->

---

## Links

- **git worktree**: `git help worktree`
- **Conventional Commits**: conventionalcommits.org
- **OpenSpec**: openspec.dev
- **Beads**: github.com/gastownhall/beads
- **Claude Code**: claude.com/code
- **This deck**: github.com/jonathanclarke/ruby-nepal-slides-2026-05-15

<span class="small muted">
github.com/jonathanclarke · mastodon.ie/@jonathanclarke
</span>

---

# Questions?

<span class="muted">
Thank you, Ruby Nepal
</span>

<!--
Leave 5-10 min for Q&A. Common questions:
- "How do you handle merge conflicts across worktrees?" → same as regular branches
- "What if two agents want the same bead?" → bd locking; beads are claimed, not auto-assigned
- "Does this work on Windows?" → worktrees yes, port-parsing shell glue may need tweaks
- "How much does Claude Code cost?" → redirect to the structure, not the price
-->
