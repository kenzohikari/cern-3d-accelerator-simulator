# ⚛️ 3D Particle Accelerator & CERN/FCC Collision Simulator (WebGL2)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0A84FF?style=flat-square&logo=github)](https://kenzohikari.github.io/cern-3d-accelerator-simulator/)
![Three.js](https://img.shields.io/badge/Three.js-v0.165.0-111827?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-MSAA%204x%20%2B%20SSAA%202x%20%2B%20SMAA-0284C7?style=flat-square&logo=webgl&logoColor=white)
![Zero Build](https://img.shields.io/badge/Zero--Build-Single%20HTML-6366F1?style=flat-square&logo=html5&logoColor=white)
![UI](https://img.shields.io/badge/UI-Vanilla%20CSS%20Glass%20HUD-0EA5E9?style=flat-square&logo=css3&logoColor=white)
![Language](https://img.shields.io/badge/Language-ID%20%2F%20EN-10B981?style=flat-square)
![Recorder](https://img.shields.io/badge/Recorder-MediaRecorder%20WebM%20%2B%20EBML-F43F5E?style=flat-square)

![CERN 3D Simulator Preview: Complex mode with the Daylight Diorama](./complex.png)

An interactive, **zero-build single-file HTML/WebGL2** 3D exploration and relativistic particle physics simulator spanning the entire CERN Meyrin/Prévessin complex, underground experimental caverns, the **AD + ELENA Antimatter Factory**, non-LHC physics mini-labs (**AWAKE**, **ISOLDE**, **n_TOF**), and real-time collision reconstruction inside both cylindrical (**CMS/ATLAS/ALICE**) and forward-spectrometer (**LHCb**) detectors.

> 🌐 **Live Demo (GitHub Pages):**  
> 🚀 **[Launch Simulator Live](https://kenzohikari.github.io/cern-3d-accelerator-simulator/)** *(runs directly in any WebGL2 browser, no installation required)*

---

## 🖼️ Visual Showcase

| Antimatter Factory (AD / ELENA / ALPHA) | Detector (Truth vs Reco, Pb-Pb QGP) |
| :---: | :---: |
| ![Antimatter Factory mode with AD, ELENA, and the ALPHA Penning Trap](./antimatter.png) | ![Detector mode with Pb-Pb QGP event in Reco view](./detector.png) |

---

## ✨ Key Features

### 🔭 Four-Level Interactive 3D Exploration
- **Level 1: CERN & FCC Complex Hub (`25` Clickable Facilities)**
  - Depth-layered 3D map of the **LHC (27 km)**, full proton & heavy-ion injector chain (**LINAC 4**, **PS Booster**, **LINAC 3 / LEIR**, **PS**, **SPS**), research branches (**AD/ELENA**, **ISOLDE**, **n_TOF**, **AWAKE**, **HiRadMat**), and the **91 km Future Circular Collider (FCC)** overlay (**Points PA–PL**, 48 electrical alcoves, yellow klystron galleries).
  - Coordinated daylight countryside diorama with unified surface roads (`8` animated two-way vehicles), **FR/CH border markers & flags**, **CERN Control Centre**, **Wooden Globe**, **Geneva Airport** (ATC tower & jets), hot air balloon, village clusters, and mixed forest.
  - Switchable beam flows (`Proton → LHC`, `Pb Ion → ALICE`, `Antimatter`, `FCC 100 TeV`) and **Built-in Live Branch Mini-Labs** inside the Facility Inspector for **AWAKE** (plasma wakefield density <i>n</i><sub>e</sub> slider), **ISOLDE** (<i>m/q</i> exotic isotope separator: <sup>8</sup>Li, <sup>11</sup>Be, <sup>79</sup>Zn, <sup>132</sup>Sn, <sup>224</sup>Ra), and **n_TOF** (`EAR1 185 m` / `EAR2 20 m`).
- **Level 2: Site, Shaft & Cavern Cutaway (`5` Sites, `6` Clickable Zones)**
  - Vertical geological & engineering cutaway featuring a **perforated concrete surface slab** with open **PX** & **PM** vertical shafts, **SX assembly/cryo halls** (`10` LHe silos, detector schematic mural, `5` spinning cooling tower fans, shuttle bus & parking), double-girder **overhead gantry crane hoist slider**, **UX Experimental Cavern**, radiation-shielded **US Service Cavern** (`1.9 K` cryo cold-box & 3-story DAQ mezzanine), cutaway control room, superconducting dipole tunnels, and **animated bypass cyclists**.
  - Supports **LHCb (Point 8)**, **CMS (Point 5)**, **ATLAS (Point 1)**, **ALICE (Point 2)**, and **FCC-hh Point PA (`−200 m` WHAT-IF)**.
- **Level 3A: Antimatter Factory (`AD + ELENA + Penning Trap`)**
  - Real-time 5-stage deceleration cycle: `26 GeV` PS protons → Iridium target → **AD (`182 m`)** (`3.5 GeV/c / 2.7 GeV → 5.3 MeV`) → hexagonal **ELENA (`31 m`)** (`5.3 MeV → 100 keV`) → **ALPHA Penning-Malmberg Trap** (`< 0.5 K`) → p̄p wall annihilation pion/photon star (`1.877 GeV`).
  - `9` clickable components including **AEgIS**, **BASE**, **GBAR**, **Electron Cooler**, and **RF Decelerator**, plus an interactive **Antimatter Production Scale & What-If Energy Calculator**.
- **Level 3B: 3D Collision Detector & Relativistic Reconstruction (`8` Presets)**
  - **Generator Truth vs. Detector Reco:** Compares exact generator 4-vectors against Gaussian detector smearing (<i>B</i><sub>z</sub>-dependent tracker sagitta resolution, ECAL/HCAL energy resolution, and two-zone solenoid + return-yoke bending), with 1-click toggling right on the Inspector **`TRUTH` / `RECO`** pill badge.
  - **CERN Open Data Candidate Events:** Load pre-built `H → 4ℓ (Run 1)` (`2μ 2e`) or `H → γγ (Run 2)` candidate events styled after published CERN Open Data datasets with auto-selected signal tracks around generator <i>m</i><sub>inv</sub> = `125.1–125.3 GeV` (with Gaussian detector smearing in `Reco` mode).
  - **Cylindrical Solenoid-Yoke Presets:** `H → γγ`, `H → ZZ* → 4ℓ`, `t t̄ + MET`, `Pb–Pb QGP` (`1,200` hadrons + elliptic flow <i>v</i><sub>2</sub>), plus `25–100 TeV` / up to `12 T` **WHAT-IF** presets (`Z' → μ⁺μ⁻`, `Boosted t t̄`, `Pb–Pb FCC QGP` `1,800+` hadrons).
  - **Dedicated 3D `LHCb` Forward Spectrometer:** `LHCb B⁰ → J/ψ K*⁰` preset swaps to a single-arm open spectrometer (**VELO** displaced secondary vertex → **RICH 1** → **4 Tm vertical <i>B</i><sub>y</sub> dipole** → **SciFi T1–T3** → **RICH 2** → planar **ECAL/HCAL** → **M2–M5 muon stations**).
  - Click up to `8` tracks to compute real-time invariant mass (<i>m</i><sub>inv</sub>), log events into the cumulative Truth/Reco histogram (`+50` batch simulator), and inspect the live **2D ρ–φ Transverse Mini-Map** with MET arrow.

---

## 📱 Responsive UI, Visual Engine & Recording
- **Universal Play / Pause & Power-Save Idle Engine:** Pause/Play toggle (`Space` shortcut + floating bottom control across **Complex**, **Cavern**, **Antimatter**, and **Detector**) freezes simulation clocks and automatically halts the `requestAnimationFrame` + WebGL compositor loop (`0 FPS` / zero WebGL render passes) when paused or backgrounded via `visibilitychange`, waking seamlessly on camera orbit, slider adjustment, or tab focus.
- **Clean View, Fullscreen & Guide/Shortcuts:** One-tap **HUD** toggle (`Z` shortcut on desktop, overlap-safe floating pill on mobile) hides navigation bars, drawers, telemetry cards, and 3D labels; a top-bar **Fullscreen** toggle (`F`) expands the viewport; and the **Guide & Shortcuts** modal (`?`) provides 3D navigation tips alongside full desktop keyboard shortcuts across desktop and mobile.
- **Data Sources & Physics Transparency Modal:** Built-in crisp-icon guide (`I` shortcut or Controls header button) explaining CERN public facility specs, Particle Data Group (PDG) masses, CMS/LHCb field parameters, and the distinction between parametric browser physics and research-grade GEANT4/Pythia simulations.
- **URL Deep-Linking & Shareable Views:** Supports direct query parameters (`?view=cavern&site=cms`, `?view=detector&preset=lhcb_bdecay&mode=truth`, `?sample=h4l`, `?theme=dark&lang=en`) and a 1-click **Copy Current View Link** action in the Export dialog.
- **Mobile & Desktop-Site Adaptive UX:**
  - **Mobile Portrait (`≤ 768 px`):** Frameless 2-row compact header, auto-hiding right HUD while the parameter drawer is open, and collapsed-by-default inspector/telemetry cards accessed cleanly via a live **`Info • <Selection>`** pill.
  - **Mobile Desktop Site:** Dedicated `mobile-desktop-site` layout with a shrink-fit collapsible parameter drawer, touch-friendly `38 px` top navigation pills, and automatic portrait vertical-FOV camera compensation (`46°` → up to `68°`).
- **Daylight Architectural Diorama (`Complex` & `Cavern`):** Cutaway illustration styling powered by deterministic **2D fBm (Fractal Brownian Motion)** procedural PBR textures (`terrain`, `strata`, `concrete`, `cladding`, `asphalt`), `PCFSoftShadowMap` (`2048×2048`), crisp architectural outlines (`EdgesGeometry`), and **IndexedDB v2** (`stem-3d-sim-cache`) texture caching with up to `16×` anisotropy, toggleable anytime between **Daylight Diorama** and **Dark Blueprint**.
- **4-Tier Adaptive Anti-Aliasing:**
  - **Desktop (including touchscreen PCs):** `MSAA 4×` by default + live **`SSAA 2×`** toggle (automatically disposes previous compositor buffers and disables MSAA when active).
  - **Tablet / iPad:** `MSAA 2×` by default + **`SSAA 2×`** toggle.
  - **Mobile & Mobile Desktop Site:** Lightweight **`SMAA`** pass.
- **Direct Canvas Video Recording (`Full` / `16:9` / `9:16` • `30 / 60 FPS`):**
  - Dedicated **`REC`** popover & export modal with selectable **`30 FPS` / `60 FPS`** frame-rate toggle (`5–6 Mbps` at `60 FPS`), live aspect-ratio crop framing guide (`1920×1080` / `1080×1920` desktop, `1280×720` / `720×1280` mobile), **draggable floating REC indicator pill** (`mouse` + `touch`), automatic **Web Audio + Video muxing (`vp9,opus`/`mp4`)** when audio is toggled on, and a built-in **EBML binary `Duration` patcher** so recorded `.webm` files display accurate duration and full timeline seeking on desktop and mobile players.
- **Hybrid Data Sonification Audio (Optional, Default OFF):** Zero-dependency Web Audio synthesizer (`A` hotkey or speaker button in the bottom bar) combining an RF approach sweep, tactile sub-bass impact at `t = 0`, ECAL/Muon/HCAL particle chimes scaled to `pT` and `sqrt(s)`, track-selection resonance pings, and Antimatter annihilation bursts, while automatically suspending `AudioContext` on pause or tab switch to save battery.
- **Full Data & App Export (with Download Confirmation):** Export kinematics & histogram as **JSON**, **Tracks CSV**, **Histogram CSV**, **HD PNG snapshot**, **Shareable URL**, or a clean **standalone `.html` copy** via an inline confirmation bar that prevents accidental mobile taps.
- **Bilingual (`ID` / `EN`) & Persistent Preferences:** Language, diorama theme, recording aspect ratio, `30 / 60 FPS` preference, and `SSAA 2×` persist automatically via `localStorage`.

---

## ⌨️ Keyboard Shortcuts (Desktop)

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause simulation across all 4 view modes (enters power-save idle on Pause) |
| `C` | Fire new collision (Detector) or trigger p̄p annihilation (Antimatter) |
| `R` | Reset camera & replay |
| `F` | Toggle Fullscreen viewport |
| `H` | Toggle left parameter drawer |
| `Z` | Hide / Show all HUD overlays |
| `T` | Switch **Daylight Diorama** / **Dark Blueprint** (`Complex` & `Cavern`) |
| `M` | Switch **Truth** / **Reco** reconstruction mode (`Detector`) |
| `A` | Toggle Hybrid collision audio & REC audio capture (default OFF) |
| `1` – `4` | Switch top view tabs (`Complex`, `Cavern`, `Antimatter`, `Detector`) |
| `I` | Open / close Data Sources & Physics Model modal |
| `E` | Open / close Export Simulation Data & Media modal |
| `?` | Open / close Guide & Keyboard Shortcuts modal |
| `Esc` | Close active modal/popover or restore hidden HUD |

---

## 🚀 Running Locally

Because the simulator loads **Three.js `v0.165.0`** via ES Module `importmap` (`cdn.jsdelivr.net`), no build step or package installation is required:

1. Download or clone this repository.
2. Serve locally (recommended for ES Modules & IndexedDB):
   ```bash
   npx serve .
   # or
   python -m http.server 8000
   ```
3. Open `http://localhost:8000/` (serves `index.html`) in any WebGL2-capable browser (Chrome, Edge, Firefox, Safari).

---

## 🛠️ Tech Stack
- **Rendering:** WebGL2, Three.js (`v0.165.0`), ACES Filmic Tone Mapping, `EffectComposer`, `UnrealBloomPass`, `SSAARenderPass`, `SMAAPass`, custom GLSL shaders.
- **Physics & Math:** Relativistic `FourVector` Lorentz boosts, exact 2-body phase-space decays, Breit-Wigner resonance sampling, piecewise analytical <i>B</i><sub>z</sub> helix & <i>B</i><sub>y</sub> vertical dipole stepping.
- **Storage & Media:** Procedural 2D fBm textures cached in **IndexedDB v2**, `localStorage` preferences, synchronous 2D proxy canvas capture, `MediaRecorder`, and EBML WebM `Duration` binary injection.

---

## 📋 Recent Highlights
- **Hybrid Web Audio Sonification + REC Audio Muxing:** Added an optional (default OFF) Web Audio synthesizer (`A` shortcut / speaker icon) combining a tactile collision impact with CERN-style ECAL/Muon/HCAL data sonification, track-pick chimes, and Antimatter annihilation bursts, automatically muxed into `MediaRecorder` (`opus`/audio track) when enabled and suspended during idle pause.
- **Universal Pause & Power-Save Idle Mode:** Added a dedicated Play/Pause (`Space`) + live `Aktif` / `Idle • Power Save` control bar across **Complex**, **Cavern**, and **Antimatter** alongside **Detector**, backed by an on-demand `requestAnimationFrame` scheduler (`0 FPS` / zero GPU render passes when paused or backgrounded via `visibilitychange`, waking smoothly on camera orbit or control changes).
- **UI Polish, Guide Modal & Fullscreen Shortcuts:** Replaced pixelated Unicode/emoji glyphs (`ⓘ`, `⌨`, `✕`, `★`, `⇄`, `🔗`, `●`, `■`, `⋮⋮`) with crisp vector inline SVGs, styled custom thin scrollbars inside the rounded glass drawer/cards/modals, upgraded the `?` modal into **Guide & Shortcuts** (accessible on both desktop and mobile), and added top-bar **Fullscreen** (`F`) plus `M` (Truth/Reco), `I` (Data Sources), and `E` (Export) shortcuts.
- **Recorder & Export UX Polish:** Added a selectable **`30 FPS` / `60 FPS`** recording toggle (`5–6 Mbps` at `60 FPS`), single-line REC popover header, and an auto-scrolling inline download confirmation bar in the Export modal.
- **Physics Credibility & Shareability:** Added the **Data Sources & Physics Model** modal, embedded `H → 4ℓ` & `H → γγ` CERN Open Data-style candidate loader, tightened `LHCb B⁰` muon forward acceptance (`100%` reach `M2–M5` muon stations), added 1-click `TRUTH / RECO` badge switching, and introduced URL deep-linking (`?view=...&site=...&preset=...`) with a 1-click **Copy Link** export action.
- **Clean View & Social Preview:** Added **Hide HUD** toggle (`HUD` button + `Z` / `Esc` shortcuts) across Desktop, Mobile Portrait, and Mobile Desktop Site; `1200×630` `preview.png` with Open Graph & Twitter Card image metadata.
- **Mobile & Desktop-Site UI Overhaul:** Frameless 2-row mobile header, shrink-fit collapsible parameter drawer, touch-friendly top pills, automatic portrait FOV widening (`46°` → `68°`), and collapsed-by-default object inspector accessed via a live `Info • <Selection>` pill.
- **Cavern & Complex Diorama Upgrades:** Perforated concrete surface slab (`PX`/`PM` open vertical shafts), aligned crane girder, SX schematic mural, 3-story DAQ mezzanine, cutaway control room, animated bypass cyclists, unified Complex road/river/FR-CH border geography, 8 two-way animated vehicles, and AD/ELENA roof z-fighting fix.


---

## 📚 References & Credits

### Scientific References
- **Particle Data Group (PDG):** resonance and particle masses (H⁰, Z⁰, W±, t, J/ψ, B⁰) and decay constants. [pdg.lbl.gov](https://pdg.lbl.gov/)
- **CERN Open Data Portal:** published Run 1 and Run 2 datasets that inspire the `H → 4ℓ` and `H → γγ` candidate events. [opendata.cern.ch](https://opendata.cern.ch/)
- **CERN public pages:** LHC (27 km, Run 3 at 13.6 TeV), injector chain (LINAC 4/3, PSB, LEIR, PS, SPS), AD/ELENA antimatter cycle, ISOLDE, n_TOF, AWAKE, HiRadMat, and the FCC-hh study (91 km). [home.cern](https://home.cern/)
- **Experiment collaborations:** public detector layouts and field parameters of CMS, ATLAS, ALICE, and LHCb. [cms.cern](https://cms.cern/), [atlas.cern](https://atlas.cern/), [alice-collaboration.web.cern.ch](https://alice-collaboration.web.cern.ch/), [lhcb-outreach.web.cern.ch](https://lhcb-outreach.web.cern.ch/)

### Visual Credits
- The **Daylight Diorama** palette and some scene elements (meadow and Jura slope colors, hot air balloon) are inspired by the illustration style of **Max Degtyarev** (reference: [The map of CERN and cutaway illustration of LHCb, r/CERN](https://www.reddit.com/r/CERN/comments/8xnwz1/the_map_of_cern_and_cutaway_illustration_of_lhcb/)). All geometry and textures in this project are generated procedurally, and no original artwork is embedded.

### Disclaimer
This is an independent educational project. It is **not** an official CERN product and is not affiliated with CERN or the LHC experiments. Collisions use a parametric relativistic 4-vector model with Gaussian detector smearing, not research-grade GEANT4/Pythia simulation or raw CERN Open Data `.root` streams.
