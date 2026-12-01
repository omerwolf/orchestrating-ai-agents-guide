# Orchestrating AI agents: a practical guide

_From my talk "Stop being developers. Start being orchestrators."_

A take-home guide from my talk at the **Claude for Agentic Builders** meetup (Claude Community, 25 Nov 2026). Take it, copy it, change it, and make it yours.

> **Start here**
> - **Who it is for:** engineers who already use Claude Code or another AI coding agent and want to work with several agents safely.
> - **How to read it:** pick the question you have now (sections 1 to 7). Each section has a picture, the steps, and the limits. You do not need to read it in order.
> - **Words you do not know:** see the Dictionary at the end.
> - **The dev-factory** in the pictures is my own setup, built on Claude Code. Use it as an example to copy from, not as a product to install.
> - **Want to start today?** Go to the checklist near the end.

I run my work with a small "factory" of AI agents built around Claude Code: roles, hard rules and a shared board. It is **my example, not the only way, and it is not perfect**. Each section below says where it falls short.

> Spend your tokens on the structure that runs the tasks, not on one task.

## The dev-factory in one picture

This is my example. A human gives a goal, a Project Lead cuts it into missions, Mission Leads run them with workers, everything reports to a shared board, and a human approves at the gates.

```mermaid
flowchart TD
    ME([Me: the human decisions]) --> FL[Factory Lead<br/>coordinates my projects]
    FL --> PL[Project Lead<br/>follows a workflow, cuts missions]
    PL --> G1{{Gate: I approve the plan}}
    G1 --> ML1[Mission Lead 1<br/>runs one mission step by step]
    G1 --> ML2[Mission Lead 2]
    ML1 --> W1[Worker]
    ML1 --> W2[Worker]
    ML2 --> W3[Worker]
    W1 -- report --> BOARD
    W2 -- report --> BOARD
    W3 -- report --> BOARD
    BOARD[(Shared board<br/>plans, reports, hand-offs)] --> G2{{Gate: I approve the result and the merge}}
    G2 --> DONE([Merged by me])
    subgraph SIDE[Running around all of it]
        direction TB
        HOOK[[Hooks: guards that block an action]]
        TRACE[[Tracing: every call and its cost]]
    end
    DONE ~~~ SIDE
```

---

## 1. When do you need more than one agent?

```mermaid
flowchart TD
    Q{How big is the job?} -->|one small job| ONE[One agent]
    Q -->|independent parts| PAR[Run in parallel]
    Q -->|repeated steps| WF[Workflow: plan, code, review, ship, verify]
    Q -->|long project| MANY[Many small missions + human at the gates]
```

| Situation | What to do |
|---|---|
| One small job (one field in one API, with its test) | **One agent.** Ask yourself: do you need orchestration at all? |
| Parts that do not depend on each other (modules, a refactor) | Run them **in parallel** |
| Steps that repeat: plan, code, review, ship, verify | A **workflow** with those steps |
| A long project | Many small missions in parallel; a human only where needed |

- **In the loop:** you approve every step. **On the loop:** agents run, you step in at the gates.
- **Limit:** more agents means more to manage. If one agent can do it, use one.

## 2. How do workers avoid stepping on each other?

```mermaid
flowchart LR
    B[Written brief] --> L{File lease}
    L -->|worker 3 owns tests.ts| W3[Worker 3 writes]
    W4[Worker 4 asks for tests.ts] --> L
    L -->|blocked and logged| W4
```

1. Give every task a **written brief**.
2. Give every file **one owner** at a time (I call it a lease: "these files are mine").
3. Block and log a second writer who asks for a leased file.

**Limits:** workers cannot see each other's choices, so each part can be right and the whole still not fit. A lease costs speed (a shared file becomes a queue). A lease only knows the files listed up front.

## 3. How do you know it is done?

```mermaid
flowchart LR
    C[1. Write the check first] --> W[2. Worker does the task]
    W --> R[3. Lead runs the check again]
    R --> H[4. I try it myself]
    R -->|fails| W
```

- "Done" is a **check that passes or fails**, run by a machine, not the worker's word.
- **Write the check before you ask for the work.** Test like a user (add an item, and the item must show up in the list).
- Then have the lead run the check again, and try it yourself.

**Limits:** a check only finds what you thought to check. A worker that writes its own check can make it easy to pass. Running it twice costs more. My own test was one model, small tasks, and I wrote the checks: treat it as a hint, not proof.

## 4. How do you trust an agent without watching it?

```mermaid
flowchart LR
    A[Agent wants to act] --> HK{Hook checks the rule}
    HK -->|allowed| GO[Action runs]
    HK -->|risky| ME[Stops: asks a human]
    HK -->|denied| NO[Blocked for the calls the hook matches]
```

- Your **attention** is the limit, not the agent's speed. Ask every time and you drown; ask never and nothing stops a bad merge.
- A **hook** is a guard written as code. It checks each action before it happens, and if the rule says no, the agent stops. In Claude Code, a hook that runs before a tool call can deny that call even in bypass-permissions mode. It only covers the calls it is set to match, so it is one guard, not a full security wall. Protect the hook files and settings too. ([Claude Code hooks reference](https://code.claude.com/docs/en/hooks))
- Give each workflow its own gating level: docs (no gate), coding (gate before merge), release (gates before deploy and announce).
- Write the **stop rules first**. Put the guard where the risk is (for example at the PR merge).

**Limits:** an action nobody named walks right through. A rule set too tight could block real work.

## 5. How do you keep long work going?

```mermaid
flowchart LR
    S1[Session grows large] --> N[Write hand-off note:<br/>open asks, next steps, traps]
    N --> S2[Fresh session starts from the note]
    S2 --> CK[Check note against files, tasks, git]
    CK --> S1
```

- A long session sends a lot of context with each turn, which can raise the cost and make early details easier to lose.
- The prompt **cache** can make repeated context cheaper, but it expires after a set time, so an idle session may lose it. How long and how much depends on the model and setup, and Claude Code may differ from the API. Check the [Anthropic prompt caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) for current numbers.
- **Hand off, do not drag on.** When a session gets large, write a hand-off note (open asks, next steps, traps), start a fresh session from it, and check the note against the files, tasks and git. The note says where to start; the repo shows what is true.

**Limits:** a note keeps names and loses details. Many sessions means many cold caches. A hand-off does not start itself.

## 6. How do you see what it costs and where it fails?

```mermaid
flowchart LR
    U[Usage page: spend by model and skill] --> T[Tracing: every call, cost, failure]
    T --> I[Find failures, compare runs, improve prompts and skills]
```

1. Start with the built-in **Usage** page in the Claude desktop app.
2. Add **tracing** when you need every call: [Langfuse](https://langfuse.com/docs) (open source) and [Phoenix](https://arize.com/docs/phoenix) (built on OpenTelemetry) can record the calls you plug in, with estimated cost and failures. A trace is the step-by-step list of calls, and you can read it without a model.
3. Use traces to find where a run fails, what each call costs, and to compare runs when you change prompts or skills.

**Limits:** a trace only covers what is plugged in; the rest stays dark. Setup and upkeep are not zero. The cost you see can be a floor (late or missing helper-agent calls).

## 7. How does it get better after every run?

```mermaid
flowchart LR
    M[Mission ends] --> LS[Short lesson written]
    LS --> NI[Nightly step picks one lesson and plans a fix]
    NI --> AP[Human approves scope]
    AP --> RV[Fresh review checks the change]
    RV --> AU[Applied with an undo]
    AU --> M
```

- Every finished mission writes a short **lesson**: what went wrong, what to keep.
- Mask secrets before any trace leaves your machine (mine is a scrubber that fails closed).
- A nightly step can pick one lesson and **plan** a fix. It only plans: it never merges, pushes or approves anything.
- A person approves the scope, a fresh review checks the change, and only then is it applied, with an undo.
- Check the next retros: does the lesson stop coming back?

**Limit:** I have shown parts of this chain working, not the whole loop end to end yet.

---

## How to start (the checklist)

- [ ] Pick **one repeated workflow** (plan, code, review, ship, verify).
- [ ] **Write the check first.** Decide what "done" means before the agent starts.
- [ ] **Decide the gates** before you start: what must a human approve?
- [ ] Start from what **already exists**, not from scratch.
- [ ] Watch the **cost**. Keep a short retro after each run.
- [ ] Add **one feature at a time**.
- [ ] Keep asking: **do I need this at all?**

**Start small, keep the human at the gates, and let the system earn more trust one step at a time.**

## Where to start from

- **[Superpowers](https://github.com/obra/superpowers)**: an agentic skills framework and development method (MIT licence) that installs as a Claude Code plugin.
- **[Claude Code subagents](https://code.claude.com/docs/en/sub-agents)**: specialised agents that can be set up with their own context window, tools and permissions.
- **[Claude Code hooks guide](https://code.claude.com/docs/en/hooks)**: how to write guards that run at set moments.
- **[GSD](https://github.com/gsd-build/get-shit-done)** (spec-driven system for Claude Code): the original repository was archived in June 2026; check for a maintained successor before you adopt it.

## Sources behind the talk

- DORA 2025 report; Anthropic 2024 and 2025 engineering writing on building agents, [context engineering](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) and long-running harnesses; [Anthropic prompt caching documentation](https://platform.claude.com/docs/en/build-with-claude/prompt-caching).
- Cognition, ["Don't build multi-agents"](https://cognition.com/blog/dont-build-multi-agents) (the objection that workers cannot see each other's choices).
- Anthropic, ["How we built our multi-agent research system"](https://www.anthropic.com/research/multi-agent-research-system) (in their research workload, multi-agent runs used about 15 times the tokens of a chat; your numbers will differ).
- Claude Code docs (hooks, subagents); OWASP "excessive agency".
- OpenAI Agents SDK tracing docs; Google SRE incident management guide; NIST AI RMF.
- Quotes on the "orchestrator" shift (Karpathy, Huang, Dohmke, Cherny and others) were read on their original pages on 23 Nov 2026; check each source before you quote it.

## Dictionary

Short, plain meanings of the words used in this guide.

| Word | What it means |
|---|---|
| **Agent** | An AI program that can plan and take actions (read files, run commands, write code), not just answer a question. |
| **Orchestrator** | The person who directs the agents: sets the goal, splits the work, decides, and approves. The opposite of typing every line yourself. |
| **Orchestration** | Running several agents (or several steps) as one organised system, with roles, rules and checks. |
| **Claude Code** | Anthropic's coding agent that runs in your terminal or desktop app. |
| **Subagent** | A helper agent started by another agent, with its own context window, tools and permissions. |
| **Worker** | An agent that does one small task from a written brief. |
| **Project Lead / Mission Lead** | Two coordinating agents in my example. The Project Lead cuts a goal into missions; a Mission Lead runs one mission and its workers. |
| **Mission** | One bounded piece of work with a clear "done" (for example: add one field to an API, with its test). |
| **Workflow** | A fixed list of steps for a type of work, such as plan, code, review, ship, verify. |
| **Brief** | A short written description of a task: what to do, which files, what "done" means. |
| **Board** | A shared place (plain files) where plans, reports and hand-offs live, so nothing lives only in a chat. |
| **Gate** | A point where a human must approve before work goes on (for example before a merge or a deploy). |
| **In the loop / on the loop** | In the loop: you approve every step. On the loop: agents run, and you step in only at the gates. |
| **Check** | A test that passes or fails and is run by a machine. "Done" means the check passes. |
| **Hook** | A guard written as code. It runs at a set moment (for example before a tool call) and can allow, stop, or ask a human. |
| **Guard / guardrail** | A rule that stops a risky action before it happens. |
| **Bypass-permissions mode** | A Claude Code mode that skips the permission prompts. A hook can still deny an action there. |
| **Lease** | A temporary claim on files: "these files are mine for this task". A second writer is blocked and logged. |
| **Context** | Everything the model reads in one turn: the conversation, files, and tool results. It is limited, and long context costs more. |
| **Token** | The unit models read and write, about three quarters of a word. Cost is counted in tokens. |
| **Cache (prompt cache)** | Reuse of text the model already read, which makes repeated context cheaper. It expires, so an idle session can lose it. |
| **Hand-off note** | A short note written before a session ends: open asks, next steps, traps. A fresh session starts from it. |
| **Trace / tracing** | A step-by-step record of every model call, with its cost and any failure. Tools: Langfuse, Phoenix. |
| **Retro** | A short after-action review: what went wrong, what to keep. |
| **Lesson** | The one-line result of a retro. A good lesson becomes a rule or a check. |
| **PR (pull request) merge** | The step that puts a change into the main code. A good place for a gate. |
| **Scrubber** | A script that masks secrets (keys, tokens, passwords) before logs or traces leave your machine. |

---

*By Omer Wolf. Licensed under [CC BY 4.0](LICENSE.md): share and adapt it, with credit.*
