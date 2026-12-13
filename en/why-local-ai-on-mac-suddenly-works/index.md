# Why Local AI on Mac Suddenly Works: One Napkin Formula Debunks '4x Faster'

Last night I pulled an old video out of my browsing history and found only "this video is gone". The title I remembered: *Why Local AI on Mac Suddenly Works? 16 GB, 64 GB, 256 GB, Explained*. The Bilibili repost is gone for good, but the title was a literal back-translation and led straight to the source:

> [Why Local AI on Mac Suddenly Works: 16 GB, 64 GB & 256 GB Explained](https://www.youtube.com/watch?v=A9EJLwTOt7w) — Leo Everyday Tech, published 2026-12-11, 26 minutes.

## One napkin formula rules them all

The video's most elegant move is compressing the buzzword soup into one napkin calculation:

```
speed ≈ GB per second ÷ GB per pass × tokens per pass
         (bandwidth)    (model size)   (tokens brought back per trip)
```

- **Quantization, MoE** → shrink the denominator, GB per pass
- **More bandwidth (Max / Ultra)** → grow the numerator, GB per second
- **MTP (multi-token prediction)** → grow the third term, tokens per pass
- **Caching, Neural Accelerators** → not in this formula; they solve different problems (below)

Every conclusion afterwards is just plugging the three machines into this formula.

## Unpacking the formula: a four-layer stack

The formula tells you "how fast", not "which layer". Split local inference into four layers and the scoreboard stops being a single verdict — strength is distributed along the stack:

{{< image src="/images/ai-stack/01-inference-stack.svg" width="680" caption="Four layers, twelve modules: each tagged Mac, NVIDIA, or depends on the workload" >}}

- **Hardware**: capacity is Mac's (up to 512 GB unified), bandwidth and interconnect are NVIDIA's (1.79 TB/s, NVLink)
- **Compute**: prefill is matrix-multiply-dense, so Tensor Cores saturate; decode is governed by bandwidth and by whether the model fits at all
- **Runtime**: the ecosystem is NVIDIA's (TensorRT-LLM / vLLM), but the scheduling tricks themselves work on both
- **Model**: MoE is Mac's private advantage — only single-machine unified memory holds a 100 GB+ sparse monster

One-line mnemonic: **NVIDIA wins at computing fast; Mac wins at fitting it.** And local inference's bottleneck is migrating from the former to the latter. Every section below fills in one cell of that table.

## 1. 16 GB M4: fitting a 19 GB model

The opening puzzle: a full 19 GB model running on an M4 Mac mini with 16 GB total memory and roughly 12 GB available to the GPU by default. The math doesn't balance.

The answer is **quantization**: cut weights from high precision to 4-bit and 19 GB collapses to about 6 GB, fitting the 12 GB budget with room to spare. The video's analogy is good: like swapping "0.37 grams of salt" in a recipe for "a pinch".

The twist is that **this year's models got smart enough to outrun the cost of compression**:


|                                | Last year's 30B             | This year's 9B |
| -------------------------------- | ----------------------------- | ---------------- |
| At 4-bit                       | 17 GB (locked out of 16 GB) | under 6 GB     |
| Maker's tool-calling benchmark | 42                          | **66**         |

So the smaller model doesn't merely fit — it works better. First conclusion: **a 16 GB M4 mini can genuinely run a local assistant now**.

## 2. The truth about "4x": reading only, not writing

Next, the marketing claim. Apple's "up to 4x faster AI" comes from **Neural Accelerators** built into every GPU core — dedicated matrix-multiply engines. Reading a prompt is almost entirely matrix multiplication, so that step really is ~4x.

Real numbers (same 16 GB tier, same 4-bit 9B model, ~4,000 tokens of code):

- M4: about **17 seconds** before the first word
- M6 Mac mini: **4.4 seconds**, roughly 3.8x — exactly as predicted

But **finishing the prompt only gets you to the starting line**. Writing is a different bottleneck:

> To emit one token, the chip has to haul the entire model out of memory, once. Writing is limited not by compute but by memory bandwidth.

The 16 GB M6 only widens bandwidth from 120 to 153 GB/s (~30%), so writing improves ~30%. Plug in 120 ÷ 6 ≈ 20 tok/s and you get the M4's real-world behavior: stuck just above 20 tok/s all year, **unchanged by a year of software updates** — the division leaves no room.

## 3. Fix it without upgrading: caching kills the re-read tax

If you're keeping the M4, the video says the problem isn't really writing, it's **re-reading the same history every turn**. A real agent session runs seven or eight rounds; system instructions, conversation history and already-read code are ~90% identical each time.

Old tooling was like a waiter reading you the whole menu every time you ask for water. Modern software saves the intermediate work from turn one — **caching** — and only computes the new snippet.


| 16 GB M4, 3,000+ token context | Wait                       |
| -------------------------------- | ---------------------------- |
| First cold turn                | 14.4 s                     |
| Cache reuse (full hit)         | under 1 s, even **0.06 s** |

So the first turn is still slow, but follow-ups are nearly instant. That's the real reason an entry-level Mac "quietly stepped up" — the silicon didn't change; the software and models did.

## 4. 64 GB M5 Max: buy a wider pipe, then outsmart yourself

Bandwidth is the hard ceiling, so the brute-force fix is a wider pipe: the 64 GB M5 Max has **614 GB/s**, five times the M4. 614 ÷ 6 ≈ 100 tok/s — writing should fly.

"But human nature" — the video's funny bit: like upgrading from a 128 GB phone to 1 TB, then shooting ProRes RAW five minutes out of the store. Buy a Max and you won't babysit a 6 GB mini model; you'll load a real workhorse: a **31 GB, 27B, 8-bit model wired into a coding agent**, building a storage engine from scratch, writing code, running tests, fixing two of its own bugs until 102 tests pass.

Now each token hauls ~27 GB. 614 ÷ 27 ≈ **22 tok/s** — back to square one, after paying several times more for a five-times-wider pipe.

**But reality refuses to behave**: real benchmarks of that 27B on the M5 Max hit over 30 tok/s sustained, past 60 on short code. What did the formula miss?

## 5. MTP: bring back more tokens per trip

The hidden assumption: "one trip through memory returns exactly one token". When the pipe is maxed, the only way past the ceiling is to bring back more per trip. That's **MTP (Multi-Token Prediction)**: while writing one token, guess the next two or three, and verify the whole batch on the same memory trip.

An accidental A/B test (same 64 GB M5 Max, same 27B model):


| State                    | Short-code speed                  |
| -------------------------- | ----------------------------------- |
| MTP not loaded correctly | 18.9 tok/s (under the 22 ceiling) |
| MTP actually engaged     | **65.9 tok/s** (3x+)              |

Same pipe, same chip, same model. The catch: MTP feeds on predictability. Clean boilerplate code goes nuclear; long, gnarly coding sessions settle at 33–36 tok/s — still comfortably past 22.

And older Macs can ride the wave too: as long as the model was trained with MTP and your software supports it, you're upgrading how much each trip brings home, not the silicon. Hence the third term in the formula.

## 6. 256 GB M5 Ultra: MoE's weird personality

The third machine exists to park a genuinely massive open-weight model entirely in memory — e.g. **DeepSeek V4 Flash, 160 GB, 284B parameters**.

- Ultra bandwidth: 1.2 TB/s (1,200 GB/s)
- 1200 ÷ 160 ≈ under 8 tok/s — watching paint dry

Yet real serving hits **38 tok/s**, and **53 tok/s** via MLX (Apple's ML framework for Apple Silicon). Breaking rules again?

The video's sharpest moment: on the same 48 GB M5 Max, two models from the same family —


| Model          | Speed               |
| ---------------- | --------------------- |
| 27B            | 22 tok/s            |
| **Larger 35B** | **140 tok/s** (6x+) |

**MoE (Mixture of Experts)** attacks the denominator, GB per pass. Dense models drag every weight through the bus for every word (the whole company into the conference room). MoE is a law firm with hundreds of partners: everyone needs an office, so all 284B parameters — 160 GB — must live in memory, but your case only bills about 13B active parameters, under 5% of the model.

1200 ÷ (a thin slice) → speed takes off. **MoE's personality: massive to park, tiny to move per word.** A 32 GB GPU can't even open the door; a Mac Studio runs it comfortably — dead center in Apple Silicon's sweet spot.

The honest boundary: at 160 GB, a 256 GB Studio is really for one heavy solo user (at most two sharing lightly). A whole team with long concurrent chats will queue up fast — step down to a smaller model.

## 7. NVIDIA is not obsolete

A whole section pours cold water. Switch to raw-compute workloads and Mac's weak spot appears immediately:


| Scenario                                             | Mac               | NVIDIA                            |
| ------------------------------------------------------ | ------------------- | ----------------------------------- |
| Local video generation, 5-second clip (64 GB M5 Max) | ~30 minutes       | —                                |
| 32,000-token codebase, first word (256 GB M5 Ultra)  | 50 s              | 2× DGX Spark **17 s**            |
| 6,000-token everyday prompt, first word              | M5 Ultra 4 s      | single RTX 5090 **2 s**           |
| Writing, when the model fits in 32 GB VRAM           | M5 Ultra 48 tok/s | RTX 5090 **59 tok/s** (1.79 TB/s) |

Same rulebook: video generation and giant prompts are raw-compute sports, and raw compute backed by twenty years of CUDA is still NVIDIA's kingdom.

Flip to same-size big memory or oversized models and the scoreboard reverses. A clean 128 GB head-to-head — M5 Max Mac Studio vs ASUS GX10 (a DGX Spark twin), same model file, same software:

- Reading the prompt: NVIDIA ahead by just over 10%
- **Writing: Mac 63 tok/s vs 33**, nearly 2x
- A 27-turn run at 256 tokens/turn: Mac finishes first, **244 s vs 329 s**
- Once a 160 GB MoE walks in, a 32 GB RTX 5090 can't open the door

Those lines need to be read separately — they don't share a cause:

{{< image src="/images/ai-stack/02-memory-path.svg" width="680" caption="Same weights, two physical locations: Mac has no 'VRAM is full' degraded state" >}}

- **128 GB vs 128 GB** (M5 Max Studio vs ASUS GX10): both fit the model, so it's a pure bandwidth contest. Mac has 614 GB/s; the GB10 inside the GX10 is 273 GB/s (public spec), and 63 vs 33 tracks that ratio.
- **160 GB MoE vs 32 GB VRAM**: this isn't bandwidth anymore, it's a state NVIDIA simply cannot enter. Weights that don't fit in HBM get offloaded layer by layer, and every generated token pays a PCIe round trip — the bandwidth advantage gets eaten by the hauling.

So Mac's moat isn't "more bandwidth" — on paper it has less. The real advantage is that **capacity and compute share one pool**, so "doesn't fit" isn't a physical state.

Nobody knocked anyone out: **raw compute belongs to NVIDIA; huge unified memory plus bandwidth for giant MoE models and local assistants is Apple's own lane.**

## 8. Want it faster: ten knobs and what they cost

Unpack the formula and there aren't many knobs to turn. Here's which way each one moves speed and quality — note that only one is both faster and better:


| Adjustment                           | Speed           | Quality        | Works best on  | Cost / prerequisite                                                                |
| -------------------------------------- | ----------------- | ---------------- | ---------------- | ------------------------------------------------------------------------------------ |
| Weights at 4-bit                     | ↑↑            | ↓ slight      | Both           | Code and math lose the most                                                        |
| Same size, but MoE                   | ↑↑↑          | ↑ better      | Mac            | Needs 100 GB+ total parameters                                                     |
| Speculative decoding / MTP           | ↑ 1.5–3×     | ≈ same        | Mac gains more | The more predictable the output, the bigger the win; hard tasks fall back to 1.5× |
| Prefix / KV cache reuse              | ↑↑ multi-turn | ≈ same        | Both           | Useless on cold start, cache itself eats memory                                    |
| KV cache quantization                | ↑              | ↓ slight      | Both           | Only pays off on long contexts                                                     |
| Don't truncate context               | ↓              | ↑ better      | Mac            | First token slower, memory pressure                                                |
| Shorter context / retrieval chunking | ↑↑            | ↓ can regress | Both           | Cross-file reasoning degrades                                                      |
| Bigger batch size                    | throughput ↑↑ | ≈ same        | NVIDIA         | Mac has little compute headroom, near-zero gain                                    |
| Wider-bandwidth silicon              | ↑↑            | ≈ same        | Both           | Mac needs Max→Ultra, NVIDIA just buys a 5090                                      |
| Everything in VRAM / less offload    | ↑↑↑          | ≈ same        | NVIDIA         | VRAM must genuinely fit it                                                         |

Three families with completely different personalities:

- **Faster and better**: MoE is the only one. It shrinks the part of the denominator that actually works, not the precision, so a larger total parameter count is also smarter.
- **Quality traded for speed**: quantization (4-bit weights, KV cache). You cut bytes per pass; the distribution gets coarser, and code and math feel it first.
- **Speed traded for quality**: not truncating context. KV stays resident, cross-file reasoning holds up, but the first token gets slower.

If you want an order of operations: **confirm the model is MoE (dense → sparse at the same size is the biggest gain with no quality loss) → verify MTP is actually engaged (18.9 tok/s when it silently failed to load, pinned right under the 22 ceiling) → turn on prefix caching → only then touch quantization width**. Bit width comes last because it moves both speed and quality, while the first three mostly move speed.

## 9. What you actually take away is a hype filter

The video ends with two questions for the next "4x faster AI!" or "new life for your old Mac!" claim:

1. **Which step does it help?** Fitting the model, reading the prompt, or writing the answer?
2. **If it promises faster writing, which piece of the formula moved?** Wider bandwidth? Smaller model (quantization / MoE)? Or more tokens per pass (MTP)?

Ask those two and 90% of AI marketing vaporizes on contact.

Buying advice for the three machines:


| Your situation                                                                     | Video's advice                                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Already own a 16 GB entry Mac (e.g. M4 mini)                                       | **Keep your wallet closed.** A 6 GB quantized model plus caching-friendly software works today; accept a 10+ s cold first turn, follow-ups are near-instant; add an MTP-capable model for a real writing boost. Past the toy stage |
| Want a serious local coding / agent daily driver                                   | **64 GB + Max** is the real sweet spot: room for 31 GB-class models, wide bandwidth, MTP on top — smooth enough to forget it's local                                                                                              |
| Want 100 GB+ MoE monsters, an uncompromising one- or two-person desktop            | **256 GB Ultra**: unified memory turns from a spec-sheet bullet into a real superpower                                                                                                                                             |
| Only chat occasionally, generate video, or always want the smartest frontier model | Keep paying for cloud or buy NVIDIA — smarter and simpler                                                                                                                                                                         |

Local AI was never about killing the cloud overnight. It's about keeping private data on your desk, working offline, and running agents all day without watching a billing meter. This past year, silicon, software and models finally clicked into sync.

---

**Transcripts and sources** (alongside this article, also copied to the Desktop):

- `why-local-ai-on-mac-suddenly-works.transcript.en.txt` — original YouTube auto-captions, 194 timestamped segments
- `why-local-ai-on-mac-suddenly-works.transcript.zh.txt` — segment-by-segment Chinese translation with matching timestamps
- Original video: [https://www.youtube.com/watch?v=A9EJLwTOt7w](https://www.youtube.com/watch?v=A9EJLwTOt7w)

**Cross-check with my own benchmark**: [Running Qwen4-35B-A3B on a 16 GB Mac mini]({{< relref "qwen4-35b-a3b-on-16gb-mac-mini.en.md" >}}) — the video's formula puts the 16 GB writing ceiling near 20 tok/s; my machine measured 25 tok/s, the normal overshoot from not every weight block being read each step.

