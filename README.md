<p align="center">
  <img src="assets/hero-banner.png" alt="Sujal Sharma — SY BSc Data Science & Analytics | Building ideas into intelligent, interactive experiences." width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/BSc%20Data%20Science%20%26%20Analytics-VES%20College-252A35?style=flat-square&labelColor=111318" alt="SY BSc Data Science at VES College" />
  <img src="https://img.shields.io/badge/Focus-Applied%20ML%20%E2%80%A2%20Audio%20DSP%20%E2%80%A2%20Systems-F97316?style=flat-square&labelColor=252A35" alt="Focus: Applied ML, Audio DSP, Systems" />
  <img src="https://img.shields.io/badge/Target-MS%20in%20Germany-252A35?style=flat-square&labelColor=111318" alt="Aiming for MS in Germany" />
  <a href="mailto:aizenn2826@gmail.com"><img src="https://img.shields.io/badge/Contact-aizenn2826%40gmail.com-FBBF24?style=flat-square&labelColor=252A35" alt="Email Sujal Sharma" /></a>
</p>

---

## About Me

I am a second-year **BSc Data Science & Data Analytics** student at **VES College** (India), building end-to-end software projects that combine signal processing, applied machine learning, backend engineering, and real-time 3D web interfaces.

I learn primarily by taking ideas from first principles to working software—measuring failure cases honestly, documenting architectural trade-offs clearly, and testing real pipelines instead of stopping at tutorial notebooks. Longer term, I am preparing for graduate studies (**MS in Data Science / Computer Science in Germany**) with a focus on machine learning systems, audio intelligence, and software engineering.

---

## Featured Projects

### 1. Samba Beatmaster — Music Intelligence, 3D Rhythm Engine & 1v1 Battle

<p align="center">
  <a href="https://github.com/Sujal-Sharma-Codes/samba-beatmaster">
    <img src="assets/card-samba-beatmaster.png" alt="Samba Beatmaster" width="100%" />
  </a>
</p>

**Repository:** [`Sujal-Sharma-Codes/samba-beatmaster`](https://github.com/Sujal-Sharma-Codes/samba-beatmaster) &nbsp;&bull;&nbsp; **License:** MIT &nbsp;&bull;&nbsp; **Status:** Active (`CI passing` — `333` backend tests, `19` frontend checks)

An end-to-end music intelligence and 4-lane rhythm game where uploaded audio is analyzed locally to drive adaptive charts, 3D Three.js environments, and real-time 1v1 Socket.IO battles.

- **Signal Processing & Unsupervised Clustering:** Computes tempo (`librosa`), beat timestamps, onset envelopes, 4-band frequency energy (`low`, `low-mid`, `high-mid`, `high`), spectral centroid/flux, and K-Means (`k = 3`) intensity segments (`LOW` / `MEDIUM` / `HIGH`).
- **Systems & Deterministic Parity:** Runs FastAPI REST/DSP analysis (`:8000`) independently from the Socket.IO 1v1 Battle server (`:8001`) so CPU-intensive decoding never stalls match sync; maintains bit-exact `planchart-2` parity between TypeScript and Python.
- **Persistence & Transparency:** Stores shared scores in SQLite (`samba-beatmaster` leaderboard router) with optional PostgreSQL config, and documents DSP limits candidly (octave `0.5x/1x/2x` ambiguity, lack of stem separation, LAN trust boundaries).

| Audio Analysis View (`librosa` + Spectrogram) | Ember Highway 3D World (`Three.js` WebGL) |
|---|---|
| ![Samba Beatmaster Analyse View](assets/previews/samba_analyse.jpg) | ![Samba Beatmaster Ember World](assets/previews/samba_world_ember.jpg) |

**Stack:** `Python` &bull; `FastAPI` &bull; `Librosa` &bull; `scikit-learn` &bull; `Numba` &bull; `Socket.IO` &bull; `SQLite` &bull; `React 18` &bull; `TypeScript` &bull; `Three.js` &bull; `Web Audio API` &bull; `Electron`

---

### 2. Sound Reactor v2 — 3D Audio-Reactive Starfighter, Campaign & Boss Combat

<p align="center">
  <a href="https://github.com/Sujal-Sharma-Codes/sound-reactor">
    <img src="assets/card-sound-reactor.png" alt="Sound Reactor v2" width="100%" />
  </a>
</p>

**Repository:** [`Sujal-Sharma-Codes/sound-reactor`](https://github.com/Sujal-Sharma-Codes/sound-reactor) &nbsp;&bull;&nbsp; **License:** MIT &nbsp;&bull;&nbsp; **Status:** Active (`v2.0.0`, `8` backend `pytest` checks + Vite build verified)

A 3D cyber-tunnel starfighter experience where offline Librosa frequency analysis and live Web Audio FFT choreograph acoustic sections (`intro`, `cruise`, `build`, `drop`, `climax`), Story Campaign sectors, and rhythm-synced Boss encounters.

- **Pre-Computed Multi-Band Timeline & Acoustic Phasing:** Extracts Bass (`20–250 Hz`), Midrange (`250–2000 Hz`), Treble (`2–10.5 kHz`), RMS, onset strength, spectral centroid, and a 24-band log spectrum, cached atomically under content-addressed `.npz` keys with single-flight `Future` deduplication.
- **Story Campaign, Bosses & Active Flight Mechanics:** Includes 4 built-in tracks (`Cosmic Drift`, `Neon Overdrive`, `Hypercore Pulse`, `Phase Collapse` `152 BPM`), 4 distinct procedural 3D Bosses (`SUB-WARDEN`, `PRISM-LATTICE`, `HYPERCORE OVERLORD`, `ENTROPY ARCHITECT`), adaptive `SHADOW CORE` bosses on custom uploads, `SHIFT` Phase Dash, `8×` Resonance Overdrive, Web Audio synth SFX, and beat-synced `SPACE` Harmonic Rail Beams.
- **Custom Three.js Bloom & MediaPipe Hands:** Implements half-resolution HDR `FastBloomPass` fused into ACES Filmic tone-mapping alongside optional local WASM webcam hand-gesture steering (`@mediapipe/tasks-vision`).

| Story Campaign Select & Sonic Profile | 3D Boss Combat (`SUB-WARDEN` & Rail Beam) |
|---|---|
| ![Sound Reactor Story Campaign](assets/previews/reactor_menu.png) | ![Sound Reactor 3D Boss Battle](assets/previews/reactor_gameplay.png) |

**Stack:** `Python` &bull; `FastAPI` &bull; `Uvicorn` &bull; `Librosa` &bull; `NumPy` &bull; `SciPy` &bull; `SoundFile` &bull; `Pydantic` &bull; `Three.js` &bull; `GLSL` &bull; `Vite` &bull; `Web Audio API` &bull; `MediaPipe Hands`

---

### 3. Unidirectional Threat Detection — Inbound-Only Brute Force & Spray Classifier

<p align="center">
  <a href="https://github.com/Sujal-Sharma-Codes/unidirectional-threat-detection">
    <img src="assets/card-unidirectional-threat.png" alt="Unidirectional Threat Detection" width="100%" />
  </a>
</p>

**Repository:** [`Sujal-Sharma-Codes/unidirectional-threat-detection`](https://github.com/Sujal-Sharma-Codes/unidirectional-threat-detection) &nbsp;&bull;&nbsp; **License:** MIT &nbsp;&bull;&nbsp; **Status:** Working prototype with Flask SSE console

An intrusion-detection pipeline built for scenarios where a passive network tap or data diode observes **only inbound traffic**—deliberately excluding login success outcomes and response-side (`Bwd_*`) flow features to prevent label leakage.

- **7 Inbound Windowed Features:** Aggregates attempts per source IP across `60 s` windows (`attempts_in_window`, `unique_usernames_in_window`, interarrival timing statistics, and request payload size variation).
- **Single-Engine Parity (`Flask` + `SSE`):** Embeds `live_monitor.py` as a background thread inside the Flask process feeding `event_bus.py` so CLI verdicts and the browser monitoring table share the exact same model predictions (`NORMAL` vs `ATTACK`) alongside separate heuristic pattern hints.
- **Verified Self-Generated Benchmark:** Evaluated on `783` labeled windows derived from `3,548` simulated socket login attempts (`587 train` / `196 test`): `97.45%` accuracy, `100.0%` attack precision, `89.13%` attack recall (`0.9425` F1, `0` false positives across `150` normal test windows).

<p align="center">
  <img src="assets/previews/threat_dashboard.png" alt="Unidirectional Threat Detection Live Console" width="100%" />
</p>

**Stack:** `Python` &bull; `scikit-learn` (`RandomForestClassifier`) &bull; `pandas` &bull; `NumPy` &bull; `Joblib` &bull; `Flask` &bull; `Server-Sent Events` &bull; `HTML5 / CSS3 / JavaScript`

---

## Verified Technology Stack

Every technology below is actively used inside repositories in this portfolio:

| Category | Verified Technologies |
|---|---|
| **Programming Languages** | `Python`, `TypeScript`, `JavaScript`, `SQL`, `HTML5 / CSS3`, `GLSL` |
| **Data Science, ML & DSP** | `Librosa`, `NumPy`, `pandas`, `scikit-learn`, `SciPy`, `Numba`, `PyTorch`, `Hugging Face transformers / diffusers`, `Joblib` |
| **Backend & Real-Time** | `FastAPI`, `Uvicorn`, `Flask` (`Server-Sent Events`), `Socket.IO` (`python-socketio`), `Pydantic` |
| **Frontend & 3D Interaction** | `React 18`, `Three.js`, `Vite`, `Web Audio API`, `HTML5 Canvas`, `MediaPipe Tasks Vision` |
| **Databases & Persistence** | `SQLite` (`sqlite3`), Atomic JSON state stores |
| **Security & Networking Utilities** | `Scapy`, `pynput`, Socket-based traffic simulation |
| **Tooling & Testing** | `Git & GitHub`, `GitHub Actions CI`, `pytest`, `Electron`, `Jupyter Notebook / Google Colab` |

---

## Foundations & Internship Coursework

Alongside full applications, earlier repositories document core fundamentals and internship tasks completed at **Prodigy InfoTech**:

| Repository | Focus | Summary |
|---|---|---|
| [`atm-system`](https://github.com/Sujal-Sharma-Codes/atm-system) | Python CLI | Early beginner banking session CLI practicing input validation and menu state loops |
| [`PRODIGY_CS_01`](https://github.com/Sujal-Sharma-Codes/PRODIGY_CS_01) – [`05`](https://github.com/Sujal-Sharma-Codes/PRODIGY_CS_05) | Cyber Security | Python exercises covering Caesar Cipher, pixel image manipulation, password complexity scoring, keylogging, and Scapy packet inspection |
| [`PRODIGY_GA_01`](https://github.com/Sujal-Sharma-Codes/PRODIGY_GA_01), [`GA-2`](https://github.com/Sujal-Sharma-Codes/Prodigy-GA-2), [`GA-3`](https://github.com/Sujal-Sharma-Codes/Prodigy-GA-3), [`GA-4real`](https://github.com/Sujal-Sharma-Codes/Prodigy-GA-4real), [`GA-5`](https://github.com/Sujal-Sharma-Codes/Prodigy-GA-5) | Generative AI | Jupyter notebooks exploring GPT-2 fine-tuning, Stable Diffusion v1.5, Markov text chains, Pix2Pix cGANs, and VGG19 neural style transfer |
| [`certifications-`](https://github.com/Sujal-Sharma-Codes/certifications-) | Credentials | Prodigy InfoTech Cyber Security internship completion record |

---

## Current Learning Interests

- **Applied Audio & Signal Intelligence:** Beat-tracking robustness, real-time spectral visualization, and lightweight feature caching.
- **ML Systems Engineering:** Designing leak-free behavioral datasets, deterministic preprocessing pipelines, and honest evaluation protocols.
- **Interactive Web Systems:** Bridging Python analytical backends with typed React, WebGL2 shaders, and low-latency messaging.

---

## Contact

- **GitHub:** [github.com/Sujal-Sharma-Codes](https://github.com/Sujal-Sharma-Codes)
- **Email:** [aizenn2826@gmail.com](mailto:aizenn2826@gmail.com)
- **Institution:** VES College — BSc Data Science & Data Analytics (India)

*Focused on building practical software, measuring real behavior honestly, and growing one system at a time.*
