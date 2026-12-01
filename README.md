<p align="center">
  <img src="assets/header.svg" width="100%" alt="Toprak Sümer. I build software that runs close to the hardware.">
</p>

I'm a final-year Computer Engineering student. Most of what I build started as
something I wanted for myself: an assistant that runs on my own machine, a GPU
monitor that reads the hardware without touching the game, a caption tool for my
YouTube Shorts. I'm looking for an internship or junior role in **systems
programming**, **backend development** or **hardware-software integration**.

<p align="center"><img src="assets/spacer.svg" width="100%" alt=""></p>

<img src="assets/sec01.svg" width="100%" alt="01 NOVA, desktop assistant, private">

<p align="center">
  <img src="assets/nova.webp" width="100%" alt="NOVA recorded from the app: it listens, runs a tool, prepares a plan, then Cyn takes over for a security scan and reports a critical finding">
</p>

A desktop assistant that runs on a local model through Ollama. Every message goes
through an intent gate first, so a plain question stays a chat and a project review
becomes a task driven by code instead of a free-running agent. File writes only
happen inside folders I allow, and every one waits for my click. When a security
task starts, the screen hands over to Cyn: Bandit, pip-audit and Semgrep find the
problems, the model only explains them.

The part I spend the most time on is making sure it never fakes work. Changes are
measured against frozen test sets before they go in.

`Python` `Ollama` `ChromaDB` `Tauri` `three.js` · private repo, happy to walk through it

<p align="center"><img src="assets/spacer.svg" width="100%" alt=""></p>

<img src="assets/sec02.svg" width="100%" alt="02 Bravo AI, mobile app, hackathon team">

<p align="center">
  <img src="assets/bravo.webp" width="100%" alt="Bravo AI recorded from the app: browsing the catalog, adding products, the cart">
</p>

A shopping assistant for Bravo supermarkets in Azerbaijan, built at Hackathon 2026 AI
with team Green Portal. The catalog, deals and cart follow the branch you are in, and
Bravo AI turns "what should I cook tonight" into a basket from that store's stock.
I built the Flutter app and connected it to a model running on our own server, so
no customer data goes to a hosted AI API. We shipped a release APK and demoed it on
a real phone.

`Flutter` `FastAPI` `PostgreSQL` `Ollama`

<p align="center"><img src="assets/spacer.svg" width="100%" alt=""></p>

<img src="assets/sec03.svg" width="100%" alt="03 Worldsmith, web app, live">

<p align="center">
  <a href="https://worldsmith.onrender.com"><img src="assets/worldsmith.webp" width="100%" alt="Worldsmith recorded from the app: writing code, growing a forest with a loop, switching engine styles"></a>
</p>

A game development course for people who don't have a strong PC. It runs in the
browser: learner code runs in a sandboxed Web Worker, the three.js scene is built
from its output, and the mission checks are plain code, so the AI never decides
whether you passed. When you get stuck, the AI coach asks you a question instead of
handing over the answer, and the server rejects any reply that gives the solution
away. On our 30-case test set, 0 of 24 hints leaked it. I built it end to end, from
the sandbox to the Python server and the deploy.

`JavaScript` `three.js` `Python` `Web Workers` · [try it live](https://worldsmith.onrender.com)

<p align="center"><img src="assets/spacer.svg" width="100%" alt=""></p>

<img src="assets/sec04.svg" width="100%" alt="04 GPU Micro-Profiler, C++17, Windows, public">

<p align="center">
  <a href="https://github.com/T1mmine/gpu-micro-profiler"><img src="assets/gpu_arch.svg" width="100%" alt="GPU Micro-Profiler architecture: NVML sampler threads feed a ring buffer and the ImGui UI, an ETW session counts DXGI presents per process for FPS and game detection, and a GDI layered HUD shows it in game"></a>
</p>

A small Windows tool that shows what an NVIDIA GPU is doing while a game runs, without
touching the game. I wanted numbers I could trust next to anti-cheat, so nothing gets
injected anywhere.

- **Sampling.** One thread per GPU reads NVML at 10 Hz (5 Hz while the HUD is up) into a
  600-slot ring buffer. The NVML wrapper is RAII and every error carries the original
  `nvmlReturn_t`. A mutex is enough at this rate, so the lock-free ring waits until
  sampling moves into kHz.
- **Real FPS.** A real-time ETW session listens to the `Microsoft-Windows-DXGI` provider
  and counts `Present` events per process over a one second window, the same idea
  PresentMon uses.
- **Knowing when a game is running.** A known-game list, or 30+ presents a second held
  for 3 seconds, so a browser repainting doesn't flip the overlay on and off.
- **The overlay.** A `WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_NOACTIVATE` window drawn
  with GDI and pushed through `UpdateLayeredWindow`: no OpenGL context while you play,
  and it never steals focus from a fullscreen game.

```cpp
// ETW consumer: keep only DXGI Present starts and count them for the process that sent them
void WINAPI eventRecordCallback(PEVENT_RECORD record) {
    auto* self = static_cast<EtwFpsCounter*>(record->UserContext);
    if (!self) return;
    if (!IsEqualGUID(record->EventHeader.ProviderId, kDxgiProviderGuid)) return;
    const USHORT id = record->EventHeader.EventDescriptor.Id;
    if (id != kDxgiPresentStart && id != kDxgiPresentMpoStart) return;
    self->onPresent(record->EventHeader.ProcessId);
}
```

**Where it stands:** the overlay moved from OpenGL to GDI and still costs frames in some
titles, so cutting its redraws is what I'm on now. Pure Vulkan and OpenGL games present
through other providers and aren't counted yet. Next up is per-kernel metrics with CUPTI.

`C++17` `Win32` `ETW` `NVML` `Dear ImGui` `CMake` · [source](https://github.com/T1mmine/gpu-micro-profiler)

<p align="center"><img src="assets/spacer.svg" width="100%" alt=""></p>

<img src="assets/sec05.svg" width="100%" alt="05 autosub, Python, Premiere Pro, public">

<p align="center">
  <a href="https://github.com/T1mmine/autosub"><img src="assets/autosub.webp" width="100%" alt="autosub: the Premiere Pro panel next to three caption styles rendered by autosub"></a>
</p>

I make YouTube Shorts and got tired of captioning them by hand. autosub listens to the
clip, times every word and renders gaming-style animated captions as a transparent layer
that sits on the track above the video. The three phones above were rendered by autosub
itself: same words, three presets.

- **Transcription on my own machine.** faster-whisper with word timestamps, on the GPU
  when CUDA is there. If cuBLAS or cuDNN fail on the first encode, it falls back to the
  CPU instead of crashing.
- **Output Premiere reads natively.** Frames are drawn with Pillow and piped into ffmpeg
  as ProRes 4444 with alpha.
- **Built around how I actually edit.** The transcript is cached per source file, so
  trying another style or another cut of the same clip only costs a render. The panel
  drops the result on the first empty track above the clip and refuses to write over a
  track that has something on it.
- **Turkish done right.** `i` becomes `İ` when captions are upper-cased, and suffixes
  Whisper splits off are joined back (`Niko 'yu` → `Niko'yu`).
- **The panel preview** uses the same animation math as the Python renderer, so what
  you see in Premiere is what you get.

`Python` `faster-whisper` `ffmpeg` `Pillow` `Premiere Pro CEP` · [source](https://github.com/T1mmine/autosub)

<p align="center"><img src="assets/spacer.svg" width="100%" alt=""></p>

<p align="center">
  <a href="https://www.linkedin.com/in/toprak-s%C3%BCmer-580b88402/"><img src="assets/footer.svg" width="100%" alt="Toprak Sümer. Open to internships and junior roles in systems, backend and hardware-software integration. LinkedIn."></a>
</p>
