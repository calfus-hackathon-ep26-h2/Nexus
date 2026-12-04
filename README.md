# Memhub

> Your agent remembers everything... except what still is really true.

**Team Nexus** · Built for Calfus's *Schrödinger's Sprint* hackathon

[LinkedIn](https://www.linkedin.com/YOUR-LINKEDIN-LINK) · [Instagram](https://www.instagram.com/YOUR-INSTAGRAM-HANDLE)

---

## What this project does

AI coding agents save "memories" as they work — notes like *"we decided to
use the new auth middleware."* Other agents read these memories later, on
other branches and in other sessions.

The problem is that these memories don't know what happened to the code
afterward. A decision written on a branch that was later thrown away looks
exactly the same as a decision that was merged into `main`. So weeks later,
an agent can confidently suggest an idea the team already tried and rejected.

Memhub fixes this by making each memory remember **where it came from** and
**whether that work actually shipped**.

In short, the system does three things:
1. When a memory is saved, it records the Git branch and commit it came from
2. A status checker looks at Git and marks each memory as `merged`,
   `abandoned` or `still-open`
3. When an agent asks for memories, only `merged` ones are returned as
   settled facts — the rest are clearly labelled as history or unfinished work

---

## Memory statuses (Version 1)

| Status | What it means | How we detect it |
|---|---|---|
| `merged` | The work this memory came from made it into the main branch | The memory's commit is part of `main` |
| `abandoned` | The work was dropped | The branch no longer exists and the commit was never merged |
| `still-open` | The work isn't finished yet | The branch still exists and hasn't been merged |

Abandoned memories are **not deleted**. They stay searchable as useful
history ("we tried this, it didn't ship") but are never shown as current truth.

---

## Technologies used, and why

### 1. Python — for the core logic
**What it is:** the programming language the whole project is written in.
**Why we chose it:** it's quick to build with, easy for the whole team to
read, and has good libraries for working with Git.

### 2. Git — the source of truth
**What it is:** the version control system that tracks branches, commits
and merges.
**Why we chose it:** Git already knows what was merged and what was thrown
away. Instead of guessing, we simply ask Git.

### 3. Memsy — for storing and searching memories
**What it is:** an organizational memory store that agents write to and
read from.
**Why we chose it:** it already handles saving and retrieving memories for
agents. We add Git information and a status on top of it, rather than
building our own storage.

<!-- TODO: add any other libraries you used (e.g. GitPython, pytest) with one line on why -->

---

## How the pieces connect (simple flow)

```
Agent saves a memory
        ↓
Memhub attaches Git info (repo, branch, commit, time)
        ↓
Memory is saved in Memsy with status = still-open
        ↓
Status checker compares each memory's commit against Git
        ↓
Status updated to merged / abandoned / still-open
        ↓
Agent asks for memories
        ↓
Memhub returns:
  - merged memories as settled facts
  - abandoned and still-open memories, clearly labelled
```

---

## Example

**Monday** — Agent A, working on `feature/auth-v2`, saves:
*"Use the new authentication middleware."*

**Wednesday** — the team drops the idea and deletes `feature/auth-v2`
without merging. The status checker marks the memory `abandoned`.

**Friday** — Agent B, on a different branch, asks about authentication.

- **Without Memhub:** Agent B is told to use the new middleware, as if it
  were an approved decision.
- **With Memhub:** Agent B sees the memory labelled **abandoned**, so it
  knows the idea was tried and didn't ship.

---

## How to run it

<!-- TODO: update these commands to match your code -->

```bash
git clone https://github.com/YOUR-ORG/memhub.git
cd memhub
pip install -r requirements.txt
cp .env.example .env        # then add your Memsy key
python demo.py
```

---

## Folder structure

<!-- TODO: update to match your actual files -->

```
memhub/
│
├── README.md
├── requirements.txt         # list of Python packages needed
├── .env.example             # settings needed to run (no real keys)
│
├── memhub/
│   ├── git_info.py          # reads the current repo, branch and commit
│   ├── memory_store.py      # saves and reads memories from Memsy
│   ├── status_checker.py    # checks Git and updates each memory's status
│   └── retrieval.py         # returns memories, labelled by status
│
├── demo.py                  # runs the Monday → Friday example end to end
│
└── tests/                   # basic checks that our code works correctly
```

---

## What's next

- Detect when a newer decision **replaces** an older one (`superseded` status)
- Update statuses automatically on GitHub merge events instead of running a check
- Add a confidence and freshness score to each memory
- Support multiple repositories and teams

---

## Team Nexus

Follow us: [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7534147323182964736/) · [Instagram](https://www.instagram.com/memhub._?avpt=N3prdHllaXFsaHd0)

---

*Memhub — because remembering isn't the same as knowing what shipped.*
