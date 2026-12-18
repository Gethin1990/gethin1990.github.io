# My Ideal Personal Agent: IoT for Eyes, Ears and Hands, a Small Computer for the Cerebellum, the Cloud for the Brain


My ideal personal agent should have three layers:

> **IoT devices as the eyes, ears and hands; a portable small computer as the cerebellum; the cloud as the brain.**
> The cerebellum can drive the senses and limbs directly, even act on intuition. The brain does the deep thinking.

That sounds like a metaphor, but over the past month I turned it into something I can touch: an ESP32 board with a 480×480 screen, microphone, speaker and camera; a 16GB M4 Mac mini that fits in a bag; and WorkBuddy, resident on the Mac mini, together with cloud models. Three things now happen every day:

- I take the board out, turn on real-time translation, speak Chinese and read English on the screen. If it cannot reach my home LAN, it switches to the public path and keeps working.
- I hold a button and say one sentence. WorkBuddy on the Mac mini in my bag picks up the task, starts working, and streams progress and the result back to the small screen.
- I take a photo and ask "what is this". The image travels with the question into the agent, and it reads the text inside the photo.

A month ago I wrote [Six Things I Built with AI]({{< relref "six-projects-with-ai.en.md" >}}) — the household ledger, Havoc in Heaven, QuantPulse, the long-video pipeline, Scrum-Superagent, and esp-mosaico-vibe. Back then they were six separate projects, some still being cleaned up. Now they are wired into one chain:

> **ESP32 → Mac mini (pack it and go) → WorkBuddy (the conductor) → Scrum-Superagent (multi-agent collaboration) → long video / mini program / game / quant / modeling.**

Say one sentence to the board; the Mac mini you can unplug and carry in a bag catches it; WorkBuddy conducts, breaking the task down and setting acceptance; Scrum-Superagent's agents collaborate to execute; and the result lands in one of five outputs: long video, mini program, game, quant, modeling. This post is about that chain: why three layers, where each boundary sits, how the cost stays controlled, and what still breaks.

## 1. Why three layers, not one

It is easy to fall into one of two extremes: put everything on the device, or throw everything at the cloud. Neither works.

**Everything on the device**: compute, memory and power are not there. An ESP32 cannot even run SenseVoice, let alone a multi-billion-parameter model; asking it to plan, write code or read files is out of the question. The device should only do the "body" work — capture audio, take photos, draw the screen, read buttons.

**Everything in the cloud**: three walls — latency, cost, availability. Subtitles that arrive two seconds late are not subtitles. Paying per token for every sentence, hundreds of times a day, is not sustainable. No network means nothing works at all. And worst of all, putting cloud credentials on a board that can be lost is asking for trouble.

So the only option is layers. To decide where a piece of computation belongs, I ask three questions:

| Question | Layer | Example |
| --- | --- | --- |
| Does it still work if it is 100 ms late? | Cerebellum / device | Segmentation, subtitle rendering, key feedback |
| Does it need to work when the network is down? | Cerebellum | LAN translation, cache hits |
| Does it need long context, multi-step planning, tools? | Brain | WorkBuddy executing a task |
| Is it only capture, look, listen, display? | Eyes, ears, hands | Microphone, camera, screen |

After those three questions the layers fall out naturally:

{{< image src="/images/personal-agent/01-three-layers.svg" width="680" caption="Three layers: the brain thinks deeply, the cerebellum handles reflexes and routing, the eyes/ears/hands sense and present" >}}

## 2. Eyes, ears and hands: the device only does body work

The device is an ESP32 board: a 480×480 screen, a microphone, a speaker, a camera, a few buttons, USB power, small enough to slip into a pocket.

I kept it deliberately dumb:

- **No JSON parsing.** Every device-facing endpoint speaks plain text: `OK\n<id>\n`, `RUNNING` / `DONE`, `PENDING` / `DONE\n<summary>`. The C side does not need a JSON parser, and a whole class of parse crashes disappears.
- **No models, no business logic.** Its job is only: capture 16 kHz mono audio, take photos, draw two lines of text and a few states, report button presses.
- **No hard-coded address.** On boot it broadcasts `WB-DISCOVER` over UDP and uses whoever answers; when the Mac changes networks or the DHCP lease, no reflash is needed.
- **Short status.** The device polls task status every 500 ms, so the status endpoint returns a few words; the full reply goes through another endpoint and can be thousands of characters long.

The board actually runs **two firmware images**, one job each:

- **Real-time translation** (`bilingual_subtitles`): the device is an ear and a screen; speak, and two lines of Chinese and English appear.
- **WorkBuddy remote terminal** (`wb_device`): puts the WorkBuddy task running on the Mac onto this screen — task title, progress, the latest chunk of output. When the agent stops and waits for your decision, the screen lists 1–4 options; pressing the matching button answers straight back into the conversation. Hold to talk to start a task, take a photo to ask with it, pick a group and tap "new session" to create one inside the right folder, and flip the channel on top (ACP / CDP / cloud).

Both images share the same hardware and the same bridge. The device is always just a terminal — screen, buttons, microphone, camera — with no agent inside.

### Why not use a phone as the terminal?

By now someone will ask: a phone can do all of this — why not just build an app?

A phone can do quite a lot: screen, microphone, camera, network, and it is already on you. But a phone is a **general-purpose terminal designed for "a human actively looking at it"**, not a board that can grow new senses:

- **You cannot attach sensors to it.** The phone gives you a fixed set: camera, microphone, IMU, GPS. Try adding temperature/humidity, air quality, light, distance, gas, infrared, soil moisture — either there is no interface, or you go through a dongle, permissions and certifications.
- **It is an attention hub, not an always-on sensor.** A phone wants to light up, unlock, and have you staring at it; it will not sit quietly on a desk sampling all day, and it will not keep watch when you are not looking.
- **It is expensive and personal.** Losing a phone is a disaster; a dev board costs the price of a meal, you do not mind if it breaks, and you can leave it outside to measure the environment.
- **It is easy to carry.** A small board with a screen fits in a pocket or a bag — USB power, ready the moment you turn it on. Pull it out and it is the terminal: no unlocking, no launching an app, no waiting for updates. Your phone is on you too, but you would not leave it on the desk as a permanent pair of eyes.
- **"Eyes and ears" is only the beginning — it also needs a nose and hands.** A real IoT terminal should smell (temperature, humidity, gas, air quality), act (relays, servos, motors, IR blasters, switches), and keep sensing the world (light, distance, posture, sound). That is exactly what the ESP32 offers: GPIO, I2C, SPI, UART and ADC are all there, attach whatever sensor you want; it already has a screen, a microphone and a camera, and it can be stacked.

So I picked the ESP32 not because it beats a phone, but because it is easy to carry and can attach more sensors, growing more possibilities. A phone is "the screen you look down at"; an ESP32 is "the board you leave somewhere and it keeps watching, listening, waiting to be called". The two do not conflict — an app can exist too; but the body of a personal agent should be something that can grow new senses.

{{< image src="/images/personal-agent/03-esp32-subtitles.png" width="360" caption="Live bilingual subtitles on the device screen: Chinese first, English follows" >}}

The board's most common job is real-time translation: you speak, and Chinese and English appear on the screen. The hardware is small. Getting from "it works" to "it works anywhere" did not cost most of its time on the recognition model — it cost time on **deciding which piece of computation runs on which machine**. That is the cerebellum's job.

## 3. The cerebellum: not a smaller brain, but a reflex arc

The cerebellum is a 16GB M4 Mac mini. It is small enough to unplug and drop into a backpack — plugged in at home it is the always-on cerebellum; packed up it travels with you. On it:

- **ASR**: sherpa-onnx SenseVoice on the LAN; the device only captures audio and streams it to the Mac for recognition.
- **Translation**: local Qwen4-35B-A3B by default, switchable to DeepSeek.
- **Local Qwen4-35B-A3B**: 2-bit quantized (~21.8 GB), 4k context, tuned specifically for translation.
- **wb-bridge**: a local HTTP bridge for voice tasks, photos and task status.
- **ACP channel**: turns one sentence from the device into a real WorkBuddy session on the Mac mini.
- **Routing and self-healing**: choose the model by source address, switch translation by link, sleep when idle, wake on demand.

The point of the cerebellum is not "a smaller model". It is **reflex**: actions that complete without waking the brain (the cloud model).

**Translation is a reflex.** A Chinese sentence comes in; segmentation, ASR, translation and rendering all finish locally. Warm latency is about 0.5–1 s (roughly 1 s in balanced mode, about 1.3 s via DeepSeek). The same sentence a second time is a cache hit: 0.00 s.

**Segmentation, correction and caching are reflexes too.** Energy-based VAD, a small domain correction dictionary (ASR mishears like "直点→直连" get fixed in 16 µs per sentence), model selection by source IP (direct hotspot connection pins local Qwen; on the LAN you can pick local or DeepSeek) — none of this needs to ask the cloud.

**"No network" is part of the reflex too.** Prefer the LAN, never auto-switch to the public path, stop retrying after 50 consecutive failures and show ERR on screen — instead of hammering the public endpoint every 20 seconds. A manual link switch brings it back.

The cerebellum also drives the senses directly: which line the translation fills, whether the screen says `LINK LAN` or `LINK CF`, whether a button is tappable, whether the task card reads `RUNNING` or `DONE` — all of it comes from here.

The pit worth remembering from squeezing a 35B model into a 16GB machine is **latency variance**: the same sentence took 0.48 s when fast and 14.5 s when slow — a 30× spread. The cause was neither the model nor queuing. Twenty layers of MoE expert weights are offloaded to system memory; after an idle period the OS evicts them, and the next sentence pays several seconds to pull them back onto the GPU. The fix has two parts: sleep after 10 idle minutes and release ~7 GB; wake on demand (~10 s cold), then warm up in the background through **the exact same path and prompt** — the first sentence drops from 14.8 s to 6.2 s, and everything after is back around 0.5 s.

## 4. The brain: deep thinking

The brain is neither in the device nor in the cerebellum. It is the cloud models: WorkBuddy does planning, reasoning, tool calls and code; DeepSeek / GLM fill in when needed.

In this chain, WorkBuddy plays the **conductor**: it catches one sentence, reads the intent, breaks the work down, sets the acceptance bar, and dispatches to the next link — Scrum-Superagent. The ones doing the actual work are that group of agents: PO writes requirements, Dev implements, QA accepts, SM runs the process; contract, dispatch and acceptance each have mechanical gates, with nobody watching over their shoulders.

But the brain's **entry point** lives in the cerebellum. WorkBuddy, resident on the Mac mini, accepts tasks over ACP (Agent Client Protocol):

```
device ──POST one sentence──> wb-bridge ──ACP──> a real WorkBuddy session
device ──poll every 2 s────> status RUNNING / DONE
device ──fetch result──────> summary / full text
```

There was an important turn here: at first I drove the client window with UI automation. AppleScript was blocked by accessibility permissions, there was no headless entry point, and the whole route was a dead end. Then I switched to ACP: the device submits a sentence, a real WorkBuddy session starts in the background, streaming deltas are queryable in real time, and **no order goes through the UI**.

Why not let the device talk to the cloud brain directly? Three reasons:

1. **Credentials.** Putting a cloud API key on the device is a disaster. ACP's `--auth none` means any local process can execute commands through it, so it binds to `127.0.0.1` only and the port never leaves the machine.
2. **Context.** What the brain operates on — files, commands, the workbench — lives on this Mac mini; the entry belongs here.
3. **Protocol.** ACP is long-lived, streaming, with reverse requests. Plain-text polling is enough for a dev board; there is no reason to make it carry that protocol.

The "eye" connects the same way: the device uploads a JPEG to the cerebellum and gets a photo id. When a question is submitted with that id, the image travels with the prompt as part of the task, and the model calls a vision tool to read it — it correctly identified the `ctrl`, `shift`, `caps lock` and `tab` keycaps on a pink keyboard.

And "what the brain is doing" shows up on the device through that WorkBuddy remote terminal: three lines on the task card — `REQ` what you asked, `RES` the latest output, `STA` the status and elapsed time. When the brain pauses for your choice, the screen lists the options and a button press answers. When it finishes, a completion notice arrives. The device runs no inference at all; it is just the brain's monitor and keyboard in the physical world.

{{< image src="/images/personal-agent/04-device-task.png" width="360" caption="Task card on the device: after one sentence is submitted, WorkBuddy runs and streams status and results back" >}}

## 5. The closed loop: from one sentence to five outputs

{{< image src="/images/personal-agent/02-closed-loop.svg" width="680" caption="The loop: ESP32 (eyes, ears, hands) → Mac mini (pack it and go) → WorkBuddy (conductor) → Scrum-Superagent (multi-agent collaboration) → long video / mini program / game / quant / modeling" >}}

Five links, each with its own job:

- **ESP32 (eyes, ears, hands)**: capture audio, take photos, screen, buttons. It travels with you; say one sentence, take a photo, or read two lines.
- **Mac mini (cerebellum, pack it and go)**: a 16GB mini PC you unplug and drop into a bag. It catches the audio, photos and text from the device, does segmentation, recognition, translation and routing, and turns one sentence into a task; local Qwen, wb-bridge and the ACP channel live on it too.
- **WorkBuddy (the conductor)**: resident on the Mac mini. It reads the intent, breaks the task down, sets acceptance, dispatches the work, and collects the output at the end.
- **Scrum-Superagent (multi-agent collaboration)**: PO / Dev / QA / SM each do their part; contract → dispatch → acceptance, every step behind a mechanical gate, with nobody watching.
- **Outputs**: long video, mini program, game, quant, modeling.

### Where the six things from before sit in the loop

| The six things from before | Where they sit now |
| --- | --- |
| esp-mosaico-vibe | Link 1: the ESP32 eyes, ears and hands (real-time translation + WorkBuddy remote terminal) |
| Scrum-Superagent | Link 4: multi-agent collaboration (PO / Dev / QA / SM) |
| Long-video pipeline | Output: long video |
| Household ledger | Output: mini program |
| Havoc in Heaven | Output: game |
| QuantPulse | Output: quant |

Plus two roles that were not in the earlier post but hold the chain together: **the Mac mini (pack it and go)** is the cerebellum in link 2, and **WorkBuddy** is the conductor in link 3; the output row also gained **modeling**. So the six are no longer six separate projects — they all sit on this chain. I used to have to sit at the computer to push them forward; now I take out the board, say one sentence, the Mac mini in the bag catches it, WorkBuddy breaks the task down, Scrum-Superagent's agents collaborate, and the result comes back to the device screen.

### How this loop turns

Laid out as concrete actions, the personal agent's loop turns like this:

- **On the device**: the translation firmware handles "listen and see"; the WorkBuddy remote terminal handles "ask and answer" — one board, two images, one entry point.
- **Ear**: device captures audio → cerebellum segments / recognizes / translates → two lines on screen (real-time translation).
- **Mouth and ear**: hold to talk → the bridge in the cerebellum → the brain's WorkBuddy executes → summary returns to the screen (voice tasks).
- **Eye**: take a photo → cerebellum stores it → ask with the image → brain reads it → reply (photo understanding).
- **Nerve**: ACP turns "say a sentence" into "a real session is running", not UI automation (ACP channel).
- **Control plane**: the console lets me submit, observe and switch tiers when I am not next to the device (remote console).
- **Local reflex**: Qwen on the cerebellum keeps translation and quick answers independent of the cloud — the offline, shutdown and cost-saving story rests on it (local Qwen).

In one sentence: **see / hear → cerebellum decides → conductor breaks it down → agents collaborate → output returns to the device and the real world → seen / heard again.**

## 6. The cost sheet

"Controllable cost" is not a slogan. Laid out, it looks like this:

| Layer | Runs | Latency | Cost | If it goes down |
| --- | --- | --- | --- | --- |
| Eyes, ears, hands | ESP32 board (screen / mic / speaker / camera) | milliseconds | one-time hardware | Lost when out of power or network |
| Cerebellum | Mac mini 16GB (pack it and go): ASR, translation, local Qwen, wb-bridge, ACP | 0.5–2 s local | electricity | Mac off: public translation still works; WorkBuddy tasks do not |
| Brain | WorkBuddy / DeepSeek / GLM | seconds | subscription / per token | No network: fall back to the cerebellum for reflex actions like translation |

Three rules keep the cost down:

1. **Hardware is one-time**: one dev board plus a mini PC that was already around; no new cloud server.
2. **Anything local is free**: segmentation, ASR, translation and caching all run on the cerebellum at zero marginal cost; the public path is only used when there is no LAN.
3. **The brain is used on demand**: not every sentence wakes the cloud — only tasks that genuinely need deep thinking get submitted.

## 7. Open pits

Having written this much about "done", I should be clear about what is not done — these are the places where the link works but I would not call them stable:

1. **The camera is unreliable at producing frames.** The whole chain — capture → review → ask with image — is connected, and end-to-end tests showed the model reads text in the photo. But the sensor sometimes produces no frame at all (`DQBUF` timeout). The official demo does capture on real hardware, and the app layer already matches its call sequence; it is still intermittent. This is a hardware / BSP issue and the only piece that is "functionally done but not stable".
2. **The network stack can freeze.** After about 23 hours of uptime, Wi-Fi and mDNS froze as a whole: the IP layer went silent and logs stopped, while the UI stayed alive. Preferring the LAN, never auto-switching to the public path and stopping after 50 failures helped, but mDNS remains the most fragile link in the chain.
3. **16GB is tight.** With local Qwen fully on GPU, free memory drops to single-digit percent. Sleep-when-idle and wake-on-demand buy the space back; the first sentence after waking still takes a few seconds (MoE weights reload), and only after warm-up does it return to ~0.5 s.
4. **The cerebellum can be silly.** Local Qwen occasionally turns "translate" into "answer" (rendering "can you answer?" as "Of course, go ahead..."), which needs prompt and tier choices to avoid. DeepSeek is steadier, but it goes through the cloud and costs money.
5. **Relaxing the security boundary is an incident.** ACP binds to `127.0.0.1` only; device endpoints carry a token; the public path is authenticated. These are hard constraints now, not options.

## 8. Closing: the bottleneck is structure, not intelligence

The agent field keeps pushing toward bigger models, more tools, longer context. But a personal agent that actually travels with you and helps at any moment does not bottleneck on model intelligence. It bottlenecks on **structure**: where perception sits, where thinking sits, where action sits, what protocol connects the segments, and which segment can survive without a network.

The value of the three-layer design is not that it is "advanced" — it is that **each layer can be replaced independently**:

- Swap in a better board; the cerebellum does not change.
- Swap in a stronger local model; the brain does not change.
- Swap in a different cloud brain; the device does not change.

As for "intuition" — it is not mysticism, it is a set of **precompiled shortcuts**: segmentation, cache hits, correction, model selection by link, falling back to the LAN. They let the system get through 90% of daily use without waking the brain, which is exactly what pushes latency and cost down.

With this chain turning, it finally felt like a system rather than six projects plus a board. What I want next is for it to do more than reply: let the cerebellum carry more judgment, and let the brain's output land in the physical world — press a switch, play a sentence, send a message.

That is my current understanding of a personal agent: **not a smarter brain, but a body that can leave the house, and a spinal cord that does not ask the brain for permission every time.**

