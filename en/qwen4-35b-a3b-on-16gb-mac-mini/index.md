# Running Qwen4-35B-A3B on a 16 GB Mac mini: Where the 25 tok/s Wall Comes From

An [article](https://mp.weixin.qq.com/s/MdkONMhtvS0z3STm7UkUEw) from the WeChat account "AI研究生" claimed that a 16 GB M4 Mac mini could run Qwen4-35B-A3B, and that four coding agents had passed 24 hard tasks on it. I own the exact same machine — Mac16,10, 10-core CPU, 10-core GPU, 16 GB, macOS 27.2.1, identical to the one in the article.

So I installed it.

The short version: **it runs at 25 tok/s, which is 83% of the article's figure.** To find the missing 17% I turned every knob I could think of, and the wall turned out not to be in the software.

## 1. The numbers first

| Item | Article | My machine |
|---|---|---|
| Hardware | 16 GB M4 Mac mini | Same model, identical |
| Model | UD-IQ2_XXS 2-bit | Same |
| llama.cpp | b13007 | b13132 |
| Generation | ~30 tok/s | **25.0–25.5 tok/s** |
| Prompt read | 264 tok/s (14k prompt) | **267–286 tok/s** |
| Swap | 11.8 GB | 3.0–3.8 GB |
| Available memory | 3% | 3–8% |

I actually beat the article on prompt reading, and I use less swap than they did. The only gap is generation speed.

## 2. Why 2-bit is the only option

Qwen4-35B-A3B is a mixture-of-experts model: 35B parameters, but only about 3B activated per token. That is the precondition for running on 16 GB at all.

Precondition or not, Ollama's official `qwen4:35b-a3b` is 4-bit and **35 GB** — it simply does not fit in 16 GB of RAM. The viable choice is Unsloth's `UD-IQ2_XXS`: two shards, 21.79 GB total. About 11 GB of model weights, plus a roughly 10.7 GB token lookup table.

The key detail is that the lookup table **is not loaded in full**. llama.cpp reads the rows it needs from the SSD on demand, so peak resident memory stays around 11 GB. That design is what makes the whole thing possible.

The cost is blunt: 2-bit is less accurate than 4-bit. If you want quality, you need a 32 GB machine and `UD-Q4_K_M`.

## 3. Two traps during installation

**Trap one: brew cannot install llama.cpp here.** The bottle comes from ghcr.io, and in 18 minutes it moved 1.6 MB. I gave up and switched to the official GitHub release binary — 16.5 MB — except the direct link returned 502 (`objects.githubusercontent.com` is blocked), so I had to route through a proxy mirror.

**Trap two: the download source.** huggingface.co is unreachable; hf-mirror works, but `resolve` redirects to the US Xet CDN at 400 KB/s. ModelScope got me 0.9 MB/s — which is this machine's actual link ceiling, since npmmirror, Tencent Cloud, Tsinghua and USTC all measure the same. The bottleneck is the uplink, not the mirror. 21.79 GB took a bit over seven hours.

## 4. The same model, 5 tok/s and 25 tok/s

This is the part worth reading.

llama.cpp offers two offload strategies. By default it pushes all weights onto the GPU (Metal); alternatively `-ncmoe` keeps the MoE expert layers on the CPU.

I started with the latter for safety — no need to touch `iogpu.wired_limit_mb`, and more headroom for the system. It ran at about 5 tok/s.

While it ran, I measured disk reads during generation: **36 MB per token**. Over 291 tokens that was 662,293 page-ins, roughly 10.3 GB.

That explains the slowness: 16 GB cannot hold a 22 GB file, so the mmap'd pages get evicted right after they are read, and the next token reads them again. **A vicious cycle of "not enough memory → constant re-reads from disk."**

With full GPU offload, the weights stay resident in VRAM and disk reads drop to **3 MB per token** — the remainder is that lookup table, which is by design. Speed went to 19.7 immediately, settling at 25.

**The price is memory headroom.** Full offload requires the `iogpu.wired_limit_mb` gate to be no lower than the model's actual footprint (I use 13312 MB). The first time I started it without closing other applications, the machine became unresponsive after four minutes and I had to hold the power button. The system log says `panic: btn_rst`.

I got one thing wrong at first, and it is worth spelling out: `iogpu.wired_limit_mb` is a **ceiling, not a reservation**. How much the GPU actually uses is decided by the model, not by that number. The evidence is direct — the gate is 13312 right now, and the system still has 44% memory free. If 13 GB were truly locked away, a 16 GB machine could not have that much left. The gate only answers "will it fit"; setting it above actual usage buys nothing.

I measured the real footprint with a verbose log: at 32k context the GPU uses **11,606 MiB** total (10,245 + 333 weights, 800 KV, 164 compute buffer, 63 RS), and at 64k roughly **12,406 MiB** as KV grows linearly. That makes the threshold clear:

| Gate | 32k (needs 11,606) | 64k (needs ~12,406) |
|---|---|---|
| 12288 | Fits, 682 MiB spare | **Short by 118 MiB → Metal OOM** |
| 13312 | Fits | Fits |

So 12288 and 13312 give identical speed and identical headroom as long as it fits — there is no "price/performance curve" here, only a fit/no-fit threshold. I settled on 13312: one value covers both context sizes, so switching configurations does not mean another sudo. What actually affects speed is context length — 32k saves 800 MiB and measured slightly faster (25.8 vs 25.2 tok/s), at the cost of hitting the limit on long files.

So the honest description of this configuration is: it runs, but with zero headroom. Opening a browser may freeze it again.

## 5. Speculative decoding: 1.51x for the vendor, 0.96x for me

The model actually ships with an MTP layer built in — those `blk.40.nextn.*` tensors that get ignored in the load log. Two flags enable it:

```bash
--spec-type draft-mtp --spec-draft-n-max 2
```

Unsloth's documentation is explicit: the vendor measured **1.51x** on a B200. I was looking forward to this one.

Result: **0.96x**. As good as off.

The first attempt returned a 500 outright — MTP needs extra VRAM and the 13 GB was already spoken for. Quantizing the KV cache made room, but speed collapsed to 11 tok/s with swap climbing to 4.3 GB.

So I separated the variables: MTP only, context reduced to 32k to free memory. Result: 24.1 tok/s, still level with the baseline.

The explanation clicked: **a B200 has compute to spare, so the draft model's extra work is absorbed in parallel. An M4 is bandwidth-bound, so every forward pass of the draft model costs additional bandwidth and cancels out the acceptance gain.** The same feature has opposite signs on different hardware.

## 6. The most surprising finding: a 75% gap between builds

The article used b13007. I started on the latest, b13132.

Since I was 17% short, I downloaded the article's exact build and compared — same machine, same model, same flags, only the binary changed:

| Build | Generation |
|---|---|
| b13132 | **25.0–25.5 tok/s** |
| b13007 (article's, commit 8f50b1db9) | 14.3 tok/s |

**The newer build is 75% faster.**

Which also means: **the article's 30 tok/s does not reproduce on my machine with its own build** — that build gives 14.3. Either they used a self-compiled version with a different commit, or "about 30" was a generous rounding. Either way, do not downgrade.

## 7. Things I tried that did not help

| Configuration | Generation | Verdict |
|---|---|---|
| 64k / f16 KV (baseline) | 25.2 tok/s | — |
| 32k / f16 KV | 26.0 tok/s | +3%, not worth halving the context |
| 64k / q8 KV + MTP | 11.1 tok/s | substantially slower |

Quantized KV cache offers no advantage on Metal either — it is slower.

## 8. Quality spot checks

Beyond speed, I poked at a few things:

- I fed it a pangram repeated 340 times and asked it to summarise the "technical document." It did not play along — it pointed out that this was just repeated sample text with no meaningful topic.
- An LRU cache with TTL, quicksort, and a palindrome check all produced working code.
- The reasoning chain is complete, and by default the model emits `reasoning_content` (in English) before the answer — budget your `max_tokens` accordingly, or the reasoning will eat the whole budget.

## 9. Conclusion

**25 tok/s is this machine's ceiling.** The bottleneck is M4 memory bandwidth plus 2-bit quantization — not the disk, not untuned parameters, and not the wrong build.

Going faster requires different hardware: 32 GB lets you move to 4-bit and gain both quality and speed; an M4 Pro or Max has 2–4× the memory bandwidth, which translates almost linearly.

As for the article's 24-for-24 agent benchmark, I cannot reproduce it directly — that needs four agents installed plus a scoring harness. But from the speed and quality spot checks, this machine is good enough for a local coding agent, provided you accept that it has no headroom to spare.

