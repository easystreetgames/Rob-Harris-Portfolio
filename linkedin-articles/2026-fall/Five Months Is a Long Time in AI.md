# Five Months Is a Long Time in AI

A game migration I had planned for November was finished in one Sunday morning.

I'd reserved the whole month for it. On a Sunday I sat down to scope the migration for a rhythm game, and by lunch it was done, and every phase passed its first test. A teammate ran a regression pass, and the results came back the next day. The building took a morning; checking it took a day. The November plan was out of date weeks before November arrived.

That's been the story of this year. Some things I budget in months now take days. In the spring I spent a few months researching how I actually work with AI, and it turned up four patterns. Five months later, all four are still true. All four have also moved.

---

## Where This Started

Last year's series began with a simple question: *can AI be part of a development team?* I gave virtual teammates personas and watched them invent a notation system for game logic. Then I went after memory: chats that remembered past conversations, and a reference system to teach an AI my custom scripting language.

That was the discovery phase. The question was *what can this thing do?*

This spring the question became *how do I think alongside it?* I went back through a year of solo, contract, and team projects (most of it built in Claude Code and Cursor), had an AI interview me about each one, and looked for what was repeated. Four patterns did:

- **Expanded Possibility Space**: cheap building changes what you'd even consider building.
- **Vocabulary Negotiation**: shared terms decide how well a session goes.
- **Understanding Over Output**: you still have to understand what AI produces.
- **Guardrails as Enablers**: constraints let people outside engineering build with confidence.

Since then, one force has pushed on all four: AI started doing the middle of the work, meaning the code, the iterations, and the routine changes.

---

## Expanded Possibility Space: Experiments Became Infrastructure

In the spring, this pattern was about experiments. I needed physics for an animation project, and instead of researching engines for a week and committing to one, I tried three in a weekend and picked the one that felt right from actually building with it. On a contract game, I needed guaranteed winnable solitaire deals, and AI built a heuristics engine that tests a run of seeds and picks a winner instantly. When trying things gets cheap, you stop asking "which option should I research?" and start asking "why not try them all?"

When I talked these patterns through with colleagues over the summer, this was the one that resonated most. Everyone had a version of "I built a thing I never would have built."

Mine is an image cropping tool.

A designer on one of my projects prepares trivia images for a live daily game. Every day, they opened each image in Photoshop, cropped it by hand, and exported it. The files came out larger than they needed to be. It was a chore, but a tolerable one. Nobody would have assigned an engineer to fix it, because the tool would have taken too long to build.

This time it took one prompt and a few refinements. The tool crops the images *and* compresses the JPGs, so the output is smaller than what Photoshop was producing. The designer uses it every day.

That's the movement. The cropping tool isn't an experiment or a prototype. It's part of how a live game ships its daily content. The experiments have become **infrastructure**.

It's not a one-off, either. I also built myself an index card tool that saves to local storage and a personal online database, so my cards follow me across devices. It's small and personal, and it wouldn't have existed two years ago. The bar for "worth building" has dropped so far that tiny, single-purpose tools now just appear, and then they stick around.

---

## Vocabulary Negotiation: Settled Before the Session

The spring finding was that the words you pick decide how well a session goes. When I started a prototyping framework, I needed names for a base game and the variations branching off it. Instead of inventing my own terms, I borrowed them from biology's classification system. The AI already understood the inheritance and the classification. I wasn't teaching it new concepts. I was picking vocabulary it already spoke. Invent your own terms and you pay a tax. When the AI rephrases your idea in different words, adopt them, because it's telling you what it's fluent in.

That still holds. What moved is *when* the vocabulary gets settled.

AI now writes a lot of our Jira and Linear issues. Anyone on the team can do it: a producer, a designer, an engineer. You point the AI at a chat, a doc, a bug report, or a meeting transcript, and it drafts the issues. A person reviews them, then feeds each one to its own coding session.

The Sunday migration started this way. The designer had prepared a document, and I had Claude break it into Linear issues. Those issues ran the morning.

They tend to be better than the ones people write. They're more thorough, better structured, and more cross-referenced to related issues. When the plan shifts partway through, one update sweep refreshes them all. When a branch starts from a well-written issue, there's much less confusion over terms. The negotiation used to happen inside the coding session, one rephrased prompt at a time. Now much of it happens *before* the session, in the issue. By the time anyone opens an editor, the dialect is already agreed on.

---

## Guardrails as Enablers: From People Approving to Systems Enforcing

The spring version of this pattern came out of a failure. My music partner isn't a programmer, and the first time we tried to integrate his site with my game apps, it went badly. The AI had built him something that looked like web pages but was really a React app, and he couldn't tell the difference. So we drew lanes. HTML and CSS are his. JavaScript is mine. Rules files flag anything that crosses the line. The constraints became the enabler: he contributes confidently because the system catches what he can't see.

That still holds. A prototyping framework I built was about to onboard its first designers when I finished the research. Its rules are layered, from rules that apply everywhere down to rules for a single variation, and designers have saved review prompts that check their work against them. The onboarding worked very well. Designers now have a quick way to push new prototypes and get them in front of reviewers.

What moved is the human checkpoints in the middle.

AI output arrives faster than people can approve it. I now run my Claude Code sessions in auto mode, because clicking the approve button over and over got tiresome. In auto mode, Claude checks each action itself and blocks risky ones, and my rules files and test harnesses check the work. It has worked well so far. I've also heard, secondhand, of teams that skip pull requests (PRs) entirely or let AI approve them. I haven't seen it myself, but it's where the same pressure leads when you push it further.

That relieves the review load. It also removes the human guardrails, on the bet that automated ones will catch what people used to. So how good are the automated ones?

- **Linters and unit tests** help, but they're not flawless.
- **Rules files** help, but they can get misread.
- **AI review** can be useful, but it can also follow misleading comments or false assumptions. That's the same bad context that misled the AI that wrote the code in the first place.

So where do people still keep control? High-level architecture is still reviewed by people. Production releases still have a manual step. Human review is concentrating at the **ends**: architecture at the front, release at the back. Machines hold the middle (the code, the iterations, the routine changes), and they hold it imperfectly.

I'm not calling that a failure, and I'm not calling it solved. It's a trade we're making under load. Which raises the question of who stands at those ends, and what they need to know.

---

## New Pattern: Be the Architect

The spring finding on understanding was blunt: AI amplifies the capability to produce, but it doesn't replace the need to comprehend. The music partner story was the evidence. A black box is dangerous for integration and maintenance. Draw your lines around what you can explain.

Then I asked myself an honest question about the cropping tool. If it broke tomorrow, what would I do?

I'd have AI fix it. Fixing it myself would take a lot longer.

That's a production tool, used daily, whose maintenance path runs through AI rather than through my understanding of the code. By my own spring standard, that's a black box.

I'm not alone. Many of my fellow coders say they haven't written code in months. They feed product changes to the AI, then review the code and the results. Testing frameworks are starting to handle regression checks, so verifying results is getting more automated too.

So Understanding Over Output didn't break. It moved **up a level**. Understanding used to mean understanding the code. Now it means understanding the *result*: knowing what correct looks like, how to check it, and whether the fix actually fixed it.

My own scripting language is the clearest case. Last year's reference system got an AI writing it. This September it finally started writing it reliably, and the prompt wasn't what changed. I built a test harness plus a learning curriculum: nearly 40 short lessons, each isolating one feature of the language, each checked against a known result. The AI also keeps a log of what it has figured out, and the next session reads it first. The AI writes, the harness verifies, and I decide what correct means.

There's a part you still own, though. **We still have to be the architect.**

On a recent game, a designer added animations. They looked great. Then QA reported a performance problem. The cause wasn't visible from the design side. An engineer stepped in and directed the AI to fix it. The engineer didn't hand-code the fix, but they understood the system well enough to know where to point.

That's the new shape of understanding. You don't have to have written it. You do have to understand it well enough to aim the AI that did. It's also the guardrails escalation path working the way it should: the designer contributed, crossed into territory with engineering consequences, and someone who could see the whole system stepped in. The designer shipped something good, and QA and engineering caught what design couldn't see.

This is who stands at the ends. The architect decides the shape up front and signs off on what ships at the back. Once you stop writing the code yourself, the job comes down to three verbs: **understand** the system well enough to know where the parts are, **direct** the AI at the right one, and **verify** that the result is correct. That's also the answer if you're worried about looking replaceable. The typing was never the scarce part.

If you're early in your career, be prepared for the technology to keep changing. Learn the underlying principles, because they evolve more slowly than the tools and trends.

---

## New Pattern: Humans on the Critical Path

On a recent contract, the team moved to more agentic development, and the volume of PRs jumped. The code was getting written faster. It wasn't getting reviewed any faster.

AI speed creates chaos for reviewers at every level: code reviews, design iterations, regression testing. More output means more to review, more versions to react to, and more changes to verify.

AI didn't just expose the slow parts of a project. It flooded them. Doc prep, debugging, and feature development all run at an accelerated pace now, especially when there's solid source material to work from. My Sunday migration is the extreme case, but the direction isn't rare. The building isn't what we wait on anymore. We wait on the **human stops**: reviews, decisions, people's schedules, human testing, approval cycles, and creative iterations.

There's no single bottleneck. They all add up, and each one is a place where AI-speed work sits waiting at human speed.

Creative iteration is the least obvious one. The AI can produce another version in minutes, but people still need time to look at it, discuss it, and decide. A faster draft doesn't make a faster decision.

Even the AI's own communication adds load. AI-written comments on issues, in chat, and on PRs tie things together with better detail, but better written isn't shorter. They get long fast, and people stop reading. Communication has gone up in quality and up in volume, and it lands on the same overloaded people.

Reviewers can't keep up, so review gets automated, so guardrails move to machines, unless someone decides on purpose where people stay.

### Old Skills, New Urgency

If the humans are the critical path, the skills that matter most right now are surprisingly old ones: **time management and critical path analysis**, backed by good communication and scheduling tools.

This is an honest gap on my own teams. Our project planning loosely notes dependencies, but nobody charts who's waiting on whom, and for how long. That's exactly where the bottlenecks are. It's the obvious next step, and we haven't taken it yet.

On the personal side, I've changed how I pick work. Ranking my own tasks and setting myself deadlines mostly added pressure, and month-sized plans kept going out of date anyway. What actually helped was knowing what's waiting on whom. So I've moved to a variation of kanban. My list is now just **In Progress / Ready / Waiting On / Someday**, and I pull work using three filters:

1. **Ready**: it isn't blocked, and I have what I need.
2. **Impactful**: it moves something that matters.
3. **Focusable**: I can actually give it my attention *right now*.

The third filter is the new one. Most to-do systems ask whether work is ready and whether it matters. When AI can run the implementation in an afternoon, what decides whether anything gets done is often whether *I* have the energy to direct it, review it, and make the calls. So I pull by energy. A real step on something I can focus on beats staring at a top priority I can't, and progress on any front turns out to be satisfying.

---

## The Next Prediction

Five months, and every pattern moved. Experiments became infrastructure. Vocabulary moved into the issue. Guardrails moved to machines, with people at the ends. Understanding became being the architect. And the work now waits on people.

So here's what I think comes next: **managing the human side of the work**. That means our attention, our dependencies, and our energy.

If you want one thing to try, it depends on where you sit. On your own, try the three filters for a week and notice what you pull. If you lead a team, add a shared Waiting On column like the one in my list, note who each item is waiting on, and keep it for a single sprint. Then decide, on purpose, where human approval stays: architecture, release, somewhere else. Otherwise it quietly wears away one approval click at a time.

And since five months was enough to move everything I found in the spring, here are three predictions to check against:

1. People's time will stay the scarcest part of the process. **Managing attention and dependencies will become a skill teams name and train for**, not something left to chance.
2. **The human ends will get heavier.** As less of the middle gets reviewed by people, architecture and release reviews will carry more weight, and teams will need people who can do them well.
3. **"Who maintains all these?" will become a real question.** Small tools built for one job will keep multiplying, and someone will have to own them.

I'll check back in. Probably sooner than I planned.
