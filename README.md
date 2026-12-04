<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/memhub-wordmark-dark.svg">
  <img src="assets/memhub-wordmark-light.svg" alt="Memhub" width="340">
</picture>

**Your agent remembers everything... except whether it shipped.**

![Python](https://img.shields.io/badge/python-3776AB?logo=python&logoColor=white)
![Memory](https://img.shields.io/badge/memory-Memsy-7B5CFF)
![Team](https://img.shields.io/badge/team-Nexus-5B3FE0)
![Status](https://img.shields.io/badge/status-early%20development-F0883E)

[Why Memhub](#why-memhub) · [The Problem](#the-problem) · [A Real Scenario](#a-real-scenario) · [Our Idea](#our-idea) · [Who It's For](#who-its-for) · [What's Next](#whats-next) · [Team](#team-nexus)

<a href="https://www.linkedin.com/YOUR-LINKEDIN-LINK"><img src="https://img.shields.io/badge/LinkedIn-Follow%20us-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://www.instagram.com/YOUR-INSTAGRAM-HANDLE"><img src="https://img.shields.io/badge/Instagram-Follow%20us-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>

</div>

---

> [!NOTE]
> Memhub is in early development as part of a 36-hour hackathon,
> Calfus's *Schrödinger's Sprint*. This repository describes the problem
> and the direction we are exploring. The approach is not final yet.

## Why Memhub

AI coding agents are no longer one-off assistants. They work across many
sessions, many branches and many people, and they build up **shared
memory** along the way: notes about what the team decided, which approach
was chosen, and what to avoid.

That memory is powerful. An agent that starts work on Friday can learn
from a decision another agent made on Monday, without anyone having to
explain it again.

But memory is only useful if it's **true**. **Memhub** is about making
agent memory trustworthy, so an agent can tell the difference between an
idea that was only **tried** 🧪 and one that actually **shipped** 🚀.

## The Problem

Today, agent memory is **flat**. Every memory looks the same, no matter
what happened to the work it came from.

- A decision made on a branch that was **merged into `main`** looks exactly
  like a decision made on a branch that was **thrown away**.
- Nothing goes back to check whether a memory is still true after the code
  changes.
- So weeks later, an agent can confidently suggest an idea the team already
  tried and rejected, as if it were the agreed way of doing things.

> 💭 **The memory survived. The decision didn't.**

### This isn't a Git problem

Git already knows what was merged and what was abandoned. Branches, commits
and pull requests all work fine. Code review controls what goes into the
**code**, but nothing controls what the agent **believes** about the code.

The gap is in the **memory layer**: memory doesn't know what happened to
the code after the memory was written.

### Why it matters

| | |
|---|---|
| 🔁 **Wasted effort** | Agents re-suggest experiments the team already ran and rejected. |
| 🧭 **Wrong direction** | New work gets built on decisions that never actually shipped. |
| 🤝 **Lost trust** | Once developers catch an agent repeating a rejected idea, they stop trusting its memory at all. |
| 🌿 **It's the normal case** | Teams run parallel branches and parallel agent sessions every day, so this happens constantly, not rarely. |

## A Real Scenario

**🗓️ Monday** — Agent A is working on a feature branch, `feature/auth-v2`.
It decides to try a new authentication middleware and saves that decision
to shared memory.

**🗓️ Wednesday** — The team tries it out, runs into problems and drops the
idea. The branch is never merged.

**🗓️ Friday** — Agent B starts an unrelated task on a different branch and
asks memory about authentication.

<table>
<tr>
<th>❌ Without Memhub</th>
<th>✅ With Memhub</th>
</tr>
<tr>
<td>Agent B is told to use the new middleware, as if it were an approved
team decision. It builds on an idea the team already rejected.</td>
<td>Agent B learns the idea was <b>tried but never shipped</b>, so it treats
it as history, not as the current way of doing things.</td>
</tr>
</table>

## Our Idea

Connect agent memory to **what actually happened in the codebase**.

We want every memory to be able to answer three simple questions:

| Question | Why it matters |
|---|---|
| 📍 **Where did this come from?** | Knowing the branch and moment a memory was written gives it context. |
| 🔍 **What happened afterward?** | Was the work merged, dropped, replaced or still in progress? |
| ✅ **Should an agent trust it now?** | The answer decides whether it's shown as fact or as history. |

So that:

- ✅ Decisions that **shipped** are treated as reliable knowledge
- 📜 Ideas that were **tried and dropped** are kept as history, not
  presented as current truth
- ⏳ Work that's **still in progress** is shown as unfinished, not settled

<!-- TODO: add more detail here once the approach is finalised -->

### Our principles

- **Don't delete history.** Rejected ideas are valuable context ("we tried
  this, here's why it didn't work"). They should stay searchable, just
  clearly labelled.
- **Let the codebase be the judge.** What actually landed in the code
  decides what's true, not what an agent said at the time.
- **Fit into existing memory.** Memhub builds on top of the agent memory
  teams already use, instead of replacing it.

### Memhub vs. traditional agent memory

| Traditional agent memory | Memhub |
|---|---|
| Stores decisions | Stores decisions **with where they came from** |
| Treats every memory the same | Knows **what happened** to each one |
| May surface stale or rejected ideas | Separates **settled** knowledge from **history** |
| Remembers what was said | Remembers **what actually shipped** |

## Who It's For

- 👩‍💻 **Development teams** using AI coding agents across many branches and
  sessions
- 🤖 **Multi-agent setups**, where one agent's memory is read by another
- 🏢 **Organizations** building shared, long-lived engineering memory that
  needs to stay accurate over time

## Built With

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/Memsy-Org%20Memory-7B5CFF?style=for-the-badge" alt="Memsy"/>
</p>

<!-- TODO: update once the tech stack is finalised -->

## What's Next

Ideas we want to explore as the project grows:

- 🔗 Deeper connection with GitHub pull requests and merges
- 🔄 Recognising when a newer decision **replaces** an older one
- 📊 A confidence or freshness score for each memory
- 🌐 Memory that stays accurate across many repositories and teams

## Team Nexus

| Name | Role | Connect |
|---|---|---|
| MEMBER NAME | ROLE | <a href="https://www.linkedin.com/in/MEMBER-1"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> |
| MEMBER NAME | ROLE | <a href="https://www.linkedin.com/in/MEMBER-2"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> |
| MEMBER NAME | ROLE | <a href="https://www.linkedin.com/in/MEMBER-3"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> |
| MEMBER NAME | ROLE | <a href="https://www.linkedin.com/in/MEMBER-4"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a> |

---

<div align="center">

### 💜 Follow our journey

<a href="https://lnkd.in/p/dCYdU8av"><img src="https://img.shields.io/badge/LinkedIn-Team%20Nexus-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://www.instagram.com/memhub._?avpt=N3prdHllaXFsaHd0"><img src="https://img.shields.io/badge/Instagram-Team%20Nexus-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>

<sub>**Memhub** — *because remembering isn't the same as knowing what shipped.*</sub>

</div>
