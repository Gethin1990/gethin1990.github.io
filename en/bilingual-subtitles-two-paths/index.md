# Two Paths for Bilingual Subtitles: Local Machine on the LAN, Straight to the Cloud on the Public Internet

I built real-time Chinese–English subtitles on an ESP32 board: you speak, and two lines appear on the screen — Chinese and English. The hardware is modest: a board with a display, a microphone, USB for power, and that's it.

Getting from "it works" to "it works everywhere" did not cost most of its time on the recognition model. It cost time on **deciding which piece of computation runs on which machine**. That's all this article is about — plus the two times it fell over.

## 1. Why one path cannot cover both

The first design was straightforward: the device streams audio to the Mac, the Mac runs speech recognition, and the result goes back to the device for display. On a LAN this is lovely — low latency, no cost, no dependency on the outside world.

It falls apart the moment you leave the house. The device cannot reach my home LAN, and the subtitles vanish.

So I added a second path: through a Cloudflare tunnel — the device connects to a public domain, and the tunnel punches back to the relay on the Mac. Sounded reasonable; in practice it was brittle. The device-side WebSocket would drop in under a second. The cloud had already recognised "let me tell you something" and there was nobody on the other end to receive the push-back. Between the two ends sat a tunnel, TLS, whether the Mac was awake, and whether the home broadband was up. **Every extra hop is one more thing that can break at 3 a.m.**

The conclusion: these two things should never have been solved by one path in the first place.


|          | LAN (at home)                    | Public internet (out there)              |
| ---------- | ---------------------------------- | ------------------------------------------ |
| ASR      | Local sherpa-onnx · SenseVoice  | ModelHub · GLM-ASR-2512                 |
| Translation | Local gateway · deepseek-v4.1-flash | ModelHub · deepseek-v4.1-flash         |
| Audio goes to | Pushed to the Mac relay (8890) | Device POSTs straight to the cloud      |
| Depends on | Mac must be powered on          | Any network; the Mac can be switched off |
| Cost     | 0                                | ASR billed per audio second, translation per token |

The crucial difference is in the last two rows: the LAN path is **cheap but tied to a machine**; the public path **costs money but stands alone**. These are not two implementations of one feature — they are trade-offs for two different scenarios, so they belong on two separate routes, not one route with a switch on it.

## 2. LAN path: the device only captures audio

The board cannot run SenseVoice, and shouldn't. It has exactly three jobs: capture 16 kHz mono audio, push it to the relay in 40 ms frames, and draw the two returned lines on the screen.

Segmentation happens on the relay, using the plainest energy-based VAD:

```
threshold 420 (hysteresis 0.6)   min speech 420 ms
silence stop 300 ms              tail padding 150 ms
max utterance 10 s
```

The numbers look arbitrary, but each one came out of a test. Set the threshold too low and the air conditioner counts as speech; set the silence window too short and one sentence gets cut in two. The tail padding is there to leave room for the last syllable being clipped — especially obvious in Chinese, where the trailing 「吧」 in 「……是吧」 often disappears whole.

When the relay receives an utterance it runs SenseVoice synchronously, puts the Chinese on screen immediately, then hands the Chinese to the translation queue; the English lands a second or two later on line two. Chinese first, English filled in after — that order is deliberate: **the first job of a subtitle is what is being said right now, not completeness.**

Translation goes through the local gateway's `deepseek-v4.1-flash`. There is one unglamorous but useful trick here: a translation cache. The second time the same line appears it returns instantly — 0.00 s measured; on a miss, 0.9–1.0 s. Repetition in subtitles is higher than you would think (verbal tics, names, set phrases), so this layer is close to free money.

## 3. Public path: let the device go to the cloud itself

The simplest version of the public path is "device straight to the cloud, no middlemen." The device now does three things itself: VAD segmentation, packaging the PCM as WAV and uploading it, and sending the Chinese to the model to get English back.

The upload is a standard OpenAI-compatible multipart request:

```c
POST https://modelhub.mimouse.com/v1/audio/transcriptions
x-bf-vk: <key>
Content-Type: multipart/form-data; boundary=----bilingual...

model=GLM-ASR-2512
file=utterance.wav
```

Translation is `/v1/chat/completions` on the same domain, with `model=deepseek-v4.1-flash`.

**The cost, stated plainly: the key is in the firmware.** That is inherent to this route — if the device goes through no server that can hold the key for it, it has to carry the key itself. Fine for a board I use personally; not fine for a production device. If this ever becomes a product, this part has to be replaced with a broker that issues short-lived credentials.

The upside is real: in public mode the Mac can be off, the tunnel can be down, the home network can be out — subtitles still appear. I verified this on the actual board: stop the relay process and the device keeps rendering lines in public mode.

## 4. First failure: switch to public, board reboots

After flashing the new firmware, the first time I tapped "switch to public" on the device, the board rebooted.

Problems that reboot on a specific action are the easiest to misdiagnose as power or watchdog trouble — but this one reproduced, so collect evidence first. The ESP-Iris gateway leaves a core dump in flash on a crash; pull it out and decode:

```
crashed_task = xz_trw        (translation worker)
#18 http_post            cloud_asr.c:365
#17 esp_http_client_perform
#15 ssl_connect
#13 esp_tls_conn_new_sync
#11 tcp_connect
#10 esp_tls_hostname_to_fd
#9  getaddrinfo
#5  sys_thread_sem_init
#0  multi_heap_malloc_impl   ← crashed here
```

Crashing inside `malloc` makes it tempting to blame low memory or a trampled heap. Read the call chain top to bottom and it becomes clear: this is **the first TLS handshake in that thread**. The handshake, DNS resolution and certificate-chain validation all run on **the caller's own stack**, and that whole mbedTLS sequence wants roughly 8–10 KB.

That thread's stack was 5,120 bytes.

Why doesn't it crash in LAN mode? Because LAN translation uses plain HTTP — `http_post` never enters the TLS branch at all. **Same function, different URL, and "plenty of stack" turns into "guaranteed crash."** The overflow corrupts the heap first, then the next `malloc` detonates — so the symptom looks like a memory problem when it is actually a stack problem.

The fix was to raise three stacks together, because two other places had the same latent problem:


| Task                    | Before | After | Why                                   |
| ------------------------- | -------- | ------- | --------------------------------------- |
| `xz_trw` translation worker | 5120   | 12288 | Public translation uses HTTPS         |
| `xz_ctl` relay control    | 4096   | 8192  | The public relay URL is HTTPS too     |
| `cloud_asr` recognition task | 6144 | 12288 | Upload needs TLS plus multipart assembly |

After the change and a reflash, switching to public no longer reboots; a 2.6-second utterance produces Chinese in about 2.0 seconds, with the translation right behind it.

Short lesson: **"it works on the LAN" proves nothing about "it works on the internet."** The moment the protocol changes from `http://` to `https://`, the whole resource ledger changes.

## 5. Second failure: deepseek's thinking mode

Public translation started on `glm-5.3-flash` and was later standardised on deepseek. Two things surfaced after the switch, both counter-intuitive.

First, latency. For the same line, thinking mode took 1.5–2.5 seconds; with it off, 1.0–1.2 seconds. Translating one sentence does not require "thinking" — those reasoning tokens are pure waste.

Second, and worse: **with thinking mode on, it occasionally returns the Chinese unchanged.** Ask it to translate 「走内网会快一点，走公网的话就会慢」 into English and it hands back that same Chinese line. It happened once in testing; the other runs were fine — and that kind of intermittent error is fatal for subtitles, because a line of untranslated Chinese suddenly shows up on screen and you assume the pipeline is broken.

One fix for both problems:

```json
{ "model": "deepseek-v4.1-flash", "enable_thinking": false }
```

With it off, repeated runs were stable and latency halved. This kind of flag-level trap is worth writing down: getting the model name right does not mean getting the behaviour right — **the same model with thinking on or off is two different products.**

## 6. Retiring an old route

This thing was not always shaped like this. The original idea was "subscribe to a ready-made speech workbench and display whatever it pushes" — skip all the trouble of running ASR myself.

In practice, three problems could not be worked around:

1. **It only pushes Chinese, not the translation.** The other half of bilingual subtitles still needed a model of my own — half the work saved, half the debt incurred.
2. **Credentials and pairing.** Every new device meant entering a pairing code on a web page, and pairing really means "bind this device to an account" — which clashes with what I wanted: power it on and it just works.
3. **It is somebody else's service.** The protocol, the fields, the availability — none of it under my control.

So the whole route was retired. The device now recognises only two connections: push to the relay on the LAN, or straight to the cloud on the public internet. The "third-party workbench" layer was deleted clean, along with its credentials and pairing entry points in the config.

An unintended side effect: after deleting the old route, the control panel got easier to build. The topology went from "three paths, one of them uncontrollable" to "two paths, both ours," so the page can draw the two side by side — which one is active and which model it is using is obvious at a glance.

## 7. What is still unresolved

An honest list of what is still unsolved:

- **In public mode the control panel cannot see the subtitles.** The device talks straight to the cloud and bypasses the relay, so every statistic on that page reflects only the LAN path. That is an inevitable consequence of the design, not a bug — the page says so — but the first time you see "silent" you still think it dropped offline.
- **Missing glyphs on screen.** 「厉害」 renders as 「?害」 because the subset Chinese font does not include 厉. Adding it means re-cropping the font — grunt work.
- **The key in the firmware.** As above: fine for personal use, not for production.
- **`iris memory` in the relay tooling just errors out on this version**, so there is no memory watermark to read; memory debugging falls back to serial logs.

## 8. Where the judgment was

Looking back, there were only three places in this project that actually required judgment, and none of them were in the code:

**First, splitting the paths.** I started out trying to cover both scenarios with one path plus a switch, and both scenarios ended up bad. Once I accepted "these are two scenarios," the design got simple immediately.

**Second, trusting evidence over symptoms.** "Reboots when switching to public" looks like a power problem; "crashed in malloc" looks like a memory problem. Both intuitions were wrong. The call chain in the core dump was the truth: if it crashes right after `getaddrinfo`, that is the TLS stack bill coming due.

**Third, accepting the gap between "it runs" and "it is shippable."** The day the LAN path worked I thought I was done; the public path had not been tested even once. What actually got it to usable was the unglamorous work afterwards: decoding a core dump, counting stack bytes, flipping one boolean, reflashing firmware twenty-odd times.

AI wrote most of the implementation code in this project. But it never once made any of those three calls for me.

