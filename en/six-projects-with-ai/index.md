# Six Things I Built With AI — the Hard Part Was Never the Code

During this time I have built six things with AI: a WeChat mini program that tracks our household assets, a WeChat mini game about the Monkey King, a self-hosted AI quant platform, a long-video pipeline for 60-second vertical shorts, a Scrum framework in which PO / Dev / QA / SM agents run themselves, and a development board you can actually hold.

They share no technical common ground whatsoever — one is a mini program inside a phone, one is a side-scrolling game inside a game engine, one is a quant system running on a server, one is a video line, one is a multi-agent framework, and the last one is a circuit board. I leaned on plenty of AI tooling too — codex, WorkBuddy, VS Code Copilot — and picked up a fair amount of agent knowledge along the way. The only thing they share: **AI wrote the bulk of the implementation, and I was the one setting boundaries, checking the work, and cleaning up the mess.**

This is not a scorecard. Somewhere in the first draft I realised the interesting question is not "what can AI do" — that gets refreshed every few months, so writing it down is pointless. The interesting question is this:

> When writing code no longer consumes my time, where does that time actually go?

The answer is judgment. **When AI can do everything, what you need most is restraint.**

For each project I will cover only three things: what it was trying to solve, which decision saved it, and where it fell over — especially the places that looked finished and were not.

## 1. The whole picture


| Project             | In one line                                                                      | Status                   |
| --------------------- | ---------------------------------------------------------------------------------- | -------------------------- |
| Household Ledger    | Household asset bookkeeping; web prototype first, then ported to a mini program  | Published                |
| Havoc in Heaven     | Survivor-like game (Monkey King theme), moved from Unity into a WeChat mini game | Device testing           |
| QuantPulse          | Self-hosted AI quant platform, research to live trading in one chain             | Running, personal use    |
| Long-video pipeline | 60-second vertical short: models shoot it, code sets the type, a human edits     | Running, swaps by format |
| Scrum-Superagent    | A Scrum framework where PO / Dev / QA / SM agents govern themselves              | Internal test            |
| esp-mosaico-vibe    | A development board designed for coding agents — one you can hold               | Internal test            |

## 2. Household Ledger: ship something usable, then port something portable

How much money is there, in which accounts, how much is liquid versus locked up for three years, and what does the total become in RMB when the exchange rate moves — Excel can do the arithmetic, but it cannot be glanced at on a phone, and family members who never touch a computer cannot use it at all.

**The first version was not a mini program. It was a single web page you could double-click open.** Its purpose was not only bookkeeping — it was a probe into what shape of collaboration with AI actually works.

The reasoning was practical. A mini program needs an account, device preview, a cloud environment, and a review queue — none of which you need in order to answer "is this thing even pleasant to use." The prototype had exactly one goal: **use it myself for a week and see whether I open it a second time.**

The data format got frozen at the same moment: one spreadsheet file with a self-describing header, openable in Excel, exported right back in. That constraint looks casual; it is the foundation of the whole design: **the data is the single source of truth, the program is just one view of it.** Change the client, the language, the framework — the data does not move.

After a week and a half, with the data model and the interactions confirmed, I started porting it into a mini program. The rule for the port was **"new shell, same core"** — reading, syncing and persisting moved over verbatim; only the interface changed.

Going to a mini program forced a backend for the first time, so I laid down three constraints while I was there:

1. **Data lives locally first.** No network, a dead cloud service, or me not opening the app for months — the ledger must still be complete.
2. **The cloud does exactly three things**: identify the user, store the whole ledger, fetch exchange rates. Not one thing more.
3. **No custom domain, no filing, no login system.** All the complexity saved goes into the data model.

The cloud holds one row: whose ledger, the whole content, a name, an avatar, a timestamp. Every save overwrites the lot. That looks crude — no schema, no relational modelling. That is precisely the point: **there is exactly one truth, "the ledger", so conflicts degrade into overwrites and sync degrades into a single save.**

Both versions are still alive and both earn their keep: the web version on the desktop, because it is fast and I can edit the file directly; the mini program when I am out, because it is glanceable. **The real value of prototyping is not the money saved — it is splitting "should we build this" from "how do we build this."** The first version only has to answer the first question. Go straight at the mini program and the account system plus the cloud environment will eat two weeks before you have verified whether you would open the thing twice.

{{< image src="/images/ai-six-projects/01-household-ledger-qr.jpg" caption="Household Ledger mini program — scan to try" width="320" >}}

The pitfalls were concrete:

**A chart would cover the bottom navigation.** The overview page needed an asset chart; the moment it was drawn, the custom tab bar vanished — graphics like that always float on the top layer in a mini program and cannot be pushed down. A few workarounds failed. The eventual fix was crude: **draw the chart as a picture.** One move turned "wrestling with the rendering layer" into "drawing a picture."

**Another cost me two weeks for nothing.** The backend started on WeChat's own cloud offering, and two weeks in I discovered **a test account cannot use cloud services at all.** Not a technical problem — a "you did not read the account model" problem. The whole backend moved once. Moving house once hurts enough, which is why "the cloud does exactly three things" later became a hard constraint.

## 3. Havoc in Heaven: moving a game into WeChat

The protagonist is the same monkey, unlocked across four stages of his life (Stone Monkey, Wukong, Keeper of Horses, Great Sage Equal to Heaven, each with a passive); the weapons are the golden cudgel, the fiery golden eyes, the peaches of immortality; the enemies are heavenly troops, the scenery the cloud seas of the Heavenly Palace. There was one goal: **get it running inside a WeChat mini game.**

{{< image src="/images/ai-six-projects/02-havoc-in-heaven.jpg" caption="Havoc in Heaven, on-device test (stage 3)" width="360" >}}

The hard part was never the code. It was the move. **A game that runs, and a game that runs on someone else's phone, are two different things.**

Day one hit a hard fact: **exporting the mini game requires a human click.** I wanted AI to produce a build from the command line; the very first step broke — that step can only be triggered from inside the editor, and no script can reach it. So it degraded to "a human clicks once, the script takes the second half."

AI's role on this chain is clear: it can dump the error, the stack and every related config in one pass, and it can write dozens of asset scripts; but it does not know what a real device looks like. Every pitfall below only surfaces on hardware or in an export artefact — **where an error message points is almost never where the truth lives.**

**The first: it crashes at launch.** A memory error, the stack frozen on a screen-initialisation line. The code was fine: the same "which graphics interface to use" setting was written into three different configs, two saying the new one and one saying the old, and the last writer wins. So AI fixes one, another overwrites it — several rounds of "fixed" followed by another crash. Unifying all three is what finally started it.

**The second: the upload is rejected for size.** The main package was nearly four times the cap. The culprit was a background music track bundled whole into the first package — it should have been loaded over the network. Fixing it meant editing a second config, because the same switch lives in two places.

**The third is the most game-development-shaped: the character would not move.** Two unrelated causes stacked — the input was never wired up, so it always received "not moving"; and the spawn point sat inside a solid floor and was physically stuck in place. Once it walked, it still needed an on-screen joystick, because a phone has no keyboard.

**More expensive than all three was "the background disappeared," because it lied to me for two full days.**

The grass rendered nowhere, leaving only the camera's pale blue backdrop. Round one said the map assets were broken; every asset turned out fine. The truth was another camera component overwriting the main camera's field of view every frame — the number I kept editing in the main camera did nothing. The view was pulled so wide that the ground could not fill it, so any widescreen aspect exposed the edge. Setting it back to a pixel-aligned value fixed it.

**Then a textbook performance pitfall:** the music stutters when a newly unlocked character triggers a popup. Three causes stacked — reading a setting every frame that should never be read every frame, generating glyphs on the spot the first time a panel appears, and writing a position into the log every frame. None of these is "written wrong." Each is "doing something every frame that should not happen every frame," and every individual line looks reasonable — which is exactly the fingerprint AI leaves behind.

The asset line, by contrast, is where AI is happiest: dozens of scripts doing generation, slicing, hole-filling, reflowing, downsampling. One-off, batchable, cheap to re-run when wrong.

Current state: the package is far over the mini game cap, so subpackaging is mandatory; the repo has moved house once; the build script hangs off an automated branch. Device testing continues, and I will not oversell it — **this is the only one of the six I dare not call "working."**

## 4. QuantPulse: changed is not the same as in effect

This is the biggest of the six. A self-hosted quant platform: AI picks stocks, writes strategies, backtests them, then connects to paper and live trading. What I actually use is the phone app — a dozen-odd screens and seventy-odd thousand lines, built line by line with AI.

{{< image src="/images/ai-six-projects/03-quantpulse-mobile.jpg" caption="QuantPulse mobile — strategy centre" width="720" >}}

Building features for a phone is fast with AI. The screens look right, the interactions flow, and it feels almost done.

The problem is that a phone gives you two signals: **a number and a status.** On a desktop you can read logs, inspect processes, query the database. On a phone you have only these two — and both are written by the app itself. Whatever it says is what you get.

So it has two ways to lie.

**The first: the number is fake.** There is a "total budget" setting. You change it, the hint underneath changes with it, and it looks like it took. But when orders are actually placed, the program uses a different, hard-coded value — whatever you typed, it spends the whole account. The screen is right; the money did not move.

**The second: the status is fake.** A strategy shows "running", the light is green, and it looks like work is happening. In fact it fails in the background once an hour and has never placed a single order. Worse, when it fails the app shows you a string of English — you cannot read it, so you never learn it has not moved at all.

Neither of these looks like "broken": nothing is red, the number is moving, the light is green. They simply did not take effect — and they have no intention of telling you.

So when I accept a feature on a phone, I stop looking at the screen and ask one question: **how do you prove it did?**

An order that actually went out. A record whose timestamp lines up. A balance that actually changed. If you can produce one of those, it happened.

This is the part of the AI bill nobody itemises: **it made building cheap and left proving it to you.** And the interface is the thing it is best at — which makes the interface the last thing you should trust.

## 5. Long-video pipeline: the human's job is saying "this one's no good"

The previous projects build a thing. This one is closer to running a film crew. The goal is modest: a 60-second vertical short with picture, sound and subtitles all in place.

My first instinct was to hand as much as possible to models. A few rounds in, I understood the problem was not that they did badly — it was that once they finished, I still had to look at every take. If I am the one looking anyway, better to carve out the judgment up front.

So the line is divided by **controllability**, not by how advanced the tool is:


| What                                               | Who                        | Why                                                               |
| ---------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------- |
| Live-action-feeling performance, motion, lighting  | Local video model          | Cannot be drawn, only generated — the price is uncontrollability |
| Title cards, charts, character diagrams, subtitles | Code rendering             | Fully controllable; change a word, re-render in tens of seconds   |
| Reference images, first frames, prop art           | Local image models         | Give the video a stable starting point                            |
| Dialogue, SFX, score                               | Local speech, music models | Delivered as separate stems, so they can be offset and re-ordered |

AI's role on this line is not writing code; it is the crew: writing the script, breaking down shots, estimating duration from dialogue, assembling prompts, running batches, extracting frames, filling the acceptance sheet. It does not draw a single frame, but it decides who draws which one.

Video generation is the one uncontrollable segment, so it gets the most rules. The machine has 8GB of VRAM, and I capped a segment at **12 seconds**. That is not the card's limit; it is mine — past 12 seconds both the error rate and the rework cost jump a step, and whether a 60-second film is six segments or ten matters far less to the viewer than ten redos. One segment holds one shot, and shot length is computed from dialogue first: four Chinese characters per second, plus a few tenths of a second of air.

**That 12 is not something the model told me. It only executes — fast and obedient.** It is excellent at carrying a rule to the end, but someone has to write the rule.

What I call the "action/dialogue split" is one skeleton with two personalities: action wants motion and speed, dialogue wants realism and skin. The names come from pain: dialogue fears the plastic look — blown highlights, waxy skin, theatrical expressions; action fears mush — fast motion smeared into a blur, characters deforming. Neither came from tuning; both came from comparison after comparison. **And the judgment "this one's gone plastic" was mine, start to finish.**

Where it genuinely beats me is the work nobody wants: queue a dozen shots, extract frames automatically afterwards, recompute the timeline from dialogue length, log every run's parameters and artefacts into one table. Tedious, high-volume, precision-demanding. AI barely errs at that.

Where it fails is different: **it cannot tell "worse" from "different."** Ask it to compare two versions and it will always produce a paragraph in which both sides have merit. Once I judged a change worse and wanted a rollback; it replied that the two options had complementary strengths and suggested choosing per requirements. That sentence is correct and useless — whether a film is good needs someone watching the picture and saying no. That someone cannot be it.

Metrics are the same problem. The QC report put the subtitle error rate above twenty percent, which reads like catastrophe, and following the number leads straight to "synthesis failed, rebuild it." I listened word by word: all eleven lines were in the right order — the recognition model was mixing in traditional characters and homophones. In the same report sat an unremarkable pitch-instability flag with ugly numbers that my ears could in fact hear. **Metrics are clues, not conclusions. Treating a clue as a conclusion is the most human-looking mistake I have seen AI make.**

Then there is cleaning up. The time never goes into making it run; it goes into the corners nobody owns afterwards: a patch that must be reapplied per environment version; two snapshots inside one config where editing one equals editing neither; two features that each work alone and crash together without leaving a log. None of this reaches documentation, because it does not belong to the project — it belongs to **the current state of this machine.**

Every time AI changes environment it zeroes that state and then tells me, innocently, that it should work now. So I keep a list, and what is on it is not features but "things that must be pasted back after a reinstall." I wrote the list, and only I know what to add to it.

Back to boundaries. The segment count is my call too, not a calculation: ten segments means nine joins and a picture that degrades segment by segment; six means only five seams, but longer segments and more risk per segment. That is not an optimum, it is the less painful of two uncomfortable options, chosen for fewer redos.

Title cards and subtitles are an entirely different way of working. Take the 60-second *Little Horse Crosses the River*: eleven lines of dialogue synthesised to audio first to get real durations, then the script compiled into scenes, then code rendered into a single film. Every frame is drawn by code, so "change an expression" or "shift the bubble three notches" is a one-number edit and a re-render of tens of seconds.

The acceptance criterion on this line becomes timing: eleven lines with nothing missing, speech and picture with zero drift, a beat of air at the head and a clean ending. The same template later went straight onto two other subjects with only the script and palette changed — not one component touched. That is what "reproducible" actually looks like: **not that it runs, but that it runs again on a different subject.**

{{< image src="/images/ai-six-projects/04-long-video-pipeline.jpg" caption="Long-video pipeline: nine story beats, per-shot artefacts, and a preview (Little Horse Crosses the River)" width="760" >}}

Sound is the easiest part to let go: dialogue, SFX and score generated separately, aligned per line, then mixed. It lacks the "something is off and I cannot say what" problem that picture has — volume, duration and silence are all countable.

So what this production line taught me is not how to generate video but **where boundaries come from.** Twelve seconds, six segments, one variable at a time — none of these is optimal; each is an acceptance-testable solution bought with my own patience. If it can be written as code, do not hand it to a model; if it can only be generated, fence it in with a budget. The former saves money, time, and stays reproducible; the latter cannot buy certainty with any graphics card — only a person sitting in front of a screen, frame by frame, saying this one works and this one does not.

## 6. Scrum-Superagent: letting agents govern the team

This is the project I have been most invested in lately, and the only one where "AI is doing AI's work."

[mp.weixin.qq.com/s/UsGA7Li6_PzyqCtuGCRdwg](https://mp.weixin.qq.com/s/UsGA7Li6_PzyqCtuGCRdwg)

Positioning: a self-hosted Scrum control plane. Three-level queues (Story / Sprint / Task), mechanical "may we start" and "is it done" gates, a dispatcher, a watchdog. Four role agents: PO, Dev, QA (acceptance), SM, plus two bypasses.

{{< image src="/images/ai-six-projects/05-scrum-board.png" caption="Scrum board: decision view and process observation" width="760" >}}

{{< image src="/images/ai-six-projects/06-scrum-owner.jpg" caption="Owner view: stories, artefacts and acceptance" width="760" >}}

It was split out from Octop's Scrum module; Octop itself is Tencent Cloud's open-source multi-user, multi-agent assistant. I wrote it a forty-three-claim design alignment report, annotating each claim as designed / implemented / verified.

The core of this project is not "multi-agent." It is **turning uncertainty into observable mechanical gates.**

The canonical example. QA has a checker that decides whether a deliverable still contains placeholders like "TODO" or "to be filled in". It false-positived twice in a row, claiming the artefact contained placeholders. Digging in: **the checker had treated its own list of placeholder words as artefact content** — it was checking itself.

That is the classic error AI makes when writing a checker: **it puts "the checking rule" and "the text being checked" on the same plane.** The fix was not a patch but a layer: split the code into words first, and only check what sits inside strings and comments.

That gave me a judgment about the whole project: **in a multi-agent system, agents arguing is not the problem; an untrustworthy gate is.** A gate that false-positives is worse than no gate, because agents learn to route around it in order to pass. So most of my effort here went not into prompts, not into orchestration, but into "making every verdict reproducible."

There is one red line I set for myself: **during autonomy validation I do exactly four things** — create the card, approve the contract, approve added scope, final acceptance — and I am read-only throughout. If any step got a human nudge, the run is void. Because "a human just helped a little" destroys the meaning of the whole exercise, and AI is exceptionally good at creating the illusion of "you did not need to step in" when you already had.

## 7. ESP32: letting AI touch hardware

The last one drags AI out of pure software into the physical world.

The board is **designed for coding agents**, and supports multi-board assembly: dual core, on-board memory, a small square screen, a microphone, and enough to run a full networking and voice chain.

What runs on it today is a real-time bilingual subtitle: the screen shows the original line on one side and the translation on the other, audio pushed from a phone or a computer, latency under a sentence.

{{< image src="/images/ai-six-projects/07-esp32-subtitles.png" caption="Real-time bilingual subtitles on the ESP32 display" width="400" >}}

I deliberately shaped the code as "one assembly entry plus one-way dependencies": the entry only wires modules together, logic lives in four blocks — screen, subtitles, voice, networking — and dependencies may only run one way, never backwards. **That constraint is for the AI, not for people.** Allow a back-reference and AI will write "initialise networking" once in each of three directions, leaving you with three initialisations stepping on each other.

The pitfalls are hardware-grade, and none of them live in the code:

**One: the same board, two revisions, two pins in opposite places.** The screen's reset and clock lines are swapped between the old revision and the new one. So neither pin can be a fixed constant — at startup the program has to ask the board which revision it is, then pick the matching set. **Hardware does not hand you one configuration that is always right. It hands you two branches that are both real.**

**Two: initialising the microphone together with the local wake word fails.** Internal memory has already been eaten by small allocations plus networking and crypto buffers, leaving no contiguous block for the audio DMA. The fix is to move those small allocations and buffers to external memory and keep the scarce internal memory for what must be DMA'd. It looks like "the microphone driver is broken"; it is actually "someone else took the memory first."

What separates hardware from software is not difficulty but the cost of feedback. In software a wrong attempt costs one line and one rerun; in hardware it costs a reflash, a rewire, and sometimes a wait. So on this project the way I use AI shifted from "fast iteration" to "enumerate once": have it list every plausible cause, then fix it in one pass.

## 8. The barrier that collapsed is "can", not "right"

Writing this out, I noticed that although the six share no technology, I was doing the same thing in all of them. Conclusion first:

> **AI collapsed the barrier to "can it be built." It did not lower the barrier to "is it right" by an inch.**

A lot of things I once wanted to build and could not — a household asset system, a quant platform, a one-minute film, firmware on a dev board — have become feasible. But once you actually ship, you find the time is not going into code at all. AI writes the code; your time goes into answering three questions:

1. **Is what it produced what I asked for?** Without an acceptance criterion, more output is just "the appearance of progress."
2. **Where may it touch, and where may it not?** With fuzzy boundaries, AI improvises exactly where you are not looking — and improvises very reasonably.
3. **When it drifts, how do I pull it back?** With goals, constraints, and feedback — not by rewriting the prompt over and over.

People will ask: I do not know what I want when I raise the request, so are these three questions just talk? Fair point — when I open my mouth I usually have nothing but a vague dissatisfaction.

And in that state the easiest mistake is to let AI start immediately. It will certainly hand you something plausible, and that something will make you believe the direction is settled.

The cheaper order is to talk first: describe the dissatisfaction, ask for a few possible approaches, and only say "not that one, that one is closer." What comes out need not be complete — only two things: **a rough outline, and one sentence of acceptance criteria you can judge against.** With those two in hand you start, and only then does AI stop making the decisions for you.

Scrum-Superagent turns this into a process: before any work starts there is a "are we ready" gate, and a fuzzy story is not allowed to begin; before starting, what will be done and how it counts as done is written into a contract both sides accept, and a human signs off; only then is work dispatched. **It is not guarding against AI being lazy. It is guarding against a human starting before thinking.**

None of those answers lives in code; they live in engineering thinking and method. So I prefer to describe my own role as two things.

**One: guiding the thinking.** AI does not lack execution; it lacks "why this way." It will not make trade-offs for you: local-first or cloud-first, hand this shot to a model or just write it as code, work around this pitfall or accept it. Those calls must come from a human, and must be stated precisely enough that AI can execute them and you can verify them.

**Two: subtraction.** This one was forced on me: AI's errors are quiet. They sit in the layer you did not look at. So the structure has to be reduced to "impossible to misread" — one less abstraction, one less pattern, one less place to guess. A boundary does not weaken AI's capability; it makes its mistakes visible at the moment they happen.

In one sentence: **AI pushed the cost of "doing" very low, so "thinking it through" became the only cost left. And that, AI cannot do for you.**

The four points below are how this looked across the six projects.

### 1. AI's output ceiling is your acceptance ceiling

Not the prompt's ceiling — the acceptance one. Say "make it cleaner" and you get what it considers clean, with no grounds to object. Say "no new file over 200 lines, no new dependencies, tests must be green, no new mypy warnings" and it straightens out immediately.

The Household Ledger's "the cloud does exactly three things," the video pipeline's "12 seconds per segment, one shot per segment," Scrum-Superagent's few hundred tests, the ESP32's one-way dependencies — all the same move: **translate taste into rules.** Taste cannot be delegated. Rules can.

### 2. Boundaries come before capability

Every design that survived in these six is a design that "made the variable part tiny":

- Household Ledger: the data is one spreadsheet file, the cloud is one row;
- Long video: change one variable at a time, freeze everything else;
- ESP32: exactly one dependency direction.

The common thread: they all make errors conspicuous. **A good boundary does not limit you — it makes AI's mistakes visible the instant they occur.**

### 3. The expensive part is not writing code, it is making facts verifiable

I wrote Scrum-Superagent's forty-three-claim alignment report, kept a divergence log for QuantPulse recording where it differs from upstream, kept the Household Ledger's architecture analysis — all of which felt like overhead at the time, and all of which are the only basis I have for judging whether AI is lying to me.

AI has an unpleasant property: **it is superb at generating "the appearance of progress."** A passing test may just have a wrong assertion; a working feature may just have taken the mock branch. So "verifiable" matters an order of magnitude more than "implemented."

My habit now: before anything gets built, write down how I will prove it works, then let AI start. Do it in the other order and you will almost certainly redo it.

### 4. Judgment is the one thing you cannot outsource

"Guiding the thinking" is not an attitude; it is a specific call at a specific moment. Across these six, AI wrote roughly 70–90% of the code, but every decision that determined a project's fate was mine:

- Should the Household Ledger have a cloud at all — yes, but only for three things;
- When the mobile "total budget" was only a label while the money went somewhere else — trust the path that moves money, fix the UI, not the wording;
- Split 60 seconds into ten segments or six — six, preferring to re-order shots over four extra joins;
- Should the false-positiving gate be loosened — no, fix the checker;
- Should the ESP32's dependency direction be a little looser — no.

None of those fits in a prompt. They come from "I know where this will hurt."

## 9. If you want to work this way too

Three pieces of advice, all extracted from pain:

1. **Write the acceptance before the requirement.** Not formal test cases — one sentence: "under what conditions do I admit this works." If you cannot write it, you have not thought it through — so talk the outline out with AI first; talking is not building. Just do not start writing code before you know what done means.
2. **Give AI a project structure that is "impossible to misread."** One less abstraction, one less pattern, one less "elegant" wrapper. Your goal is that it makes no mistakes, not that it looks professional.
3. **Keep a list of "where this differs from everyone else" for each project.** Whether it is upstream divergence, hardware revision differences, or design trade-offs. You will need it in three months, and you will thank yourself.

## Last

People ask whether building with AI means "you just describe it and it appears."

No. Three of these six I am still cleaning up, and one I dare not call working. AI made "zero to running" unprecedentedly fast, and made "running to trustworthy" unprecedentedly important — because it is so fast you do not have time to doubt it.

What actually changed is not how much I can build, but that everything I build now has to answer one question first: how do I know it is right.

AI cannot answer that question. It can only sit with me through one attempt after another, turning "I think it's right" into "I can prove it's right."

---

*Technical implementation is deliberately left out and simplified; written in November 2026, and some projects are still moving.*

