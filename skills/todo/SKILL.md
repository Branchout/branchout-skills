---
name: todo
description: The user's daily todo list for a Branchout workspace — at most ten items under `Todo:` in priority order, then a `Blocked:` list, each keyed by a reproducible id with a one-line description. A shared framework that layers the workspace's team configuration (`<workspace>/.claude/todo/`) with the user's own (`~/branchout/<name>/todo/`), runs their sources, merges candidates by id, ranks and formats them. Use when asked for a todo list, "do my todo", "what's on my plate today", or to update or redo today's list.
user_invocable: true
argument-hint: "[<workspace>] [--all] [--only <source>[,<source>]]"
---

# /todo — Daily todo list

The list is built from three layers of configuration. Each layer only adds what the one
above it can't know:

| Layer | Where | Holds | Shared with |
|---|---|---|---|
| 1. Framework | this file, in the branchout-skills plugin | the item contract, id and merge rules, sorting, ranking, the print format and checks | everyone, every workspace |
| 2. Workspace | `<workspace>/.claude/todo/`, committed in the workspace repo | the workspace's id formats and anchors, rank classes, team blocked rules, the `★` flag, team sources (PRs, CRs, incidents, tickets) | everyone working in that workspace |
| 3. User | `~/branchout/<name>/todo/`, beside the user's `branchoutrc` | the user's identity and clock, private sources (their inbox), what they leave off, personal notes | only the user |

The layers talk only through the [item contract](#the-item-contract). A source never
needs to know which layer it came from.

What goes where: if a teammate in the same workspace would want the rule too, it's
layer 2. If it names the user, their inbox, their bots, their people or their
habits, it's layer 3. If it holds for every workspace, it belongs in this file.

## 0. Find the workspace and load the layers

Pick the workspace, taking the first that applies:

1. The `<workspace>` argument: a directory name under `~/projects`, or a path.
2. The nearest directory at or above the session's start directory that has a
   `Branchoutfile`. The shell's directory can drift during a session, so use the
   directory the session started in.
3. `default_workspace` in `~/.claude/todo.local.md`, for sessions started outside any
   workspace.

When the choice was ambiguous, say which workspace you used on the first line.

Read `BRANCHOUT_NAME` from the workspace's `Branchoutfile`. Then load:

- **Layer 2:** `<workspace>/.claude/todo/config.md` and `<workspace>/.claude/todo/sources/*.md`.
- **Layer 3:** `~/branchout/<BRANCHOUT_NAME>/todo/config.md` and
  `~/branchout/<BRANCHOUT_NAME>/todo/sources/*.md`.

Combine them:

- **Config:** read layer 2 first, then layer 3, section by section. Layer 3 adds to
  layer 2. Where the two disagree, layer 3 wins, except for **Ids**, which only layer 2
  sets: every user's list must key the same work the same way.
- **Sources:** run the union of both `sources/` directories. A layer 3 source with the
  same file name as a layer 2 source replaces it for this user.
- Either layer may be missing. With neither, say so and offer to write a starting
  layer 3 config ([Writing configuration](#writing-configuration)). Don't guess sources.

Keep the combined rules in front of you for every step below.

## The item contract

Every source returns a list of candidate items. Each one has these fields:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | The item's id, built by the workspace's id rules. |
| `refs` | no | Every other id the same work is known by. Used to merge. |
| `next` | yes | One line that starts with the next action. No links. |
| `state` | yes | `todo` or `blocked`. |
| `waits_on` | if blocked | Who or what it's waiting on: a person, a date, a review, another id. |
| `rank` | yes | A rank class from the config. The source gives its best guess, and the framework may raise it. |
| `deadline` | no | An absolute time with its timezone, when the work has one. |
| `flag` | no | `true` when the config's `★` flag applies. |
| `note` | no | One short line for the notes under the list. |
| `seen` | yes | Where the source read it and when, so a stale claim can be re-checked. |

A source drops anything that is done. If it isn't sure, it keeps the candidate and makes
`next` say what to check, rather than leaving it out.

**Only the user's actions.** Every `todo` item's `next` is something the user does
themselves. When the next step belongs to someone else, the item is `blocked`. When the
next step is the user chasing people, say "chase" and name them. Leave out work that is
wholly owned by others, even when it's urgent.

**"The user"** in a source means the identity in layer 3's **Identity** section (GitHub
login, name, Slack handle and so on). If a value is missing there, take it from the tool
itself (`gh auth status`, `assignee: "me"`), never from a name written in a layer 2 file.

## Ids

The config lists the workspace's id rules in precedence order. Each item gets exactly one
id: the first rule that applies. Because the order is fixed, the same work gets the same
id whichever source found it.

- Never invent an id, and never use a free-text label as one.
- A source that only knows a lower-precedence id must look for a higher one before it
  emits the item. Put what it found in `refs`, and the winner in `id`.
- Merging compares ids as strings, so every source writes every id, in `refs` too, in
  the form the config gives.

## Steps

### 1. Get the clock

Use the clock the config names, falling back to `date`. Give every source that time, and
compare every deadline with it in each timezone the config lists.

### 2. Run the sources

Run every source from step 0, plus the built-in [previous](#built-in-source-previous)
source. With `--only`, run just the sources named (by file name, without `.md`). The
sources are independent, so run their reads in parallel.

### 3. Merge

Merging is transitive but bounded. The link between two ids can be recorded on either
side, so joins chain. But one anchored item never swallows another: many items share a
ticket, and joining without a limit would fold several of them into one line, and the
rest would silently vanish.

An **anchor** is an id from the config's anchor prefixes that is some candidate's own
`id`. An id that appears only in `refs` is not an anchor.

1. **Group.** Two candidates are the same item when they share any id, counting each
   one's `id` and `refs` together. Keep joining groups until no two groups share an id,
   **except never join two groups whose anchors differ.** A group with no anchor that
   links to several anchored groups joins the one with the best anchor: the earlier
   prefix in the config's anchor order, then the lower number. That item's `next` names
   the others.
2. **Key.** A group with an anchor takes the anchor as its `id`. A group without one
   takes the best id, by the id rules, among all its ids. The rest become its `refs`.
3. **Drop stale members.** If a group has any member from a source other than
   `previous`, drop its `previous` members.
4. **Combine** what's left into one item:
   - `next`: the most urgent action. Fold the others in only if they fit one line.
   - `state`: `todo` if any member is `todo`. In that case, `next` names the blocked
     part and what it waits on.
   - `waits_on`: the union, when every member is blocked.
   - `rank`: the highest (the lowest number). `deadline`: the earliest. `flag`: true if
     any member has it.
   - `refs`, `note` and `seen`: the union.

### 4. Sort into Todo and Blocked

An item is **Blocked** when its next step belongs to someone else or to a date: a review,
an answer, a sign-off, "next week". Apply any extra blocked rules in the config, such as
a change freeze. Everything else is **Todo**.

Then drop anything the config's **Leave off** section names.

### 5. Rank Todo

Use the config's rank classes, highest first. Raise any item whose `deadline` (or SLA
breach) falls before the end of today, in the user's timezone, to class 1. Within a
class, put the earlier deadline first, then the older item.

### 6. Print

Print exactly this, and nothing between the two lists:

```
Todo:
1. <★ if flag><id> — <next>
2. ...

Blocked:
- <★ if flag><id> — <next> (waiting on <waits_on>)
```

- `Todo:` is numbered in rank order, with **at most ten items**. `--all` lifts the cap.
- `Blocked:` is neither numbered nor ranked.
- If a list is empty, print its label and `- none`.
- After the lists, print up to three short `note` lines, following the config's notes
  rules. When a `previous` list exists, add one line saying what changed since it (done,
  new, or moved between the lists). Nothing else follows.

### 7. Check before printing

- Every line has exactly one id from the id rules, and no id appears twice.
- `Todo:` has at most ten lines, and every `Blocked:` line names what it waits on.
- Nothing on the list is already done. Re-check any item whose `seen` is from memory or
  an earlier list rather than from a read made in this run.

## Built-in source: previous

This source carries ids forward from the last list in this conversation. It has no reads:
look back for the most recent `Todo:` / `Blocked:` output. If there is none, it returns
nothing. Copy each item's `id`, `next`, `state` and `waits_on` as printed; a `★` sets
`flag`. Give it rank: the lowest class. Set seen: "previous list". Step 3 drops these
members when a fresh source finds the same id. An item that no fresh source confirms is
suspect: re-check it, and drop it if it's done. Ignore a previous list from a different
workspace.

## Writing configuration

`config.md`, in either layer, uses these sections. Leave out any a layer has nothing for.

| Section | Usually in | Holds |
|---|---|---|
| **Identity** | layer 3 | The user's name, timezone, and logins the sources need (GitHub, Slack). |
| **Clock** | layer 2 or 3 | How to get the current time, and the timezones that matter. |
| **Ids** | layer 2 only | The precedence table (when it applies, the id format, an example), the anchor prefixes in order, and how to normalise ids (PR and repo naming). |
| **Rank classes** | layer 2 | A numbered list, highest first. Layer 3 may reorder or add. |
| **Blocked rules** | both | Rules beyond the framework's own: gating reviewers and freezes (layer 2), the user's own review bots (layer 3). |
| **Flag** | layer 2 | What `★` means, or "none". |
| **Notes** | both | Rules for the notes lines: offers to make, things to mention. |
| **Leave off** | both | Work the list never shows, e.g. items owned by named people (layer 3). |

Each file in `sources/` has:

1. **Reads**: the exact commands or tool calls, with their arguments. Write "the user"
   and refer to Identity, never a person's login, in layer 2.
2. **Candidates**: which of the things it reads become items, and which it drops.
3. **Mapping**: how to fill each field of the item contract.
4. **Gotchas**: anything that makes a read lie.

A source never ranks against other sources, never formats output, and never changes
anything it reads.

`~/branchout/<name>/` also holds the user's secrets and caches for that workspace. If it
is a git repository, its `.gitignore` should ignore everything by default and let back
in only config such as `branchoutrc` and `todo/`, so a new secret is never committed by
accident.

## Do not

- **Do not start any item.** This skill only reports. Work starts when the user picks
  an item.
- **Do not change anything a source reads.** That means no status moves, tags, tickets
  or cards unless the user says yes to an offer in the notes.
- **Do not pad the list.** Fewer than ten real items is a correct answer.
