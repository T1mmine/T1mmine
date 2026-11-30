<p align="center">
  <img src="assets/header.svg" width="100%" alt="Toprak Sümer. I build software that runs close to the hardware.">
</p>

I'm a final-year Computer Engineering student. Most of what I build started as
something I wanted for myself: an assistant that runs on my own machine, a GPU
monitor that reads the hardware without touching the game, a caption tool for my
YouTube Shorts. I'm looking for an internship or junior role in **systems
programming**, **backend development** or **hardware-software integration**.

<br>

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

<br>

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

<br>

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

<br>

<img src="assets/sec04.svg" width="100%" alt="04 Tools: GPU Micro-Profiler and autosub, public">

<p align="center">
  <a href="https://github.com/T1mmine/gpu-micro-profiler"><img src="assets/gpu.svg" width="49%" alt="GPU Micro-Profiler"></a>
  <a href="https://github.com/T1mmine/autosub"><img src="assets/autosub.svg" width="49%" alt="autosub"></a>
</p>

**[GPU Micro-Profiler](https://github.com/T1mmine/gpu-micro-profiler)** reads live
counters through NVML and counts game FPS from DXGI Present events over ETW, with
nothing injected into the game. Its in-game overlay never steals focus from a
fullscreen game. Making that overlay cheap is the fight I'm in right now: it moved
from OpenGL to GDI and still costs frames in some titles. `C++17` `Win32` `ETW` `NVML`

**[autosub](https://github.com/T1mmine/autosub)** makes word-timed, animated captions
for my Shorts. It transcribes on my own machine with faster-whisper, renders a
transparent ProRes layer and drops it on the timeline from a Premiere Pro panel.
`Python` `ffmpeg` `CEP`

<br>

<p align="center">
  <a href="https://www.linkedin.com/in/toprak-s%C3%BCmer-580b88402/">LinkedIn</a>
</p>
