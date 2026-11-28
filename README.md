# Rob Harris Portfolio

Game developer and engineering leader for 30+ years, from 8-bit consoles to AI agents. I've shipped on console, web, PC, and mobile. I worked at EA, and managed and hired at Accolade, Disney Interactive, Amazon, and Singularity 6. Since 2024 I've been a contractor building games with AI, and building the frameworks, rules, and workflows that let whole teams (designers included) do the same.

[LinkedIn](https://www.linkedin.com/in/rob-harris-0141371)

## Recent Work (2024–present)

* **[Road Trip Solitaire](https://www.yahoo.com/games/play/solitaire)** on Yahoo Games: Technical Lead and Programmer. Klondike with a metagame layer, plus a winnable-deal system that simulates 50 seeded deals per hand and deals a winnable one instantly.
* **Blackjack Breaker** on Yahoo Games: Tech Lead, supporting the Game Designer and Art Lead with Claude Code.
* **ESG**: my declarative animation and scripting engine (Java → ActionScript → Unity → React/TypeScript), now with physics, multi-LLM support, and in-browser Debug Tools. A test harness and learning curriculum let AI write ESG scripts that are checked against known results. See the [engine reference](esg-reference/README.md), [sample scripts](sample-scripts), [demo menu](http://worldflyingclub.com/esg/2025/), and [more demos](https://easystreetgames.com/).
* **Stratum**: a rapid-prototyping framework with a layered rules hierarchy. Designers with no coding background push game variations through AI-checked quality gates to reviewers on their own.
* **Beat Survivor migration** for a new startup: Claude broke the design doc into Linear issues, AI agents worked them, and all six PRs passed their first test in one morning. It had been planned for a month later.

## How I Review Agent Output

I check agent work against its source: does every requirement, entry, and test case have a matching result, and does the build or harness pass? Once, an agent reported a docs sync as complete when it had only covered part of the source. The summary looked right, and diffing it against the source turned up the missing entries. Now every sync ends with the agent listing each source entry, diffing it against the target, and reporting the count checked, and no change counts as done until the build or typecheck passes.

## Articles

### AI Enhanced Teams (2026)

* [Five Months Is a Long Time in AI](linkedin-articles/2026-fall/Five%20Months%20Is%20a%20Long%20Time%20in%20AI.md) ([on LinkedIn](https://www.linkedin.com/pulse/five-months-long-time-ai-rob-harris-crkvc/))

### AI Enhanced Teams (2025)

* [Can AI Be Part of a Development Team?](linkedin-articles/week-1/Can%20AI%20Be%20Part%20of%20a%20Development%20Team.md)
  * [Game Architecture Notation System](linkedin-articles/week-1/notation-spec.md)
* [How Can We Make AI Remember?](linkedin-articles/week-2/How%20Can%20We%20Make%20AI%20Remember.md)
  * [Chat With Memory](linkedin-articles/week-2/Chat%20With%20Memory.md)
  * [Chat With Reference Material](linkedin-articles/week-2/Chat%20With%20Reference%20Material.md)
  * [Agents With Memory](linkedin-articles/week-2/Agents%20With%20Memory.md)
