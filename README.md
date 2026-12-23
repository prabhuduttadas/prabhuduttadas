I lead Data & AI inside a German industrial company. I build small apps with AI agents, as an experiment. I want to learn first-hand how work will change and which parts will stay.

## How I build

Agents write most of the code. I spent a long time on their constraints: languages, test commands and rules, in layered instruction files. Agents are getting better.

Every night agents gather signals and rank proposals by impact, speed, evidence and cost. A signal is anything that could become work: a new feature, a fragile data pipeline, a robustness gap, a failed check, a new idea. In the morning I pick one card, if I think it could make things three times better. Each extra build would be one more change to review.

Two agents run headless on my laptop. Claude writes the cards and reviews the pull requests. Codex builds what’s on each card in a sandbox without network access. A separate runner tests the changes; once the review passes, the board merges them.

## What I learnt

### December 2026

1. **I am still the bottleneck.**
   I started measuring where the cards spend their time. Most of it, as it turns out, is spent waiting for me. I’m trying a few ways to let earlier decisions set precedents so that similar changes can go through without me. Every time I relax an approval rule, I tighten a check.

2. **3× outcomes are not enough.**
   Optimising the flow of work also changes which work gets to flow. When every card has to promise a 3× improvement, research, design, data modelling, technical debt, guardrails and reliability get starved. Each now gets its own intervention, and soon its own measure.

### Before that

1. **The bar is 3×.**
   Agents score the work for impact. I pick a card only if it removes a whole step or a kind of failure.

**Impact = Frequency × Severity × Leverage**

| | 🔴 5 | 🟠 4 | 🟡 3 | 🟢 2 | ⚪ 1 |
|:--|:-:|:-:|:-:|:-:|:-:|
| **Frequency** | every session | daily | weekly | monthly | rarely |
| **Severity** | data loss | dead end | extra steps | friction | cosmetic |
| **Leverage** | – | – | **removes a step or failure** | moves one job | polish |

Each app also has a 3× index: fewer actions for its core jobs, more places they work, no silent failures. Every new build will be measured against it. A whole new app is my judgement.

2. **Fewer agents, fewer collisions.**
   I ran several builds and several review workers in parallel, the extra reviewers to handle overflow. The builds kept colliding. Now I run two builds and two reviews. The whole process, my own review included, runs much more smoothly.

3. **I work a few flight levels up.**
   The board works at the level of the card. It splits the work into cards. It writes, builds, reviews and checks them. It holds more detail than I could. I work one level up, often higher still. I need the board to tell me what needs my attention.

4. **Notes for two readers.**
   My notes live in Obsidian, in plain Markdown. I write them for myself and for agents. Raw sources stay as they came. Every note says what it is and what it is for. Agents file new sources and look for broken links and orphans. I started with a memory server. Now a few plain files replace it, and agents read them at the start of every session.

5. **Pace to the budget.**
   I work within the weekly limits of both Codex and Claude. My builds are paced across the week.

On [From Specific Rooms](https://fromspecificrooms.substack.com) I write about how to build an AI organisation inside an existing one.
