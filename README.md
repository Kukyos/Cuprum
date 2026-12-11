# *Cuprum*

E-waste to copper, in the browser. Hold a gadget up to the camera: an on-device image model
(MobileCLIP-S2 on GPU, MobileCLIP-S0 on the CPU fallback) identifies it, ignoring your face and hands; the page estimates the metals inside from published compositions,
and a bioleaching simulator shows microbes dissolving the copper. Built for an Environmental
Biotechnology project; every output is an educational estimate.

**Live:** [cuprum-gamma.vercel.app](https://cuprum-gamma.vercel.app). No server: the camera frames never leave the browser.

## How the scanner works

Zero-shot image classification with CLIP-style embeddings, run entirely on the device.

1. **Labels as text, encoded once.** [`src/ai/labels.json`](src/ai/labels.json) describes 33 kinds of e-waste in 12 waste
   streams (circuit boards, batteries, cables, phones, chargers…) with 125 phrases. Each phrase is filled into 5 prompt
   templates ("a photo of {} held in a hand." and so on), and the class embedding is the average (prompt ensembling).
   [`scripts/embed.mjs`](scripts/embed.mjs) does this offline and writes [`src/ai/embeds.json`](src/ai/embeds.json),
   so the browser never runs the text encoder.
2. **One image embedding per frame.** The centre of the camera view (the aiming box) is cropped to 256 × 256 and sent to a
   Web Worker ([`src/ai/worker.ts`](src/ai/worker.ts)). The worker runs MobileCLIP's vision tower through Transformers.js
   and scores the frame against every class with a dot product.
3. **The person holding it drops out.** Faces, empty hands and people are classes too. They compete for probability, so
   they soak up the part of the frame that is the person, and are then removed. The rest is renormalised. If they
   explain 90 % or more of the frame, the scanner says "not e-waste" instead of guessing. This fixed the main failure,
   where the face behind the gadget won.
4. **Stream, then item.** Class scores are summed per waste stream. The top stream is the verdict, and the best class
   inside it names the item.
5. **Backend choice.** On WebGPU (fp16 when the GPU supports it) it runs MobileCLIP-S2, about 72 MB. Without WebGPU it runs
   MobileCLIP-S0 on WebAssembly in fp32, about 200 ms per frame. 8-bit weights were tried and dropped because they broke accuracy.

## Accuracy

`node scripts/embed.mjs` scores each model on three test sets and writes the result into `embeds.json`. A prediction
counts when it names the right waste stream (12 streams, plus "not e-waste").

| Test set | Images | MobileCLIP-S2 (GPU) | MobileCLIP-S0 (CPU) |
| --- | --- | --- | --- |
| Clean: the photos as downloaded | 103 | 93.2 % | 90.3 % |
| Degraded: dim and noisy, soft and compressed, off-centre and tilted | 309 | 93.5 % | 92.2 % |
| Held up: each item pasted over a face, selfie, open hand or desk, the way people hold things to a webcam | 553 | 90.6 % | 86.4 % |

The degraded and held-up sets are made from the clean photos. The prompts and the 90 % person cutoff were chosen on
these same images, and there is no held-out split, so the numbers are optimistic. They are not a measure of
real-world accuracy.

## Run it

```
npm install
npm run dev        # http://localhost:5173
npm run dev:lan    # https on your network, so a phone can use its camera
npm run build      # static site in dist/ (deploy anywhere, e.g. Vercel)
npm run check      # model self-checks (the proposal's 90 g example, literature anchoring)
```

The camera needs `https` or `localhost`. Uploads and the sample photos work anywhere.

## Before a live demo

- Open the site once on the demo machine. The model (≈ 72 MB with a GPU, 45 MB without) downloads on first visit and is cached after that.
- No WebGPU (older browser)? It falls back to the smaller CPU model automatically (~200 ms per frame, a few points less accurate).
- Hold items 20–40 cm from the camera, filling most of the frame. A plain background helps.

## Where things live

| Path | What |
| --- | --- |
| `src/ai/labels.json` | The categories and the sentences that describe them |
| `src/ai/worker.ts` | The image model in a Web Worker: backend choice, one embedding per frame, people removed |
| `src/ai/classifier.ts` | The centre crop, the person cutoff, stream and item verdicts |
| `scripts/embed.mjs` | Encodes those sentences, scores models on clean, webcam-degraded and held-up test sets, writes `src/ai/embeds.json` (`--write --slot=gpu` or `--slot=cpu`) |
| `src/data/science.ts` | Every number shown on the page, each with its source |
| `src/sim/model.ts` | The bioleaching model (`model.check.ts` tests it) |
| `src/three/` | The 3D board, powder and reactor |

Debug switches: `?cpu` forces the CPU path, `?noai` skips the model, `?no3d` skips the 3D scene.

## Stack

React 19, TypeScript, Vite, Transformers.js (`@huggingface/transformers`) with MobileCLIP-S0/S2 on WebGPU or WebAssembly,
Three.js through React Three Fiber, and Zustand.
