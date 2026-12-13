I lead Data & AI inside a German industrial company. I build small apps with AI agents, as an experiment. I want to learn first-hand how work will change and which parts will stay.

## How I build

Agents write most of the code. I spent a long time on their constraints: languages, test commands and rules, in layered instruction files. Agents are getting better.

Every night agents gather signals and rank proposals by impact, speed, evidence and cost. A signal is anything that could become work: a new feature, a fragile data pipeline, a robustness gap, a failed check, a new idea. In the morning I pick one card, if I think it could make things three times better. Each extra build would be one more change to review.

## What I learnt

1. **The bar is 3×.**
   Agents score the work for impact. I pick a card only if it removes a whole step or a kind of failure.

**Impact = Frequency × Severity × Leverage**

| | 🔴 5 | 🟠 4 | 🟡 3 | 🟢 2 | ⚪ 1 |
|:--|:-:|:-:|:-:|:-:|:-:|
| **Frequency** | every session | daily | weekly | monthly | rarely |
| **Severity** | data loss | dead end | extra steps | friction | cosmetic |
| **Leverage** | – | – | **removes a step or failure** | moves one job | polish |

Each app also has a 3× index: fewer actions for its core jobs, more places they work, no silent failures. Every new build will be measured against it. A whole new app is my judgement. Nothing measures the index yet; the job tests come next.

2. **Fewer agents, fewer collisions.**
   I ran several builds and several review workers in parallel, the extra reviewers to handle overflow. The builds kept colliding. Now I run two builds and two reviews. The whole process, my own review included, runs much more smoothly.

3. **I work a few flight levels up.**
   The board works at the level of the card. It splits the work into cards. It writes, builds, reviews and checks them. It holds more detail than I could. I work one level up, often higher still. I need the board to tell me what needs my attention.

4. **Notes for two readers.**
   My notes live in Obsidian, in plain Markdown. I write them for myself and for agents. Raw sources stay as they came. Every note says what it is and what it is for. Agents file new sources and look for broken links and orphans. I started with a memory server. Now a few plain files replace it, and agents read them at the start of every session.

5. **Pace to the budget.**
   I work within the weekly limits of both Codex and Claude. My builds are paced across the week.

## How a card moves through the board

```mermaid
flowchart TD
    A["Overnight: agents gather signals<br/>and rank cards"] --> B{"I pick at most one card:<br/>3× better?"}
    B -->|"nothing clears the bar"| X["No build today"]
    B -->|"yes"| C
    subgraph Board["Agent board"]
        C["Claude writes the card:<br/>spec, file scope, checks"] -->|"other cards"| AP["Board approves the card"]
        C -. big or risky card .-> DC["Codex critiques the design"]
        DC -. Claude revises once if there are findings .-> AP
        AP --> D["Codex builds in a sandbox,<br/>no network"]
        D --> E["Runner checks the build"]
        E -->|"tests pass"| F["Claude usually reviews the diff"]
        E -->|"tests fail"| D
        F -->|"BLOCK, up to two fix rounds"| D
    end
    F -->|"PASS"| M["Board merges and checks main"]
    F -->|"still blocked"| O{"I decide"}
    M -.->|"shows up in next night's signals"| A
    classDef me fill:#fde68a,stroke:#b45309,color:#111
    classDef claude fill:#d0dde8,stroke:#1f3a5f,color:#111
    classDef codex fill:#ffd8b0,stroke:#f07c1c,color:#111
    classDef script fill:#eeeeee,stroke:#555,color:#111
    class B,O me
    class C,F claude
    class D,DC codex
    class A,AP,E,M script
```

On [From Specific Rooms](https://fromspecificrooms.substack.com) I write about how to build an AI organisation inside an existing one.
