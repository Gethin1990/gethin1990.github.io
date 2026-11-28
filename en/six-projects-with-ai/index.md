# Six Things I Built With AI — the Hard Part Was Never the Code

During this time I have built six things with AI: a WeChat mini program that tracks our household assets, *Havoc in Heaven* ported from Unity into a WeChat mini game, a self-hosted AI quant platform, a long-video pipeline for 60-second-plus vertical shorts, a Scrum framework in which PO / Dev / QA / SM agents run themselves, and an AIoT board on an ESP32.

They share no technical common ground whatsoever — the mini program is JavaScript, the quant platform is Python, the game is C#, the firmware is C, the video line is Python plus Node plus a pile of ComfyUI workflow JSON, and the multi-agent framework is Python plus a pile of YAML and SQL. I also leaned on a lot of AI tooling — codex, WorkBuddy, VS Code Copilot — and a fair amount of agent-related knowledge. The only thing they share: **AI wrote the bulk of the implementation, and I was the one setting boundaries, checking work, and cleaning up the mess.**

This is not a scorecard. Somewhere in the first draft I realised the interesting question is not "what can AI do" — that gets refreshed every few months, so writing it down is pointless. The interesting question is this:

> When writing code no longer consumes my time, where does that time actually go?

The answer is judgment. **When AI can do everything, what you need most is restraint.**

For each project I will cover only three things: what it was trying to solve, which decision saved it, and where it fell over. Every number below was measured in the repos and live databases, not estimated.

## 1. The whole picture


| Project             | In one line                                                                     | Stack                                                                               | Status                   |
| --------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | -------------------------- |
| Household Ledger    | Household asset bookkeeping; web prototype first, then ported to a mini program | Single-file HTML prototype → native mini program + CloudBase Run (Node 20) + MySQL | Published                |
| Havoc in Heaven     | Survivor-like Unity game (Monkey King theme), ported to a WeChat mini game      | Tuanjie Engine 1.9.3 + WeixinMiniGame + cnb.cool                                    | Device testing           |
| QuantPulse          | Self-hosted AI quant platform, research to live trading in one chain            | Python 3.12 + PG 18 + Redis 8 + Vue 3                                               | Running, personal use    |
| Long-video pipeline | 60-second vertical short: H3 shoots it, Remotion sets the type, a human edits   | ComfyUI + H3 + TTS/ACE-Step + Remotion 4                                            | Running, swaps by format |
| Scrum-Superagent    | A Scrum framework where PO / Dev / QA / SM agents govern themselves             | Python + SQLite + Octop                                                             | Internal test            |
| esp-mosaico-vibe    | An ESP32 AIoT board designed for coding agents                                  | ESP-IDF + ESP-GSP + ESP32-S31                                                       | Internal test            |

## 2. Household Ledger: ship something usable, then port something portable

How much money is there, in which accounts, how much is liquid versus locked up for three years, and what does the total become in RMB when the exchange rate moves — Excel can do the arithmetic, but it cannot be glanced at on a phone, and family members who never touch a computer cannot use it at all.

**The first version was not a mini program. It was a single-file HTML page**: 3,073 lines, zero external dependencies, double-click and it opens. **And its purpose was never purely bookkeeping — it was a probe into what shape of collaboration with AI actually works.**

The reasoning was practical. A mini program needs an AppID, device preview, a cloud environment, and a review queue — none of which you need in order to answer "is this thing even pleasant to use." The prototype had exactly one goal: **use it myself for a week and see whether I open it a second time.**

The data format got frozen at the same moment: one CSV, with a self-describing header, openable in Excel, exported right back in.

```text
#资产台账数据 v1
#可用 Excel / 表格软件打开查看或修改，改完用「导入数据文件」导回本工作台
```

That constraint looks casual. It is actually the foundation of the whole design: **the data is the single source of truth; the program is just one view of it.** Change the client, the language, the framework — the data does not move.

After a week and a half, with the data model and interactions confirmed, I started porting it into a mini program: six pages (overview, accounts, rates, institutions, data, login) plus a custom tab bar, 54 source files. The rule for the port was **"new shell, same core"** — multi-section CSV → in-memory state → subscription broadcast → serialised persistence, moved over verbatim. Only the rendering layer changed.

Going to a mini program forced a backend for the first time, so I laid down three constraints while I was there:

1. **Data lives locally first.** No network, a dead cloud service, or me not opening the app for months — the ledger must still be complete.
2. **The cloud does exactly three things**: identify the user (whoami), read/write the whole file, fetch exchange rates. Not one thing more.
3. **No custom domain, no ICP filing, no token system.** All the complexity saved goes into the data model.

The cloud database is one table:

```sql
ledger(openid VARCHAR(64) PRIMARY KEY, csv MEDIUMTEXT, name, avatar, updated_at)
```

The entire CSV is overwritten atomically with `ON DUPLICATE KEY UPDATE`. This looks crude — no schema design, no relational modelling, no ORM. That is precisely the point: **the data model has exactly one truth, "a CSV", so conflicts degrade into overwrites and sync degrades into a single PUT.**

Both versions are still alive, and both earn their keep: the web version on the desktop, because it is fast and I can edit the file directly; the mini program when I am out, because it is glanceable. **The real value of prototyping is not the money saved — it is splitting "should we build this" from "how do we build this."** The first version only has to answer the first question and does not pay for the second. Go straight at the mini program and the account system plus cloud environment will eat two weeks before you have verified whether you would open the thing twice.

{{< image src="/images/ai-six-projects/01-household-ledger-qr.jpg" caption="Household Ledger mini program — scan to try" width="320" >}}

The pitfalls were concrete:

{{< admonition warning "A canvas will sit on top of your custom tab bar" >}}
The overview page's charts were drawn on a `canvas`. In a mini program `canvas` is a native component, always on the top layer, so the custom tab bar got covered outright. `cover-view` did not help either. The eventual fix was to render the chart as an **SVG data URI used as a background image** — which turned "wrestling with the rendering layer" into "drawing a picture."
{{< /admonition >}}

Then a strategic pitfall: the mini program backend started on WeChat Cloud Development, and two weeks in I discovered **a test AppID cannot use cloud services at all.** That is not a technical problem, it is a "you did not read the account model" problem. The whole backend moved to CloudBase Run (Node 20 slim, Express on port 80). Which is also why "the cloud does exactly three things" became a hard constraint — moving house once hurts enough; I did not want to do it twice.

## 3. Havoc in Heaven: a WeChat mini game

The protagonist is the same monkey, unlocked across four stages of his life (Stone Monkey, Wukong, Keeper of Horses, Great Sage Equal to Heaven, each with a passive); the weapons are the golden cudgel, the fiery golden eyes, the peaches of immortality; the enemies are heavenly troops, the scenery the cloud seas of the Heavenly Palace. There was one goal: **get it running inside a WeChat mini game.**

{{< image src="/images/ai-six-projects/02-havoc-in-heaven.jpg" caption="Havoc in Heaven, on-device test (stage 3)" width="360" >}}

The engine is not stock Unity but Tuanjie Engine 1.9.3 (Unity `2022.3.62t11`), because it ships a WeixinMiniGame build module. 91 C# scripts, URP, the new Input System, Cinemachine with PixelPerfectCamera (AssetsPPU 18 / 135×270).

The chain is: switch platform in the editor → convert to mini game (Emscripten compiles IL2CPP to wasm) → preview and upload via the WeChat DevTools `cli.bat`.

Day one hit a hard fact: **the "convert to mini game" step cannot be scripted.** It invokes `WeixinMiniGamePlayerBuildProgram.exe`, which needs .NET 6 and must be triggered from inside the editor. So `ci/build_wechat.ps1` can only own the part after export — preview, upload, subpackage checks. I wanted a one-command build driven by AI; the first step broke, and it degraded to "a human clicks once, the script takes the second half."

AI's role on this chain is clear: it can dump the error, the stack, and the relevant config keys in one pass, and it can write thirty asset scripts; but it does not know what a real device looks like. Every pitfall below only surfaces on hardware or in an export artefact — and the place an error message points to is almost never where the truth lives.

Three of them:

{{< admonition warning "Three configs telling three stories, symptom: the WASM crashes" >}}
It crashes at launch, `memory access out of bounds`, stack frozen at `DrawSplashScreen → ApplyPass`. The root cause is not in the code: ProjectSettings says the graphics API is OpenGLES3/WebGL2, but Build Profile and MiniGameConfig both carry `Webgl2=0` (i.e. WebGL1). Two configs say 1, one says 0, last writer wins — and the GUI only ever writes Build Profile. So AI fixes one place, another overwrites it, and you get several rounds of "fixed" followed by another crash. The resolution was to unify on `Webgl2=1`, drop debug symbols, raise WASM initial memory 32→256MB, `TOTAL_MEMORY` 256→512MB, `MemorySize` 256→512MB, and disable the splash screen.
{{< /admonition >}}

The second was a rejected upload: `80051 source size 15234KB exceed max limit 4MB`. The main package was 15MB, nearly four times the cap. The culprit was `BGM.wav`, 12.5MB, bundled whole into the first package — `assetLoadType=0` on export (assets inline). Setting it to 1 (assets via CDN / subpackage), then setting the BGM's `loadType` to Compressed In Memory and turning off `preloadAudioData`. **Two configs to change again**: `MiniGameConfig.asset` and Build Profile.

The third is the most game-development-shaped: the character would not move. Two unrelated root causes stacked on top of each other —

1. `PlayerInput` had no Input Actions asset bound at all, so `OnMove(InputValue)` always received `(0,0)`. Creating the `.inputactions` file has a counter-intuitive detail: every binding's `groups` must be left empty, otherwise the control scheme never activates and the parsed control count is 0. And a WeChat mini game has no keyboard, so once it walks on desktop you still have to add a touch joystick.
2. The spawn point was embedded inside a non-trigger `TilemapCollider2D` and physically stuck, making `MovePosition` a no-op. All four ground colliders became `isTrigger` — which is what "the ground is a floor, it should not block people" always meant.

More expensive than all three was "the background disappeared," because it lied to me for two full days:

{{< admonition danger "It looks like lost assets; it is actually an overridden camera" >}}
The grass rendered nowhere, leaving only the camera's pale blue clear colour. Round one of diagnosis said Tilemap baking or corrupted assets — and every asset turned out fine. The truth: Cinemachine's Virtual Camera had `m_Lens.OrthographicSize` at 19.5, and the Brain copies it onto the main camera every frame — the 7.8 sitting in the main camera's Inspector did nothing. 19.5 means a 39-unit view height while the whole ground plane is 40×40, so any widescreen aspect necessarily exposes the edge. Setting it to 7.5, aligned with PixelPerfectCamera, fixed it. Along the way I replaced ground tiling ("a 20×20 Area trigger following the player") with infinite tiling in `LateUpdate` via `Mathf.Repeat(offset+20,40)-20` — the original approach was doomed at any aspect ratio above 1.33.
{{< /admonition >}}

Then a textbook performance pitfall: the BGM stutters when a newly unlocked character triggers a popup. Three causes stacked — `AchiveManager` synchronously reads `PlayerPrefs` in `LateUpdate` every frame; the popup's first activation makes the dynamic font rasterise glyphs and rebuild its atlas on the spot; and `Player.FixedUpdate` runs `Debug.Log(transform.position)` every physics frame, inflating Editor.log to 482KB. None of these is "written wrong." Each is "doing something every frame that should not happen every frame," and every individual line looks reasonable — which is exactly the fingerprint AI leaves behind.

The asset line, by contrast, is where AI is happiest: thirty-odd scripts under `ci/` doing generation, slicing and patching — reflowing character walk cycles, filling alpha holes, making ankles opaque, prop icons, joysticks, ground tiles, sprite downsampling. One-off, batchable, and cheap to re-run when wrong.

Current state: `Assets` is 40MB, the Windows build 122MB, the mini game export 115MB (so subpackaging is unavoidable); the repo moved from GitHub to cnb.cool (push needs username and password); Windows packaging hangs off a CI branch. Device testing continues, and I will not oversell it — this is the only one of the six I dare not call "working."

## 4. QuantPulse: a personal quant platform, 58 tools handed to an AI

This is the biggest of the six. Self-hosted, open-source AI quant platform: research → generate a Python strategy → backtest → paper/live → monitoring.

Measured numbers (v5.6.1):

- Backend: 545 `.py` files, 197,228 lines, 46 route modules;
- **58** MCP tools, covering everything from quotes and backtests to order placement, closing positions, and emergency stop;
- 57 built-in technical factors plus 8 fundamental ones, with TA-Lib's full function set and Qlib feature families bolted on;
- 12 official Strategy API V2 templates (single MA, double MA, turtle, MACD+KDJ, SuperTrend, momentum TopN, …);
- Mobile client: Vue 3 + Vant + klinecharts + Pyodide.

{{< image src="/images/ai-six-projects/03-quantpulse-mobile.jpg" caption="QuantPulse mobile — strategy centre" width="720" >}}

What matters here is not the feature count but that **it designed "what AI may touch" into an explicit tool surface.** The 58 tools are not a pile — each one is an action AI is permitted to take, and each tool's parameters are that action's legal boundary. AI does not need to understand the system; it needs to know which tools exist and what each one eats. That is far more reliable than asking it to read 200,000 lines.

The real pitfall:

{{< admonition danger "On macOS a strategy sandbox cannot set a memory limit" >}}
`RLIMIT_AS` / `RLIMIT_DATA` / `RLIMIT_RSS` all raise `ValueError: current limit exceeds maximum limit` on macOS. So when backtesting locally, the sandbox cannot cap its own memory — one runaway loop can eat the machine. Locally it degraded to a parent-process fallback.
{{< /admonition >}}

That one hit me harder than it hit the project: **"safety boundary" is a thing that holds in documentation and not necessarily on an operating system.** AI writes to the documentation with total confidence, because it has no experience of "this syscall gets rejected on this machine." Neither did I — when reviewing, I checked that code setting a limit existed, never that the limit took effect, until a runaway strategy filled memory and I found it had been silently degrading all along.

This is also the project where I chase upstream permanently, with a 29KB `LOCAL_DIVERGENCE.md` recording every local customisation. That is not neatness, it is **leaving my future self a map of "where I differ from everyone else"** — more on that later.

## 5. Long-video pipeline: the human's job is saying "this one's no good"

The previous projects build a thing. This one is closer to running a film crew. The goal is modest: a 60-second-plus vertical short with picture, sound, and subtitles all in place.

My first instinct was to hand as much as possible to models. A few rounds in, I understood the problem was not that they did badly — it was that once they finished, I still had to look at every take. If I am the one looking anyway, better to carve out the judgment up front.

So the line is divided by **controllability**, not by how advanced the tool is:


| What                                               | Who                                  | Why                                                                     |
| ---------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------- |
| Live-action-feeling performance, motion, lighting  | Local MiniMax H3 (ComfyUI)           | Code cannot draw it, only generate it — the price is uncontrollability |
| Title cards, charts, character diagrams, subtitles | Remotion                             | Fully controllable; change a word, re-render in tens of seconds         |
| Reference images, first frames, prop art           | Local image models                   | Give H3 a stable starting point                                         |
| Dialogue, SFX, score                               | Local TTS / ACE-Step / Music3 / YuE2 | Delivered as separate stems, so they can be offset and re-ordered       |

WorkBuddy's role on this line is not writing code; it is the crew: writing the script, breaking down shots, estimating duration from dialogue, assembling prompts, running batches, extracting frames, filling the acceptance sheet. It does not draw a single frame, but it decides who draws which one.

H3 is the one uncontrollable segment, so it gets the most rules. The machine is an RTX 3070 with 8GB, and I capped a segment at **12 seconds**. That is not the card's limit; it is mine — past 12 seconds both the error rate and the rework cost jump a step, and whether a 60-second film is six segments or ten matters far less to the viewer than ten redos. One segment holds one shot, and shot length is computed from dialogue first: four Chinese characters per second, plus a few tenths of a second of air.

**That 12 is not something the model told me. It only executes — fast and obedient.** It is excellent at carrying a rule to the end, but someone has to write the rule.

What I call the "action/dialogue split" is one skeleton with two personalities: a single LoRA trunk switched by bypass into two combinations — action adds the motion and speed layers, dialogue swaps in a realism-leaning set. The names come from pain: dialogue fears the plastic look — blown highlights, waxy skin, theatrical expressions; action fears mush — fast motion smeared into a blur, characters deforming. Neither set came from tuning; both came from A/B after A/B. **And the judgment "this one's gone plastic" was mine, start to finish.**

Where it genuinely beats me is the work nobody wants: queue a dozen shots, extract frames automatically afterwards, recompute the timeline from dialogue length, log every submission's parameters and artefacts into one table. Tedious, high-volume, precision-demanding. AI barely errs at that.

Where it fails is different: **it cannot tell "worse" from "different."** Ask it to compare two versions and it will always produce a paragraph in which both sides have merit. Once I judged a change worse and wanted a rollback; it replied that the two options had complementary strengths and suggested choosing per requirements. That sentence is correct and useless — whether a film is good needs someone watching the picture and saying no. That someone cannot be it.

Metrics are the same problem. The QC script reported a 26% character error rate across the track, which reads like catastrophe, and following the number leads straight to "synthesis failed, rebuild it." I listened word by word: all eleven lines were in the right order — the recognition model was emitting traditional characters plus homophones. In the same report sat an unremarkable pitch-instability flag with ugly numbers that my ears could in fact hear. **Metrics are clues, not conclusions. Treating a clue as a conclusion is the most human-looking mistake I have seen AI make.**

Then there is cleaning up. The time never goes into making it run; it goes into the corners nobody owns after it runs: a patch that must be reapplied per environment version; two snapshots inside one config where editing one equals editing neither; two features that each work alone and crash together without leaving a log. None of this reaches documentation, because it does not belong to the project — it belongs to **the current state of this machine.**

Every time AI changes environment it zeroes that state and then tells me, innocently, that it should work now. So I keep a list, and what is on it is not features but "things that must be pasted back after a reinstall." I wrote the list, and only I know what to add to it.

Back to boundaries. The segment count is my call too, not a calculation: ten segments means nine joins and a picture that degrades segment by segment; six means only five seams, but longer segments and more risk per segment. That is not an optimum, it is the less painful of two uncomfortable options, chosen for fewer redos.

Remotion is an entirely different way of working. Take the 60-second *Little Horse Crosses the River*: eleven lines of dialogue synthesised to audio first to get real durations, then the script compiled into scene files, then Remotion rendering 1,840 frames at 30fps, 1080×1440, 61.32 seconds. Every frame is a code-drawn component, so "change an expression" or "shift the bubble three notches" is a one-number edit and a re-render of tens of seconds.

The acceptance criterion on this line becomes timing: eleven lines with zero drift, 47 seconds of speech, 1.5 seconds of head padding, 3.88 seconds of tail. The same template later went straight into an IELTS piece and a QQQ piece with only the script and palette changed — not one component touched. That is what "reproducible" actually looks like: not that it runs, but that it runs again on a different subject.

{{< image src="/images/ai-six-projects/04-long-video-pipeline.jpg" caption="Long-video pipeline: nine story beats, per-shot artefacts, and a preview (Little Horse Crosses the River)" width="760" >}}

Sound is the easiest part to let go: dialogue through local TTS, SFX and score generated separately, aligned per line, then mixed. It lacks the "something is off and I cannot say what" problem that picture has — volume, duration, and silence are all countable.

So what this production line taught me is not how to generate video but **where boundaries come from.** Twelve seconds, six segments, one variable at a time — none of these is optimal; each is an acceptance-testable solution bought with my own patience. If it can be written as code, do not hand it to a model; if it can only be generated, fence it in with a budget. The former saves money, time, and stays reproducible; the latter cannot buy certainty with any graphics card — only a person sitting in front of a screen, frame by frame, saying this one works and this one does not.

## 6. Scrum-Superagent: letting agents govern the team

This is the project I have been most invested in lately, and the only one where "AI is doing AI's work."

[mp.weixin.qq.com/s/UsGA7Li6_PzyqCtuGCRdwg](https://mp.weixin.qq.com/s/UsGA7Li6_PzyqCtuGCRdwg)

Positioning: a self-hosted Scrum control plane. Three-level queues (Story / Sprint / Task), mechanical DoR / DoD gates, dual owner approval, a dispatcher, shadow scoring from a Router, a wait-dimension watchdog. Four role agents: PO, Dev, QA (verifier), SM, plus two bypasses.

Measured numbers:

- `src/scrum/`: 41 `.py` files, 29,732 lines, plus 335 lines of `schema.sql`;
- 906 tests green, mypy clean across 41 files;
- The real board database: 18 tables, story 8 / task 24 / sprint 1 / event_log 4,490 / dod_check 1,114;
- Ports: 8099 board + UI + RPC, 8088 agent platform, 8098 gateway self-healing.

{{< image src="/images/ai-six-projects/05-scrum-board.png" caption="Scrum board: decision view and process observation" width="760" >}}

{{< image src="/images/ai-six-projects/06-scrum-owner.jpg" caption="Owner view: stories, artefacts and acceptance" width="760" >}}

It was split out from Octop's `src/octop/scrum/`; Octop itself is Tencent Cloud's open-source multi-user, multi-agent assistant (Python 3.12, MIT). I wrote it a 43-claim design alignment report, annotating each claim as designed / implemented / verified.

The core of this project is not "multi-agent." It is **turning uncertainty into observable mechanical gates.**

The canonical example. QA has a banned-token checker that decides whether a deliverable still contains placeholders (`TODO`, `FIXME`, `lorem ipsum`). It false-positived twice in a row, claiming the artefact contained placeholders. Digging in: the checker had treated its own constant `_PLACEHOLDER_TOKENS` — a tuple of strings — as evidence that a placeholder appeared in the output.

That is the classic error AI makes when writing a checker: **it puts "the checking rule" and "the text being checked" on the same plane.** The fix was not a patch but a layer: tokenize first, and only let STRING and COMMENT tokens participate as text. 822 passed → 836 passed.

That gave me a judgment about the whole project: **in a multi-agent system, agents arguing is not the problem; an untrustworthy gate is.** A gate that false-positives is worse than no gate, because agents learn to route around it in order to pass. So most of my effort here went not into prompts, not into orchestration, but into "making every verdict reproducible."

There is one red line I set for myself: **during autonomy validation I do exactly four things** — create the card, approve the contract, approve added scope, final acceptance — and I am read-only throughout. If any step got a human nudge, the run is void. Because "a human just helped a little" destroys the meaning of the whole exercise, and AI is exceptionally good at creating the illusion of "you did not need to step in" when you already had.

## 7. ESP32: letting AI touch hardware

The last one drags AI out of pure software into the physical world.

The board is from Espressif's Mosaico line, announced 2026-08-19, with a clear pitch: **a dev board designed for coding agents**, supporting multi-board assembly. The chip is an ESP32-S31 — dual-core 32-bit RISC-V at 320MHz, 512KB SRAM, 16MB in-package PSRAM, 16MB SPI NOR plus 128MB SPI NAND, gigabit Ethernet MAC, hardware JPEG codec.

What runs on it today is a real-time bilingual subtitle display: `app_subtitle.c` at 338 lines, a relay at `:8890` over SSE, a ring queue of depth 4, 400ms retry on failure.

{{< image src="/images/ai-six-projects/07-esp32-subtitles.png" caption="Real-time bilingual subtitles on the ESP32 display" width="400" >}}

The stack is ESP-IDF (pinned to a specific commit, `set-target esp32s31`) + ESP-GSP 1.5.1 (JSON-declarative UI, AOT compiled) + ESP-Iris (workspace / OTA) + Raylib Lite. Peripherals: 480×480 CO5300 QSPI LCD with TE tear-control, BMI270 six-axis IMU, dual BMM150 magnetometers (addresses 0x11 / 0x12), BQ27220 fuel gauge.

I deliberately shaped the code as "composition root plus one-way dependencies": `main/main.c` only assembles, logic lives in four components — `app_display / app_subtitle / app_voice_cmd / app_wifi` — and dependencies may only run `main → app_* → ESP-GSP/BSP`, never backwards. **That constraint is for the AI, not for people.** Allow a back-reference and AI will write "initialise WiFi" once in each of three directions, leaving you with three initialisations stepping on each other.

The pitfalls are hardware-grade and very real:

{{< admonition failure "V1.0 and V1.2 swapped their pin definitions" >}}
`LCD_RST` and `LCD_SCL` are swapped between V1.0 and V1.2 (GPIO42 ↔ GPIO44), and the I2C bus was re-split as well. Flash the wrong version's firmware and you get a black screen or a total peripheral blackout.
{{< /admonition >}}

One more: initialising the microphone together with local wake words fails; the WiFi / TLS / small-allocation buffers must be moved into PSRAM for it to be stable.

The biggest shock of the hardware project: **in software the cost of "wrong, so change it" approaches zero; in hardware it does not.** In software AI can try ten times; in hardware a wrong attempt means a cooked board, a courier, and a reflash. So here AI's value shifts from "fast iteration" to "fast enumeration" — have it list every plausible cause, then fix once, properly.

## 8. The barrier that collapsed is "can", not "right"

Writing this out, I noticed that although the six share no technology, I was doing the same thing in all of them. Conclusion first:

> **AI collapsed the barrier to "can it be built." It did not lower the barrier to "is it right" by an inch.**

In two years, a lot of things I wanted to build and could not — a household asset system, a quant platform, a one-minute film, firmware on a dev board — became feasible. But once you actually ship, you find the time is not going into code at all. AI writes the code; your time goes into answering three questions:

1. **Is what it produced what I asked for?** Without an acceptance criterion, more output is just "the appearance of progress."
2. **Where may it touch, and where may it not?** With fuzzy boundaries, AI improvises exactly where you are not looking — and improvises very reasonably.
3. **When it drifts, how do I pull it back?** With goals, constraints, and feedback — not by rewriting the prompt over and over.

None of those answers lives in code; they live in engineering thinking and method. So I prefer to describe my own role as two things.

**One: guiding the thinking.** AI does not lack execution; it lacks "why this way." It will not make trade-offs for you: local-first or cloud-first, hand this shot to a model or just write it as code, work around this pitfall or accept it. Those calls must come from a human, and must be stated precisely enough that AI can execute them and you can verify them.

**Two: subtraction.** This one was forced on me: AI's errors are quiet. They sit in the layer you did not look at. So the structure has to be reduced to "impossible to misread" — one less abstraction, one less pattern, one less place to guess. A boundary does not weaken AI's capability; it makes its mistakes visible at the moment they happen.

In one sentence: **AI pushed the cost of "doing" very low, so "thinking it through" became the only cost left. And that, AI cannot do for you.**

The four points below are how this looked across the six projects.

### 1. AI's output ceiling is your acceptance ceiling

Not the prompt's ceiling — the acceptance one. Say "make it cleaner" and you get what it considers clean, with no grounds to object. Say "no new file over 200 lines, no new dependencies, tests must be green, no new mypy warnings" and it straightens out immediately.

The Household Ledger's "the cloud does exactly three things," the video pipeline's "12 seconds per segment, one shot per segment," Scrum-Superagent's 906 tests, the ESP32's one-way dependencies — all the same move: **translate taste into rules.** Taste cannot be delegated. Rules can.

### 2. Boundaries come before capability

Every design that survived in these six is a design that "made the variable part tiny":

- Household Ledger: the data is one CSV, the cloud is one table;
- QuantPulse: AI's capability boundary is 58 tools, not the whole codebase;
- Long video: change one variable at a time, freeze everything else;
- ESP32: exactly one dependency direction.

The common thread: they all make errors conspicuous. **A good boundary does not limit you — it makes AI's mistakes visible the instant they occur.**

### 3. The expensive part is not writing code, it is making facts verifiable

I wrote Scrum-Superagent's 43-claim alignment report, kept QuantPulse's 29KB divergence log, kept the Household Ledger's architecture analysis — all of which felt like overhead at the time, and all of which are the only basis I have for judging whether AI is lying to me.

AI has an unpleasant property: **it is superb at generating "the appearance of progress."** A passing test may just have a wrong assertion; a working feature may just have taken the mock branch. So "verifiable" matters an order of magnitude more than "implemented."

My habit now: before anything gets built, write down how I will prove it works, then let AI start. Do it in the other order and you will almost certainly redo it.

### 4. Judgment is the one thing you cannot outsource

"Guiding the thinking" is not an attitude; it is a specific call at a specific moment. Across these six, AI wrote roughly 70–90% of the code, but every decision that determined a project's fate was mine:

- Should the Household Ledger have a cloud at all — yes, but only for three things;
- What to do when the quant sandbox fails on macOS — degrade to a parent-process fallback, not pretend it works;
- Split 60 seconds into ten segments or six — six, preferring to re-order shots over four extra joins;
- Should the false-positiving gate be loosened — no, fix the checker;
- Should the ESP32's dependency direction be a little looser — no.

None of those fits in a prompt. They come from "I know where this will hurt."

## 9. If you want to work this way too

Three pieces of advice, all extracted from pain:

1. **Write the acceptance before the requirement.** Not formal test cases — one sentence: "under what conditions do I admit this works." If you cannot write it, you have not thought it through, and letting AI start now only produces more code to read.
2. **Give AI a project structure that is "impossible to misread."** One less abstraction, one less pattern, one less "elegant" wrapper. Your goal is that it makes no mistakes, not that it looks professional.
3. **Keep a list of "where this differs from everyone else" for each project.** Whether it is upstream divergence, hardware revision differences, or design trade-offs. You will need it in three months, and you will thank yourself.

## Last

People ask whether building with AI means "you just describe it and it appears."

No. Three of these six I am still cleaning up, and one I dare not call working. AI made "zero to running" unprecedentedly fast, and made "running to trustworthy" unprecedentedly important — because it is so fast you do not have time to doubt it.

What actually changed is not how much I can build, but that **everything I build must first answer "how do I know it is right."**

AI cannot answer that question for me.

---

*Numbers are measured snapshots from each project's repo and live database (August–November 2026). Some projects are still evolving, so the figures will change.*

