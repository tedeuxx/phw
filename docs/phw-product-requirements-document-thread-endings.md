# How a project thread ends: Product Requirements Document

The target: in a claude.ai project, every thread ends in a known state, and the project chat brings to the owner only what is
his. The chat behaves as the main session of a terminal does. **None of this is how phw works yet.**

- **Status:** interview done on 2027-01-02, one decision at a time. The decisions are in section 3. What the agents propose
  on top of them is marked *proposed*.
- **Parent document:** [the project requirements document](mhw-product-requirements-document-project.md). Nothing here
  weakens the personal policy floor, a hold, a verdict or a merge rule.
- **Evidence level:** on 2027-01-02, everything here is *written*. Nothing is built, installed, loaded or enforced. What will carry it is
  instructions in skills, so nothing will enforce it either.

## 1. The problem

The owner, 2027-01-02, translated: threads stayed open with no conclusion; `/need-me` in a thread idle for days could neither
restart the work nor close it; the project chat stayed empty while unfinished threads piled up, and it did not escalate to him.
With subagents and a main session in the terminal, this did not happen.

| What happens | Where it comes from | How it was seen |
|---|---|---|
| `/need-me` says that nothing is pending and stops | its text says so: *When nothing is pending* | read in `method/skills/need-me/SKILL.md` |
| `/what-else` reports what is left and does nothing about it | it is read-only by design | read in `method/skills/what-else/SKILL.md` |
| Delivered threads stay open | no phw text says who closes a thread, or when | searched in `method/` |
| The chat is silent | in `workflow`, *In a claude.ai project*, each thread is the main session of its Issue, so each one asks for itself | read |
| A promised next step is never taken | nobody reads a stopped thread again | five threads idle since 26 and 27 December were read: four closed only after the project chat wrote to them |

In the terminal a subagent returns its result and ends, and the main session goes on, closes or asks. In a project the thread
outlives its result, and nobody was given that role. The one exception is a drain:
there, when a thread finishes, the chat reads the state again and opens the next Issue.

## 2. What the product already does

From [the vendor's documentation](https://code.claude.com/docs/en/claude-projects), read on 2027-01-02:

- The side panel lists threads by state. The states belong to the app: phw cannot change their meaning.
- A person can resolve a thread and reopen it, from its menu. Claude resolves one "once you've taken the last step", such as merging
  its pull request.
- **A thread with no activity for a week is resolved automatically.** The page does not say that what was left is recorded.
- *Ready for review* is a thread whose pull request is open and awaits review. This may be why a thread that only waited for a
  test run, with a throwaway pull request open, showed that state. Not proven.

Seen in this project on 2027-01-02: threads resolved themselves with no last step of the owner, one that was resolved reopened itself
after a message from the chat, and the decision card of a
thread also appeared in the project chat.

So phw builds no panel, no scheduler and no state of its own. It uses resolve, reopen, messages, scheduled checks and the card.

## 3. The owner's decisions

Each was given on 2027-01-02. The first two are his own sentences, and the others are options that he chose on a card, all translated.

| # | Decision | What it means |
|---|---|---|
| 1 | "I would like to tune the project's orchestrating chat" to behave as the main session did in the terminal | the chat owns how threads end and what reaches him |
| 2 | "Open idle threads should always notify in the main chat of the project's orchestrator" | no thread stops in silence |
| 3 | "It settles what is not mine, and tells me" | the chat resumes or closes what is technical and says how it ended. What is his, or is in doubt, becomes a question |
| 4 | The overview of threads comes "when a thread stops or ends" | it comes with the notice. A day with no change has no message. One line for each thread, with its state in the line |
| 5 | A thread that only waits for something outside "always closes, and reopens later" | the side panel shows only what moves or needs him |
| 6 | What is left over is "always recorded, without asking" | common work becomes an Issue. Anything sensitive goes only to a private note of the project |

He accepted the stated risks: a wait of minutes can look like delivered work (5), and a security weakness can wait in a note
without his knowing (6).

## 4. Target behaviour

```mermaid
flowchart LR
  A["Thread has nothing to run"] --> B["Tells the chat"]
  B --> C["Chat settles it"]
  C --> D["Resumed, closed or asked"]
  D --> E["One notice to the owner"]
```

### 4.1 The four endings

A thread never ends a turn with nothing running and no ending. A dispatched agent or a command that still runs is work, not a stop.

| Ending | When | What the thread does |
|---|---|---|
| **Resumed** | a next step is within its reach | takes it in the same turn. It first checks whether the step was already done elsewhere |
| **Closed, delivered** | the objective is reached, or no longer makes sense | records what is left over, says it in one line, resolves itself |
| **Closed, waiting** | only an outside event is missing: a release, a date, a run on GitHub | says **what is missing and what brings it back**, records it, sets the return, resolves itself |
| **Open, asks** | a decision or an act of the owner is missing | one decision card, or one line with the act and its link |

- So an open thread is either working or waiting for the owner.
- **The return** is a scheduled check, also where the date is not known: it looks for the event and schedules itself again, further
  apart each time. A watched pull request also serves. The documentation gives these two, and a thread that waits on a usage limit, as
  examples of what wakes an idle project; a release is not among them. Whether either wakes a resolved thread is not known (section 7).
- *Proposed:* the first words of a *closed, waiting* message say that the work is **not** finished, because of the risk in decision 5.

### 4.2 The project chat

- **When a thread reports an ending, the chat reads the list of open threads**, not only that one. A thread that stopped without
  reporting is found there.
- **It settles each stopped thread**: it asks the thread to resume, close or ask. In doubt about whose a matter is, it is the owner's.
- **It sends one notice**: what was settled, then the overview, then at most one question, with the link of its thread.
- **The overview has one line for each open thread**, and for each one closed since the last notice: title as a link, state, and
  what is missing. It is not grouped by state.
- **The state in the overview is the real one**, read from what the thread last did. Where the app shows another, the line says so.
- Endings that arrive together make one notice.

### 4.3 One command

*Proposed name:* `/finish-threads`. He asked for a command that forces this outcome.

- In the project chat it settles every open thread. In a thread it settles that one.
- It ends with the same notice. It never leaves a thread as it found it without saying why.
- **In a thread, `/need-me` with nothing pending goes on to the ending** instead of stopping. `/what-else` stays read-only.
- Outside a project it says that it does not apply.

### 4.4 What is left over

- The Issue goes to the repository whose files the work would change, with no `ready` and no milestone. An open one on the same
  subject is used instead of a new one.
- **Sensitive** means a security weakness, personal data, or anything that the third-party rules cover. The private note holds
  only the category, the place and what to do: no secret value, no personal data and no third-party material.
- *Proposed reading of decision 6:* a weakness that needs an act only the owner can do is not a leftover. It is a question to him, and
  the thread stays open.
- *Proposed:* the notice says that a sensitive note exists and its category, with no question. This lowers the risk in decision 6.
- If the record is refused, the thread tells the chat what was refused. The chat records it, or it becomes the question to the owner.

### 4.5 What does not change

Decision 6 is the one change of authority: what is left over is filed without asking, and a sensitive leftover is not put to the
owner as a question. Nothing else changes. Merges, releases, holds, `ready`, production and the acts that wait for the owner stay as they
are. Closing a thread closes no Issue and no pull request.

## 5. Where it lives

| Text | Change |
|---|---|
| a new skill, `finish-threads` | the endings, the chat's part and the command |
| `workflow` | a pointer to it, and the exception of decision 6 where it says what enters the queue and what always reaches the owner |
| `escalation` | the chat carries what reaches the owner in a project; the same exception |
| the start text of the plugin | one line, for a thread that works no Issue and so loads no `workflow` |
| `new-issue` | what is left over is filed without asking |
| `need-me` | its ending in a thread |
| `sprint-coordination` | the overview does not repeat the sprint's messages |

`workflow` is at its size limit, and so is the start text of the agents that load these skills, so new text there replaces old text.

It goes in the method, so it reaches every project that runs phw. Until a release carries it, the instructions of this one
project can hold a short version. A decision record is owed with the build, because this sets a pattern for other skills.

## 6. How we will know that it works

| Check | Passes when |
|---|---|
| A thread that delivered | it is resolved in the same turn, and the notice reaches the chat |
| A thread idle for days, with a step already done elsewhere | the command closes it and says where the step was done |
| A thread idle for days, with a step that is still due | the step starts in the same turn |
| A thread that waits for a release | it closes, and it reopens after the release with nobody asking |
| A thread with a question for the owner | it stays open, with one question, which the notice links |
| A thread with a sensitive leftover | no public text mentions the detail |
| One week of real use | no open thread is idle without a question to the owner |

An eval case covers the instruction to end, and real threads cover the rest.

## 7. Not measured

1. Whether the chat wakes when a thread stops without writing to it. If it does not, that thread is found only at the next notice
   or by the command.
2. Whether a scheduled check or an event of a pull request wakes a thread that is resolved. Decision 5 depends on it, so it is
   tested first.
3. What a notice costs as a share of the weekly allowance.
4. Whether the app stops showing *Ready for review* for a throwaway pull request that is a draft.

## 8. Out of scope

- The side panel, its states and the automatic closing after a week: they belong to the product.
- A daily round at a fixed time. Decision 4 ties the notice to events; if item 1 of section 7 fails, it comes back to the owner.
- Threads outside claude.ai projects.

## 9. Open decisions

None. The items marked *proposed* stand unless the owner changes them.
