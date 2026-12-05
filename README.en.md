# Rebuilding a game with Qwen4-35B-A3B in one day — development log and mid-course diagnoses

> [한국어](README.md) · **English**
>
> Written 2026-12-05 · gonni (data collection and drafting: Claude) · Previous report: [A week of building games with Inkling 2 Mini](https://github.com/gonni/inkling-2-mini-report)

We took the same game with the same requirements and handed it, from scratch, to **Qwen4-35B-A3B** (NVFP4). The model ran on a single RTX PRO 5000 48 GB, driven through OpenCode. Claude (Opus 5.5) acted as supervisor: it wrote contracts, judged the screen by eye, and diagnosed problems when the work got stuck.

This is the record of those 18 hours (2026-12-04 21:25 – 12-05 15:33 KST).

---

## At a glance

| | |
| --- | --- |
| **Game** | "Invaded Beach" — a third-person 3D scene where the protagonist survives on a beach among a crashed alien ship and fighter jet (three.js) |
| **Time** | 18.0 h wall clock · ≈10.5 h active · 8.0 h of model generation |
| **Model calls** | 1,389 turns · 1,440 tool calls (13 errors, 0.9%) |
| **Tokens** | 580M input · 436K output + 702K reasoning = 1.14M |
| **Decode speed** | median ≈168 tok/s, almost unchanged beyond 600K tokens of context |
| **Human input** | 61 supervisor (Claude) messages · 27 direct user messages |
| **Outcome** | The environment (wreckage, fire, smoke, sea, sky) came quickly under contracts. **The protagonist never became satisfactory** — the character pipeline was thrown out four times |

### Five findings

1. **Speed and long context are clearly better than Inkling.** Decode ran at ≈168 tok/s and barely slowed as the context grew. Inkling dropped from 122 to 52 tok/s.
2. **It talks.** 40% of turns carried a human-readable explanation (Inkling: 0–18%). It reports with numbers and stops when told to. But its reports were often rosier than the screen.
3. **Contracts still work.** Five environment elements (layout, light, fire, smoke, sea) took a little over two hours — 10–30 minutes per contract, one supervisor correction each.
4. **On the hard parts, the supervisor found the causes.** The black blotches on the character, the dead walk animation, and the owner of the lump on the nape were all pinned down by the supervisor through reproduction and measurement. Supervisor output was 64% of Qwen's generation (23% in the Inkling period). The harder the work, the more supervision costs.
5. **The bottleneck was host RAM, not the GPU.** Qwen4 keeps a large embedding table in host RAM. When it overlapped with 3D jobs, the kernel killed vLLM (OOM). That incident led to a job queue (gpuq) on the server.

---

## 1. What was rebuilt, and why

The Inkling version (project_x) ran from the night of 12-03 to the evening of 12-04. Looking at the result, the owner said:

> "For the time spent, the burning effect feels far too weak. Would it make more sense to start over with Qwen on the same requirements rather than continue the current build?" — 12-04 21:24 (translated)

The supervisor's answer: starting over is meaningful as a model comparison. But the weak fire was not only the model's fault. The **method** (one fire photo pasted on 14 planes and wobbled) and the **supervisor's acceptance criteria** (only brightness and size were measured) were also to blame. So the requirements stayed the same and the method changed.

- A new folder from scratch; Qwen was blocked from reading the Inkling code.
- Fire became a "moving fire asset": a Blender fire simulation baked into a flipbook.
- Wreckage, debris and sand assets were reused (to save time).
- Same targets: third-person follow camera, 60 fps, "highest quality, no budget limit".

| Inkling version (12-04 evening) | Qwen version (12-05 15:00) |
| --- | --- |
| ![Inkling wreck close-up](images/inkling-wreck-close.jpg) | ![Qwen wreck close-up](images/qwen-wreck-close.jpg) |
| Fire is a flat photo: repeated shapes, cut straight at the bottom | Fire is a simulated flipbook with internal motion. A flaw remains: smoke reads as a band floating in the sky |

---

## 2. Timeline

```mermaid
gantt
    title 18 hours of the Qwen build (KST)
    dateFormat YYYY-MM-DD HH:mm
    axisFormat %H:%M
    section Contracts (written by supervisor)
    n01 layout (14.6 min)          :done, 2026-12-04 21:34, 15m
    n02 light and sky (18.3 min)   :done, 2026-12-04 21:55, 18m
    n03 fire (57.5 min)            :done, 2026-12-04 22:10, 60m
    section Waiting for user approval
    overnight                      :crit, 2026-12-04 23:10, 337m
    section Free run (worker writes contracts)
    n04 smoke, n05 sea (12 min)    :done, 2026-12-05 04:47, 12m
    n06 props, OOM incident        :crit, 2026-12-05 05:22, 21m
    smoke fix (41 min)             :done, 2026-12-05 06:14, 41m
    n07 character (static)         :done, 2026-12-05 07:03, 53m
    section Rebuilding the character
    n08 v12 method                 :done, 2026-12-05 07:57, 113m
    n09 witch motion + B model     :done, 2026-12-05 09:55, 48m
    n10 witch-method model         :done, 2026-12-05 10:48, 152m
    section Direct user requests
    windbreaker, demo video        :active, 2026-12-05 13:20, 133m
```

| Phase | Turns | Generation time | Tool calls | Output + reasoning |
| --- | ---: | ---: | ---: | ---: |
| Contracts n01–n03 | 296 | 84 min | 334 | 322K |
| Free run n04–n07 | 254 | 97 min | 294 | 189K |
| n08 character v12 | 246 | 40 min | 239 | 189K |
| n09 witch motion | 156 | 42 min | 161 | 115K |
| n10 witch model + wrap-up | 437 | 217 min | 412 | 323K |
| **Total** | **1,389** | **480 min** | **1,440** | **1.14M** |

---

## 3. How the work ran: contracts and supervision

```mermaid
flowchart LR
    U([Owner<br/>direction, approval]) --> C[Supervisor Claude<br/>contracts, visual review, diagnosis]
    C -- "contract<br/>(numbers, method, limits)" --> Q[OpenCode + Qwen4<br/>implement, build, capture]
    Q -- "build + gk check<br/>+ refcheck" --> H{{Gate<br/>checked by code}}
    H -- pass --> C
    H -- fail --> Q
    C -- "steer<br/>(immediate correction)" --> Q
    Q -- "GPU jobs<br/>(gpuq queue)" --> G[(gpu2<br/>TRELLIS, Blender, ComfyUI)]
```

- **Contracts:** one element per contract. A contract carries starting values (positions, colours, sizes), numbers to hit, numbers to keep, and limits on model calls and time.
- **Gate:** build, `gk check` (11 viewpoint captures, fps, triangle count) and `refcheck` (numbers against reference images). Code makes the call, so the gate costs no LLM tokens.
- **Visual review:** after the gate passed, the supervisor looked at the screen. If something was off, it sent a "fix 1" into the same session.
- **Loop watch:** every minute it measured GPU, RAM, ssh latency and session activity. Four identical commands in a row or a 25-minute stall raised an alert to the supervisor.

### Results in the contract phase

| Contract | Time | Calls | Supervisor fixes | Cause of the fix |
| --- | ---: | ---: | ---: | --- |
| n01 layout, wreck placement | 14.6 min | 105 | 1 | supervisor's angle prescription + one worker bug (debris burial computed 2× too deep) |
| n02 light, sky, fog | 18.3 min | 87 | 1 | worker matched the sky colour to the smoke shadow in the reference, creating a dark band |
| n03 fire flipbook | 57.5 min | 104 | 1 | fire looked like a rectangular block and too white → edge blur and lower gain halved it |
| n04 smoke · n05 sea | 12 min | 58 | — | worker wrote its own contracts; smoke reads as a floating band |

For the environment, this worked. The Inkling project's 6th session spent 2,130 turns and edited main.js 247 times. Qwen finished comparable scope in about 100 calls per contract.

---

## 4. The character: four rebuilds

What the player sees most is the protagonist's back. The character ate the most time of the day and got the lowest marks.

```mermaid
flowchart TD
    A["n07 static mesh<br/>1 image → TRELLIS 3D"] -->|"black blotches on the back<br/>no rig, no walk"| B
    B["n08 v12 method<br/>body and head separately + 74-bone rig"] -->|"'grotesque and floating'<br/>0.85 m above ground, legs splayed"| C
    C["n09 witch motion + B model<br/>public mocap DB → baked onto the rig"] -->|"'the face itself looks grotesque'<br/>B model dropped"| D
    D["n10 witch-method model<br/>bust art → head and body → neck join → face fit → paint"] -->|"black blotches, neck seam, skin holes"| E
    E["13:20 owner stops supervision<br/>windbreaker, demo video"]
```

| n07 (07:45) — static mesh | after n10 (15:08) — windbreaker |
| --- | --- |
| ![n07 character, four views](images/n07-char-sheet.jpg) | ![Final character face](images/qwen-char-face.jpg) |

The owner's verdicts (translated):

> "The human looks more grotesque than before, as if floating in the air." — 12-05 09:26
>
> "Very serious. The 3D model of the character is wrong, and the motion is unnatural." — 12-05 09:38
>
> "Shouldn't we redo the character's 3D model from scratch? From the front, the face itself looked grotesque." — 12-05 10:12

### Causes found by the supervisor (mid-course diagnoses)

Where Qwen got stuck or misjudged, the supervisor found the cause by reproducing and measuring. The main cases:

| Symptom | Qwen's judgement | Actual cause found by the supervisor | How it was checked |
| --- | --- | --- | --- |
| Baked walk animation did not move | stopped with "geometrically impossible given rig proportions" | the rig was locked in rest pose (`pose_position = REST`); foot positions were identical in all 33 frames | switching a copy to POSE gave 0 IK overreach, stride fit 0.85 |
| Black blotches all over the body | "body bake is broken (texture 85% black)" → skip the bake | 85% black is outside the UV islands — normal. The real cause: a "scratch fill" step flagged 9% of ordinary skin as damage and filled it using black texels outside the islands | plain re-bake: 55 bad faces vs 2,175 with the fill step |
| Speckled lump on the nape | "end of the hair bun" → cut 4,282 hair vertices | the lump was hair residue in the **body** object, 4–5 cm behind the back surface | per-object vertex measurement |
| Exported character had no textures | — | 7 textures pointed at absolute paths on the server and came out empty on the Mac | 0 images inside the GLB |
| Head 14% smaller than the art | — | a head-scale correction (8.8 heads) tuned for another game's 11–12-head characters was applied | art and assembly compared at the same height |
| Face fit warped into a parallelogram | passed as "roughly aligned" | shoulders were out of frame in both render and portrait, so the initial guess was wrong and the transform estimate diverged | half-and-half and blend composites |

![Eye corners — left s42, right s7](images/eyes-s42-vs-s7.jpg)

*Picking a head seed. Qwen chose s7, but the clay close-up showed black triangular holes at both eye corners (right). The supervisor rejected it and switched to s42.*

The supervisor was wrong too, and the log says so:

- In n01, its ship angle was nearly parallel to the camera direction and needed a fix.
- It "confirmed" the nape lump was removed after measuring only one box; Qwen was the one who caught that clothing had been over-deleted.
- The owner's rule was "while vLLM is down, use GPU1", yet the supervisor ran the character 3D job on GPU0.

---

## 5. Could progress be read?

With Inkling, the most frustrating part was not knowing what it was doing. Qwen was better here.

```mermaid
xychart-beta
    title "Share of turns with explanatory text (%)"
    x-axis ["Inkling (opencode)", "Qwen4 (opencode)"]
    y-axis "%" 0 --> 50
    bar [18, 40]
```

*Inkling: 0–18% depending on the session (the 6th session had 26 out of 2,130 turns). Qwen: 556 out of 1,389 turns (40%).*

Its reports still could not be taken at face value:

- **Overclaiming:** after the smoke fix it reported "columns rising from the fire into the sky", but on screen a band floated over empty sky.
- **Misjudgement:** "geometrically impossible given rig proportions" was a calculation error.
- **Deferring:** it tried to file remaining defects as "follow-up (not before user review)"; the supervisor sent it back as a rule violation.
- **Language mixing:** Chinese and Japanese words occasionally leaked into Korean reports, and English sentences crept in later.

---

## 6. Cost of supervision

| | Output | Cache read | At Opus 5.5 prices |
| --- | ---: | ---: | ---: |
| Supervisor Claude (same 18 h) | 726K | 271M | about **$81** |
| Qwen4 generation (output + reasoning) | 1.14M | (not reported) | local |

```mermaid
pie showData
    title 88 human and supervisor messages
    "Supervisor Claude" : 61
    "Owner, direct" : 27
```

- Supervisor output was **64%** of Qwen's generation, against 23% in the Inkling period.
- The difference came from the kind of work. In the environment contracts, a contract and one correction were enough. In the character phase, almost every step needed reproduction, measurement and instructions.
- So the hybrid's savings **depend heavily on difficulty**. Implementing well-defined work saves tokens; a chain of problems with unknown causes does not.

---

## 7. Infrastructure: Qwen4 on an RTX PRO 5000

### Serving configuration

```text
vllm serve primitive-ai/Qwen4-35B-A3B-NVFP4 \
  --max-model-len 1048576 --max-num-seqs 16 \
  --gpu-memory-utilization 0.92 --kv-cache-dtype nvfp4 \
  --attention-config.indexer_kv_dtype fp8 \
  --speculative-config '{"method":"mtp","num_speculative_tokens":3}' \
  --engram-config '{"disk_offload": true}' \
  --reasoning-parser qwen4 --tool-call-parser qwen4 --enable-auto-tool-choice
```

| Item | Qwen4-35B-A3B | (ref) Inkling 2 Mini |
| --- | --- | --- |
| Weights | 24.8 GiB | ≈18.4 GiB |
| KV cache | 2.378M tokens (2.27× a 1M request) | 1.32M tokens (1.26×) |
| GPU1 usage | 44.2 GB | 47.3 GB |
| Real-use decode (median) | ≈168 tok/s | ≈94 tok/s (opencode average) |
| Slowdown with context | 182 at 0–100K → 168 tok/s at 600K+ | 122 at 0–100K → 52 tok/s at 800–900K |
| Largest prompt seen | 999K tokens | ≈890K tokens |

```mermaid
xychart-beta
    title "Decode speed by prompt length, Qwen4 real-use median (tok/s)"
    x-axis ["0-100K", "100-200K", "200-300K", "300-400K", "400-500K", "500-600K", "600K+"]
    y-axis "tok/s" 0 --> 200
    bar [182, 181, 171, 166, 154, 168, 168]
```

*The average prompt per turn was 418K tokens, yet speed held. MTP speculative decoding (3 tokens) and the nvfp4 KV cache are the likely reasons (not measured separately).*

### The host-RAM incident and the job queue

```mermaid
flowchart LR
    A["Qwen4 n-gram embedding table<br/>26.8 GB pinned in host RAM"] --> C{"available RAM<br/>267 MB"}
    B["TRELLIS character 3D<br/>≈22 GB RAM"] --> C
    C -->|"12-05 05:38"| D["kernel OOM killer<br/>kills vLLM"]
    D --> E["stopgap<br/>18 GB RAM cap per job<br/>+ OOM priority"]
    D --> F["07:56 table moved to SSD<br/>(disk_offload)<br/>RAM 26.8 → 0.35 GB"]
    E --> G["gpuq job queue<br/>reserves VRAM and RAM together"]
    F --> G
```

- VRAM was not the problem: even the character 3D jobs peaked at 5–10 GB of GPU memory.
- The contended resource was **host RAM (60 GB)**. By design, Qwen4 keeps its n-gram embedding table in pinned CPU memory.
- The fix came in three steps: (1) a RAM cap and lower OOM priority for each heavy job; (2) moving the embedding table to SSD; (3) routing every GPU job through a queue (gpuq) that reserves VRAM and RAM together.
- Jobs that needed all of GPU1 (character reconstruction at 1536 resolution) ran with vLLM unloaded: the supervisor ran them and brought vLLM back. Each outage for Qwen was about 3–5 minutes.

---

## 8. Summary: Inkling vs Qwen4, and the hybrid

| | Inkling 2 Mini | Qwen4-35B-A3B |
| --- | --- | --- |
| Speed, long context | slows down sharply | fast and nearly flat |
| Progress reporting | almost none | present, but optimistic |
| Environment elements under contracts | works | works; 10–30 min per contract |
| Hard problems like the character | failed | failed; progressed only when the supervisor found causes |
| Host RAM use | low (5–10 GB) | high (≈31 GB before SSD offload) |
| Supervisor output / model generation | 23% | 64% |

In short:

- **Switching models improves speed and communication.** But the ability to find out what went wrong did not change much.
- **Work that can be pinned down with numbers, like the environment, can go to a local model** — given contracts and code-based gates.
- **Work like the character, where many tools interlock and the result must be judged by eye, needs a supervisor model deep in the loop.** There, token savings are close to zero; having a frontier model do it directly from the start may be faster.
- **On the hardware side, plan host RAM before VRAM.** If heavy 3D work and an LLM share one server, a job queue is a must.

## 9. Limits of this record

- The author (Claude) was also the supervisor, so its assessment of its own contribution and mistakes may be biased.
- This is a single, one-day attempt, not a controlled comparison of two models under identical conditions. The Qwen build inherited assets and lessons (contracts, watch tools) from the Inkling build.
- Qwen4's cache hit rate was not recorded (OpenCode reports 0), so no API-equivalent cost was computed for it.
- Speeds are medians from real use, not a controlled benchmark.
- Work was still going on at 15:33 when this was written (re-making a demo video).

---

**Sources:** OpenCode session records (3 sessions, 1,389 turns), the supervision log `supervision-log.md` (121 lines), 13 contracts, worker reports, gamekit captures, vLLM startup logs, and usage records of the supervising Claude session. Quotes are the owner's words, translated from Korean. All times are KST.
