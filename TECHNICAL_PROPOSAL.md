# JANI AI — Technical Proposal & Architecture Analysis

| Field | Value |
|---|---|
| Document | Technical Proposal v0.1 (Phase 1 — Research & Architecture) |
| Date | 2026-11-03 |
| Status | **DRAFT — awaiting owner approval. No implementation has started.** |
| Budget constraint | PKR 0 (mandatory) |
| Source | `Personal AI Device Control System — Project Requirements Document` (JANI AI) |

> Rule followed: no code is written until this architecture is reviewed and approved by the owner.

---

## Table of Contents

1. [Feasibility Summary](#1-feasibility-summary)
2. [Conflicts and Limitations (Know These Up Front)](#2-conflicts-and-limitations-know-these-up-front)
3. [Proposed System Architecture](#3-proposed-system-architecture)
4. [Remote Connectivity at Zero Cost](#4-remote-connectivity-at-zero-cost)
5. [Remote Desktop](#5-remote-desktop)
6. [AI Agent — How It Controls Windows](#6-ai-agent--how-it-controls-windows)
7. [Voice & Roman Urdu](#7-voice--roman-urdu)
8. [Hybrid AI at Zero Cost](#8-hybrid-ai-at-zero-cost)
9. [Security & Privacy Design](#9-security--privacy-design)
10. [Mobile Application](#10-mobile-application)
11. [Data Model (SQLite)](#11-data-model-sqlite)
12. [Communication Flow](#12-communication-flow)
13. [Cost Analysis](#13-cost-analysis)
14. [Future Connectivity (Phase 2+ / Phase 8) — What Is Realistic](#14-future-connectivity-phase-2--phase-8--what-is-realistic)
15. [Multi-Device & Bidirectional Control](#15-multi-device--bidirectional-control)
16. [Minimum V1 Prototype](#16-minimum-v1-prototype)
17. [Mapping to the Requirement Phases](#17-mapping-to-the-requirement-phases)
18. [Risk Register](#18-risk-register)
19. [Unresolved Questions (Need Owner Answers)](#19-unresolved-questions-need-owner-answers)
20. [Confirmed Requirements vs Pending Decisions](#20-confirmed-requirements-vs-pending-decisions)
21. [Summary (Roman Urdu)](#21-summary-roman-urdu)

---

## 1. Feasibility Summary

| Requirement | Feasible at PKR 0? | Notes |
|---|---|---|
| Phone → laptop over the internet (V1) | ✅ Yes | Via a free mesh VPN — no port forwarding, no VPS. |
| Full remote desktop (view, mouse, click, double-click, scroll, keyboard) | ✅ Yes | Use an existing open-source tool rather than building one from scratch. |
| AI actually performing tasks (apps, files, run projects) | ✅ Yes, with limits | Reliable for files / apps / shell / projects; less reliable for clicking *inside* apps like Claude / ChatGPT desktop. |
| Multi-step task execution | ✅ Yes | LLM produces a plan; executor runs it step by step and reports. |
| English / Urdu / Roman Urdu understanding | ✅ Yes | Cloud LLMs handle it well; small local models noticeably weaker. |
| Push-to-talk voice | ✅ Yes | Open-source Whisper or Android built-in speech recognizer. |
| Wake word "Jani" | ⚠️ Partially | Doable, but battery cost + Android permanent notification requirement; "Jani" is short → false triggers likely. |
| Hybrid cloud + local AI | ✅ Yes | Cloud is **free-tier with rate limits**, not unlimited. |
| Security (pairing, encryption, revocation, logs) | ✅ Yes | |
| Task history, permission requests, confirmation prompts | ✅ Yes | |
| Multi-device in the future | ✅ Yes | Architecture supports it from day one. |
| Bidirectional (laptop/other device controlling phone) | ⚠️ Limited | Android (non-root) restricts this: screen capture needs per-session consent; input needs an Accessibility service. |
| Remote power-on of a **shut-down** laptop | ❌ Not realistic without extra hardware | See §14. |
| Laptop with no Wi-Fi at its location | ❌ Not without some other connection | The laptop needs *some* internet path. |
| Internet sharing between remote devices | ❓ Unclear | Requirement needs clarification (Q9). |

---

## 2. Conflicts and Limitations (Know These Up Front)

1. **Laptop must be ON, awake, logged in and unlocked for GUI automation.**
   Windows blocks UI automation on the lock screen and on UAC prompts (secure desktop). File / shell tasks still work while locked; opening/clicking apps does not. Leaving the laptop unlocked at home is a physical-security trade-off. The remote-desktop tool (RustDesk) *can* unlock it when *you* type the password yourself. **The AI should never hold your Windows password.**

2. **Sleep kills everything.** Power plan must be: "never sleep on AC", "lid close = do nothing". A sleeping laptop cannot receive commands.

3. **Free cloud AI ≠ unlimited.** Every free provider has per-minute and per-day limits, and these change without notice. Some free tiers (e.g. Google Gemini API free tier) **may use your prompts to improve their products** — a privacy cost, not a money cost.

4. **Connectivity service (Tailscale) is free but not fully open source.** Client is open source; the coordination server is proprietary. Its free Personal plan is generous but is still a third-party free tier. A fully self-hosted alternative (Headscale) needs an always-on public server, which conflicts with "no VPS / no hardware".

5. **"Run it in VS Code"** — the VS Code integrated terminal is hard to drive reliably from outside. Reliable approach: open the project in VS Code **and** the agent runs the command in its own managed terminal so it can read output and errors. (Q6.)

6. **Automating Claude / ChatGPT / other Electron desktop apps by clicking is brittle.** They expose little to Windows UI Automation. Plan: launch commands + keyboard shortcuts first, vision-based clicking as a slow last resort. Commands like "Claude mein new session create karo" will be best-effort.

7. **"Never assume" vs "act autonomously".** Resolved with a confidence threshold: clear command → execute; ambiguous (e.g. "mera project" matches several folders) → ask the user.

8. **Image generation appears in an example** ("Mujhe aik image generate kr k do") but not in the feature list. Not added unless confirmed (Q7). Free image generation is quota-limited in cloud or needs a decent GPU locally.

9. **Resource contention.** Local Whisper + local LLM run on the same laptop you may be using / running projects on. Weak hardware → slow responses.

10. **Third-party account dependency.** Tailscale requires login via Google / GitHub / Microsoft etc. If that account or service is unavailable, connectivity fails.

---

## 3. Proposed System Architecture

### 3.1 High-level diagram

```
┌──────────────── Android phone (Flutter app "Jani") ────────────────┐
│ Text input │ Push-to-talk mic │ Wake word (later) │ Status         │
│ Task history │ Confirmation prompts │ Error notifications          │
│ "Remote Desktop" button → launches RustDesk (deep link)            │
└───────────────┬────────────────────────────────────────────────────┘
                │ WebSocket (JSON messages) + app-level auth (device key)
                │ inside a Tailscale WireGuard tunnel (encrypted; P2P or relayed)
┌───────────────▼──────────── Windows laptop ────────────────────────┐
│ JANI Agent (Python, runs in the logged-in user session at logon)   │
│  ├─ Gateway: WebSocket server bound ONLY to the Tailscale IP       │
│  ├─ Auth / Pairing: device keys, sessions, revocation list         │
│  ├─ Speech: faster-whisper (local)  [optional cloud fallback]      │
│  ├─ Brain (reasoning) ── Router:                                    │
│  │     1. Rule / intent fast-path (offline, instant)                │
│  │     2. Local LLM via Ollama (offline, medium tasks)              │
│  │     3. Free cloud LLM (complex planning, error analysis)         │
│  ├─ Policy Engine: risk check on every action (safe/confirm/deny)   │
│  ├─ Executor (NO AI here): whitelisted tools only                   │
│  │     apps · files · shell-in-project · VS Code · browser · UIA    │
│  └─ Store: SQLite (devices, sessions, tasks, audit log, projects)   │
│                                                                     │
│ RustDesk (host) — separate open-source process for screen control  │
│ Tailscale client — provides 100.x.x.x private address              │
└────────────────────────────────────────────────────────────────────┘
```

### 3.2 Core principle — separation of reasoning and execution

The AI **never executes anything directly**. The LLM only outputs a structured plan, e.g.

```json
[
  { "tool": "create_folder", "args": { "path": "~/Downloads/Projects" } }
]
```

→ the **Policy Engine** checks each step → only the **Executor** touches Windows. This is the "separation between AI reasoning and command execution" required in §16 of the requirements.

### 3.3 Component choices and reasons

| Component | Choice | Reason | Alternative considered |
|---|---|---|---|
| Mobile app | **Flutter** | Owner's existing stack; Android-first, iOS possible later | Native Kotlin |
| Laptop agent | **Python** | Strongest free Windows automation ecosystem (`pywinauto`/`uiautomation`, `pyautogui`, `mss`); first-class Whisper & Ollama clients | Node/TypeScript (weaker Windows UI automation) |
| Transport | **WebSocket over Tailscale** | Bidirectional, streams task progress & output in real time | HTTP polling, gRPC |
| Agent hosting | **User-session process started at logon via Task Scheduler** | Windows Services run in "Session 0" and **cannot see or click the user's desktop** | Windows Service (rejected for GUI work) |
| Storage | **SQLite on the laptop** | Zero cost, no cloud DB needed | Any hosted DB (unnecessary) |
| Remote desktop | **RustDesk (direct IP over Tailscale)** | Open source, Android client, handles lock screen, shows same session the agent uses | Windows RDP, custom WebRTC |
| Connectivity | **Tailscale (free Personal plan)** | Works behind CGNAT, encrypted, zero config | NetBird, ZeroTier, Cloudflare Tunnel |

---

## 4. Remote Connectivity at Zero Cost

### 4.1 Recommendation: Tailscale (free Personal plan)

WireGuard-based mesh VPN. Install on laptop + phone, log in with the same account → each device gets a private `100.x.x.x` address.

- Works behind home routers and **CGNAT** (common on PTCL / mobile data in Pakistan).
- Tries direct peer-to-peer first; falls back to free relays (DERP) if P2P fails (slower but works).
- End-to-end encrypted; only your devices can reach the laptop. **Nothing is exposed to the public internet.**
- Remove a device in the admin panel → access cut immediately.

### 4.2 Comparison

| Option | Cost | Open source | CGNAT-friendly | Notes |
|---|---|---|---|---|
| **Tailscale** | Free personal tier | Client yes, coordination server no | Yes | Easiest, most reliable. **Recommended for V1.** |
| NetBird | Free cloud tier, or self-host | Fully | Yes | Self-hosting needs a public server (conflicts with no-VPS). |
| ZeroTier | Free tier (device-limited) | Partly | Yes | Fine, less polished on Android. |
| Headscale (self-hosted Tailscale control server) | Free software | Fully | Yes | Needs an always-on public server → conflicts with constraints. |
| Cloudflare Tunnel | Free | No | Yes | Designed around public HTTP endpoints; worse fit for a command channel. |
| Port forwarding + DDNS | Free | n/a | **No** | Often impossible due to CGNAT; exposes a port to the internet. **Not recommended.** |

> Free-tier limits (device counts, users) must be re-verified at implementation time; they change.

### 4.3 App-level authentication on top of the VPN

So that a compromised tailnet alone is not enough:

- QR-code pairing shown on the laptop.
- Phone stores its device key in **Android Keystore** (`flutter_secure_storage`).
- Laptop stores secrets with **Windows DPAPI**.
- Every message authenticated (signed with device key / session token).
- Agent binds **only** to the Tailscale interface, never `0.0.0.0`.

---

## 5. Remote Desktop

### 5.1 Recommendation: RustDesk

Open source (AGPL). Windows host + Android client, connecting **directly over the Tailscale IP** → no RustDesk relay server required.

- Live screen, mouse, click, double-click, scroll, keyboard, file transfer.
- Can handle the Windows lock screen (you type the password).
- Shows the **same desktop session** the agent works on — you can watch the AI work.
- The Jani app gets a "Remote Desktop" button that launches RustDesk.

### 5.2 Comparison

| Option | Cost | Pros | Cons |
|---|---|---|---|
| **RustDesk over Tailscale** | Free, OSS | Full control, lock-screen capable, same session as agent | Separate app from Jani (in V1) |
| Windows RDP + free Microsoft client | Free (needs Windows Pro) | Excellent quality | RDP **takes over the console session and locks it on disconnect** → breaks the agent's GUI automation afterwards |
| Public RustDesk relay servers | Free | No setup | Shared, can be slow / unreliable; unnecessary with Tailscale |
| Custom (WebRTC + input injection) inside Jani | Free | Fully integrated in one app | Weeks of work to reach what RustDesk already does; possible later (Q3) |
| Commercial tools (TeamViewer, AnyDesk, Chrome Remote Desktop) | Free personal use / proprietary | Easy | Proprietary, commercial-use detection, or not integrable — not preferred |

---

## 6. AI Agent — How It Controls Windows

### 6.1 Tool layer (V1 set, all whitelisted)

| Category | Tools | Implementation |
|---|---|---|
| Apps | `open_app`, `close_app`, `focus_window`, `list_windows` | Start-menu AppUserModelID, known `.exe` paths, `pywinauto` |
| Browser | `open_url` | Default browser or `chrome.exe <url>` |
| Files | `create_file`, `create_folder`, `rename`, `move`, `copy`, `read_file`, `search_files`, `open_file`, `delete` | Python `pathlib` / `shutil`. Delete → **Recycle Bin** by default; permanent delete requires confirmation |
| Projects | `find_project`, `open_in_vscode`, `run_project`, `get_output`, `stop_project` | Project registry + auto-detect (`package.json`, `pubspec.yaml`, `requirements.txt`, etc.) to pick the run command |
| Shell | `run_command` (inside an allowed directory only) | Captured stdout/stderr so the AI can read errors |
| Fallback GUI | `screenshot`, `click_element`, `type_text`, `hotkey` | Windows UI Automation first, coordinates last |

New applications are added as new tool modules (modular architecture).

### 6.2 Worked example — "Jani, mera Caption AI project open karo aur VS Code mein run kar do"

```
User (voice/text)
   │
   ▼
Router ──► LLM plan:
           1. find_project("Caption AI")
           2. open_in_vscode(path)
           3. detect run command
           4. run_project(path, cmd)
           5. observe output
   │
   ▼
Policy Engine: all steps "safe" (inside a registered project) → allowed
   │
   ▼
Executor:
  1. Registry lookup → fuzzy search under configured roots
     └─ if 2+ matches → ASK user which one (no assumption)
  2. `code "D:\...\caption-ai"`
  3. pubspec.yaml found → `flutter run` (or package.json → `npm run dev`)
  4. Run in managed terminal; stream output to phone
  5. Error? → cloud LLM analyses output → explains → ASKS permission
     before trying any alternative fix
   │
   ▼
Result reported to phone + saved to task history & audit log
```

### 6.3 Policy engine — risk levels

| Level | Behaviour | Examples |
|---|---|---|
| **Safe** | Runs immediately | Open app, open URL, create folder/file, search, read, run a registered project |
| **Confirm** | Requires "Yes" on the phone | Delete, overwrite, permanent delete, installing software, shell commands outside a project, anything the LLM flags as destructive, any alternative approach after an error |
| **Denied** | Never runs | Formatting drives, registry edits, disabling security software, touching credential stores, modifying the agent's own policy |

- Lists are **configured by the owner, not by the AI**.
- Content the agent reads (files, web pages, command output) is treated as **data, never instructions** (prompt-injection guard).
- The agent never performs a task different from the one requested without asking.

### 6.4 Error-handling flow (requirement §12)

1. Identify the error (exit code, stderr, exception).
2. Analyse the cause (LLM).
3. Explain the issue to the user.
4. **Ask permission** before trying an alternative approach.

---

## 7. Voice & Roman Urdu

### 7.1 Key insight

**Roman Urdu is a writing system, not a spoken language.** When you *say* "Chrome kholo", speech recognition hears spoken Urdu/English mix and outputs Urdu script or English words. The LLM understands both, so this does not matter. Typed Roman Urdu goes straight to the LLM, which handles it well. Optional: show a Roman-Urdu transliteration in the app for readability.

### 7.2 Speech-to-text options (all free)

| Option | Runs on | Urdu quality | Privacy | Notes |
|---|---|---|---|---|
| **faster-whisper** (open-source Whisper) | Laptop | Good when `language="ur"` is forced (otherwise Whisper sometimes outputs Hindi/Devanagari) | Fully private, offline | Speed depends on laptop CPU/GPU; model size choice (small / medium / large-v3-turbo) |
| Android built-in SpeechRecognizer (`ur-PK`, `en-IN`/`en-US`) | Phone | Good | Google service | Free, instant, no laptop load |
| Groq free tier (Whisper large-v3) | Cloud | Very good | Third-party cloud | Rate-limited free tier — fallback only |

**Recommendation:** phone records audio → sent to laptop → faster-whisper transcribes. Android recognizer offered as a toggle.

### 7.3 Voice responses (TTS)

Android built-in TTS — free; English supported, Urdu voices depend on the device's installed TTS engine.

### 7.4 Wake word "Jani"

| Option | License / cost | Effort | Notes |
|---|---|---|---|
| **openWakeWord** | Apache 2.0, free | Medium–high | Custom model trained on synthetic audio; Android port (ONNX/TFLite) needs work |
| Picovoice Porcupine | Free personal tier with account key + usage limits | Low | Custom wake word via their console; proprietary |

Constraints:
- Always-on listening on Android requires a **foreground service with a permanent notification** (Android 14+ microphone foreground-service rules).
- Noticeable **battery drain**.
- Short two-syllable word → **false positives** likely.

**Recommendation:** implement last in Phase 5, after push-to-talk is solid.

---

## 8. Hybrid AI at Zero Cost

### 8.1 Three-tier router

| Tier | What | Handles | Cost | Offline |
|---|---|---|---|---|
| 1. Rule fast-path | Fuzzy phrase/intent matching in English / Urdu / Roman Urdu ("kholo / open karo / start karo" → `open_app`) | A large share of everyday commands | Free | ✅ |
| 2. Local LLM | Ollama (open source) with small tool-calling models (e.g. Qwen family ~3B–8B) | Simple / medium commands | Free | ✅ |
| 3. Free cloud LLM | Gemini API free tier, Groq, Cerebras, Mistral free tier, GitHub Models, OpenRouter free models | Multi-step planning, ambiguity, error analysis | Free tier, rate-limited | ❌ |

Routing logic:
- Try rules → if no confident match, local LLM → if task is complex / local confidence low / error analysis needed, cloud.
- If a cloud provider's quota is exhausted → next provider → local fallback → tell the user if still unable.
- Owner setting: **local-only mode** switch.

> Exact free-tier limits change often; they will be verified against each provider's current documentation at implementation time, not quoted from memory.

### 8.2 Cloud provider considerations

| Factor | Notes |
|---|---|
| Free limits | Per-minute and per-day caps; subject to change |
| Privacy | Some free tiers may use data to improve products (e.g. Gemini free tier) |
| Roman Urdu quality | Strong on large cloud models |
| Availability | Requires internet on the laptop (already a V1 requirement) |
| Account | API key required; stored with DPAPI on laptop |

### 8.3 Local model hardware requirements (approx., 4-bit quantized)

| Model size | RAM / VRAM | CPU-only speed | Suitable for |
|---|---|---|---|
| ~3–4B | ~3 GB | Usable | Simple intent + tool selection |
| ~7–8B | ~5–6 GB | Slow without GPU | Decent planning |
| 14B+ | 9 GB+ | Too slow on CPU | Needs a good GPU |

Whisper model sizes add their own load (small ≈ 0.5 GB on disk, larger models more). Owner laptop specs needed (Q1).

### 8.4 Privacy controls

Setting decides what may go to the cloud:
- Commands only
- Error logs / command output
- File contents
- Screenshots

---

## 9. Security & Privacy Design

| Requirement (§17) | Design |
|---|---|
| Only authorized devices can connect | Tailscale tailnet membership **+** app-level paired device key |
| Secure device pairing | QR code displayed on laptop, one-time pairing token, short expiry |
| Strong authentication | Per-device keypair; signed session tokens |
| Encrypted communication | WireGuard (Tailscale) end-to-end; optional TLS inside tunnel |
| No public unauthenticated endpoint | Agent binds only to Tailscale IP; nothing on public internet |
| Session management | Expiring sessions, re-auth, explicit disconnect |
| Secure credential storage | Android Keystore (phone), Windows DPAPI (laptop) |
| Permission-based sensitive ops | Policy engine (§6.3) + confirmation prompts on phone |
| Activity logs | Append-only `audit_log` in SQLite: who, what, when, result |
| Disconnect / revoke a device | Revoke in agent (revocation list) **and** remove from Tailscale admin |
| AI without unrestricted access | Whitelisted tools only; deny list; no raw shell outside allowed dirs without confirmation |
| Prompt injection | Read content treated as data; policy engine independent of LLM output |
| Emergency stop | "Stop all tasks" kill switch in the app |

---

## 10. Mobile Application

Flutter (Android first). Functionality mapped from requirement §13:

| Feature | V1 | Later |
|---|---|---|
| Connect to laptop / pairing | ✅ | |
| Connection status (online/offline) | ✅ | |
| Text command input | ✅ | |
| AI assistant responses | ✅ | |
| Task execution status (live progress) | ✅ | |
| Task history | ✅ | |
| Confirmation prompts / permission requests | ✅ | |
| Error notifications | ✅ | |
| Remote desktop access (launch RustDesk) | ✅ | In-app (if chosen, Q3) |
| Voice push-to-talk | ✅ (slice 5) | |
| Wake word | | ✅ |
| Multi-device picker | | ✅ |

Design: modern, clean, professional, easy to use (detailed UI design will go through a design review before building).

---

## 11. Data Model (SQLite)

Laptop-side database (no cloud DB):

| Table | Key columns |
|---|---|
| `devices` | id, name, platform, public_key, paired_at, last_seen, revoked |
| `sessions` | id, device_id, created_at, expires_at, revoked |
| `tasks` | id, device_id, command_text, language, plan_json, status, result, created_at, finished_at |
| `task_steps` | id, task_id, step_no, tool, args_json, risk_level, status, output, error |
| `confirmations` | id, task_step_id, requested_at, decided_at, decision |
| `audit_log` | id, timestamp, device_id, action, details_json, outcome |
| `projects` | id, name, aliases, path, run_command, project_type |
| `settings` | key, value (policy lists, privacy options, AI routing) |

Phone side: local cache of history + secure storage of device key.

---

## 12. Communication Flow

### 12.1 Pairing

```
Laptop agent                         Phone (Jani app)
    │  show QR (agent Tailscale IP,       │
    │  one-time token, agent pubkey)      │
    │ ◄──────────── scan QR ───────────── │
    │ ◄─── pair request (phone pubkey,    │
    │       token, device name) ───────── │
    │ verify token, store device ──►      │
    │ ──── pair OK + session ───────────► │
```

### 12.2 Command execution

```
Phone ──cmd(text|audio)──► Gateway ──auth──► (Speech→text if audio)
                                               │
                                           Router (rules/local/cloud)
                                               │ plan
                                           Policy Engine
                                   ┌───────────┼─────────────┐
                                 safe       confirm        denied
                                   │           │              │
                                   │   ◄── ask phone ──►      │ reject + explain
                                   │      yes/no              │
                                   ▼                          │
                                Executor ──progress/output──► Phone
                                   │
                              result + audit log ──────────► Phone
```

### 12.3 Message types (WebSocket JSON, draft)

`hello`, `auth`, `status`, `command`, `audio_chunk`, `task_update`, `confirm_request`, `confirm_response`, `task_result`, `error`, `cancel`, `ping/pong`.

---

## 13. Cost Analysis

| Item | Choice | Money cost | Limitation |
|---|---|---|---|
| Connectivity | Tailscale Personal | PKR 0 | Free-tier limits; proprietary coordination server; account login |
| Remote desktop | RustDesk (direct IP) | PKR 0 | Separate app in V1 |
| Laptop agent | Python + OSS libs | PKR 0 | — |
| Mobile app | Flutter | PKR 0 | Play Store publishing would cost a one-time fee — **not needed**: sideload APK for personal use |
| Database | SQLite | PKR 0 | — |
| Speech-to-text | faster-whisper (local) | PKR 0 | Uses laptop CPU/GPU |
| STT fallback | Android recognizer / Groq free tier | PKR 0 | Google service / rate limits |
| TTS | Android built-in | PKR 0 | Urdu voice depends on device |
| Local LLM | Ollama + open models | PKR 0 | Hardware-bound speed; weaker Roman Urdu |
| Cloud LLM | Free tiers (Gemini, Groq, etc.) | PKR 0 | Rate limits; possible data use for training; terms can change |
| Wake word | openWakeWord / Porcupine free | PKR 0 | Battery; Porcupine usage limits |
| Hosting / VPS | None | PKR 0 | — |
| Hardware | None additional | PKR 0 | Blocks remote power-on (§14) |
| Electricity / internet | Existing | Existing household cost | Laptop must stay on |
| **Total** | | **PKR 0** | |

No paid dependency is introduced. If any later feature needs one, it will be raised for approval first.

---

## 14. Future Connectivity (Phase 2+ / Phase 8) — What Is Realistic

| Scenario | Feasibility | Explanation |
|---|---|---|
| A. Different locations / different country | ✅ Solved in V1 | Tailscale works across the internet and behind CGNAT. |
| B. Home Wi-Fi unavailable | ❌ Software alone can't fix | Laptop needs *some* connection: USB internet dongle, another phone's hotspot, Ethernet. |
| C. Internet sharing between devices | ❓ Needs clarification (Q9) | Possible meanings: laptop using phone's internet remotely (not possible without physical proximity / hotspot), or routing traffic through another device (Tailscale "exit node" can do this when both have internet). |
| D. Remote power-on from shutdown | ❌ Not realistic without extra hardware | Wake-on-LAN needs an already-on device on the same LAN to send the packet; most laptops don't support Wi-Fi wake from full shutdown; CGNAT blocks sending from outside. Some routers have built-in WoL — can be checked for the owner's router model. Practical approach: keep laptop on; optionally BIOS "power on after AC loss". |
| Multiple devices | ✅ | See §15. |

Hardware constraint respected: no Raspberry Pi / mini PC / always-on device. Any feature needing one will be raised for approval.

---

## 15. Multi-Device & Bidirectional Control

- **Multiple laptops / PCs:** install the agent + Tailscale on each; each has its own device record; phone app shows a device picker.
- **Multiple phones:** each paired separately with its own key; each revocable.
- **Centralized control:** the phone app lists all devices from all agents it is paired with (no central server needed); later, an optional "hub" agent on one laptop can aggregate.
- **Laptop → phone control:** limited on non-rooted Android — screen sharing requires MediaProjection consent each session; input requires an Accessibility service the user enables manually. Feasible later with these restrictions.

---

## 16. Minimum V1 Prototype

Small, testable slices:

| Slice | Scope | Test |
|---|---|---|
| 1. Connectivity | Tailscale on both; Python agent WebSocket on Tailscale IP; QR pairing; online/offline status in Flutter app | Phone on mobile data shows laptop "Online"; unpaired device rejected |
| 2. Remote desktop | RustDesk direct-IP over Tailscale + launch button in app | Full control of laptop from phone away from home |
| 3. Text commands (rules only) | ~8–10 tools (open app, open URL, file/folder create/search/move/rename, recycle-bin delete with confirm); confirmations; task history; audit log | "Downloads mein Projects folder banao" works; delete asks first |
| 4. Cloud LLM | One free cloud LLM for natural language + multi-step plans; project registry; `run_project` with output streaming; error explanation + permission before retry | Caption AI scenario end-to-end |
| 5. Push-to-talk | Phone records → faster-whisper on laptop | Spoken Urdu/English commands execute |

**After V1:** local LLM routing, wake word, voice responses, more app integrations, multi-device.

**Explicitly not in V1:** wake word, remote power-on, alternative connectivity, internet sharing, in-app remote desktop, image generation (unless approved).

---

## 17. Mapping to the Requirement Phases

| Requirement phase | Covered by |
|---|---|
| Phase 1 — Research & Architecture | This document |
| Phase 2 — Basic Remote Connectivity | V1 slice 1 |
| Phase 3 — Remote Desktop | V1 slice 2 |
| Phase 4 — AI Agent | V1 slices 3–4 |
| Phase 5 — Voice Assistant | V1 slice 5 (push-to-talk); wake word + TTS after V1 |
| Phase 6 — Hybrid AI | Cloud in slice 4; local routing after V1 |
| Phase 7 — Testing & Optimization | Per slice + dedicated pass |
| Phase 8 — Future Connectivity | §14, §15 |

---

## 18. Risk Register

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| Laptop locked / asleep | GUI tasks fail | High | Power plan; RustDesk unlock; agent reports "locked" state clearly |
| Free cloud AI limits / terms change | AI degraded | Medium | Multi-provider fallback + rules + local LLM |
| Cloud privacy (free-tier data use) | Privacy | Medium | Privacy settings; local-only mode |
| Electron app automation brittle | Some commands fail | High | Shortcuts/launch args first; vision fallback; best-effort labelling |
| Whisper Urdu → Hindi script confusion | Misunderstanding | Medium | Force `language="ur"`; LLM handles both scripts |
| Prompt injection via files/web | Unsafe actions | Low–Medium | Policy engine independent of LLM; confirm/deny lists |
| Tailscale account compromise | Unauthorized access | Low | App-level device keys + revocation; 2FA on login account |
| Weak laptop hardware | Slow AI/STT | Unknown (Q1) | Prefer cloud tiers / Android STT |
| Wake word false triggers / battery | UX | High | Defer; foreground-only option |
| Tailscale free plan changes | Connectivity | Low | NetBird/ZeroTier as drop-in alternatives |

---

## 19. Unresolved Questions (Need Owner Answers)

| # | Question | Why it matters |
|---|---|---|
| Q1 | Laptop specs: CPU, RAM, GPU/VRAM, Windows edition. Is the laptop the current Windows 11 Pro machine? | Decides local LLM / Whisper feasibility and model sizes |
| Q2 | OK with Tailscale (free, proprietary coordination server, login via Google/GitHub/Microsoft)? Or prefer a fully open-source option even if harder? | Core connectivity choice |
| Q3 | Remote desktop: OK for V1 to launch the RustDesk app from Jani, or must it be inside the Jani app (much more work)? | Scope of Phase 3 |
| Q4 | What may be sent to free cloud AI — commands only / error logs / file contents / screenshots? Is a free tier that may use data for training acceptable? | Privacy & provider choice |
| Q5 | Will the laptop be left logged in and unlocked? If not, GUI tasks wait until you unlock via RustDesk. | GUI automation reliability |
| Q6 | "Run in VS Code": acceptable = open in VS Code + agent runs it in its own terminal and streams output? Or must it run inside VS Code's integrated terminal? | Implementation approach |
| Q7 | Is image generation in scope? | Not in feature list; only in an example |
| Q8 | Wake word: only while the app is open, or background with screen off (battery cost)? | Phase 5 design |
| Q9 | Scenario C (internet sharing) — what exactly do you mean? | Can't evaluate yet |
| Q10 | Python for the laptop agent OK (recommended), or TypeScript/Node? | Tech stack |
| Q11 | Confirm project location (proposed `D:\Flutter\jani-ai`) and that this doc plus a living `REQUIREMENTS.md` (confirmed vs pending) live there. | Project setup |

---

### 19.1 Owner answers (2026-11-03)

| # | Answer | Impact on design |
|---|---|---|
| Q1 | Agent runs on **this PC**. Measured: **Intel Core i5-4200U (2 cores / 4 threads, 1.6 GHz), 3.9 GB RAM, no dedicated GPU** (Microsoft Basic Display Adapter) | See §19.2. Local LLM is not realistic; local Whisper limited to small models |
| Q2 | **Tailscale** | Confirmed connectivity choice |
| Q3 | **RustDesk app**, launched from Jani | Confirmed for V1; no in-app streaming |
| Q4 | Cloud AI may receive **commands, error logs, file contents, screenshots** | Cloud vision models can be used as the GUI fallback (screenshot → locate element) |
| Q5 | Laptop will stay **locked** while away | GUI tasks (open/click apps) need an unlock first via RustDesk. Agent must detect the locked state and report: *"Laptop locked hai — RustDesk se unlock karein"*. File / shell / project tasks still run while locked |
| Q6 | **Agent terminal**: open in VS Code + agent runs the command and streams output | Confirmed |
| Q7 | Image generation **not now** | Out of V1 scope |
| Q8 | Wake word **only while the app is open** | No background microphone service; lower battery cost |
| Q9 | Internet sharing **not needed now** | Deferred to Phase 8 |
| Q10 | **Python** agent | Confirmed |
| Q11 | Project location **`D:\Flutter\jani-ai`** | Confirmed |

> Open item to check: does Q5 mean the screen stays locked, or that the PC stays logged in (locked) — vs. signed out? The agent needs the user to be **logged in** (locked is fine) to run at all. A signed-out PC means only RustDesk works.

### 19.2 Hardware impact (i5-4200U, 3.9 GB RAM, no GPU)

| Component | Feasible on this PC? | Notes |
|---|---|---|
| Python agent + Tailscale + RustDesk host | ✅ Yes | Light, around a few hundred MB together |
| Local LLM via Ollama (3B+) | ❌ Not realistic | A 3B model needs ~3 GB RAM. Windows already uses most of the 3.9 GB, so it would page to disk and be extremely slow |
| Tiny local LLM (0.5B–1.5B) | ⚠️ Technically runs, low value | Slow on 2 cores; poor Roman Urdu understanding and unreliable tool calling |
| Local Whisper `tiny` / `base` | ⚠️ Runs | Urdu accuracy on these sizes is poor |
| Local Whisper `small` | ⚠️ Slow | A few seconds of audio may take several seconds to transcribe; RAM pressure |
| Local Whisper `medium` / `large` | ❌ No | Too heavy |

**Revised proposal (needs owner approval — it changes how the confirmed "Local AI" requirement is met):**

- **Speech-to-text:** Android on-device recognizer (`ur-PK` / English) as the **primary** path. Groq free-tier Whisper as fallback. No local Whisper on this PC.
- **"Local AI" tier = the rule / intent engine** (offline, instant, zero RAM cost) for everyday commands, plus the offline policy engine and executor. Simple commands keep working when the cloud quota is exhausted.
- **Cloud LLM** for natural language, planning, error analysis and screenshot understanding.
- **Local LLM deferred** until stronger hardware is available. The router is built with a pluggable "local model" slot, so it can be switched on later without redesign.
- **Alternative to consider:** run a small model **on the phone** if it has 6–8 GB+ RAM. More complex; only if the owner wants offline AI now.

### 19.3 Owner answers — round 2 (2026-11-03)

| Topic | Answer | Impact |
|---|---|---|
| Local AI | **Rules now, local model later** | Offline tier = rule/intent engine. Pluggable local-LLM slot for future hardware. Approved. |
| PC state when away | **"Shutdown bhi ho sakta hai"** (may be shut down) | When the PC is **shut down, nothing works**: no agent, no RustDesk, no Tailscale. With no extra hardware it cannot be powered on remotely (§14, Scenario D). Jani app will show it as **Offline**. Remote use needs the PC on and logged in (screen lock is fine for file/project tasks). |
| Speech-to-text | **Android on-device recognizer**, Groq free Whisper as backup | Approved. No local Whisper on the PC. |

**Still unclear:** when the PC is ON but you are away, will a user be logged in (screen locked) or signed out? If signed out, only RustDesk works until you log in through it.

### 19.4 Remote power-on investigation (2026-11-03)

Measured on the target laptop (**Lenovo ThinkPad S3-S440**, BIOS J3ET56WW 1.56):

| Check | Result |
|---|---|
| Wi-Fi (Intel Wireless-N 7260) | Wake on Magic Packet enabled. Only applies to sleep, **not shutdown** |
| Ethernet (Realtek PCIe) | Generic Microsoft driver (2015); Wake-on-LAN reported **Unsupported**. MAC `20-1A-06-C6-7E-0F` |
| Sleep states | S3 disabled (no proper graphics driver); hibernate not enabled; Fast Startup off |
| Owner's setup | **Wi-Fi only, no Ethernet cable**; router can be any model |

**Conclusion:** remote power-on from shutdown is **not possible** for this setup at PKR 0 without extra hardware. It remains in Phase 8 as a future item.

Free alternatives noted:
- **Always-on laptop:** charger connected, never sleep, lid close = do nothing, auto-login and agent auto-start after a power cut.
- **Hibernate + scheduled RTC wake:** fixed-time wake only, not on-demand. Requires the graphics driver and hibernate to be enabled first.

**Owner decision:** Step 1 = **phone ↔ laptop connection** (Tailscale + laptop agent + phone Online/Offline status + test command).

### 19.5 Step 1a result: Tailscale connectivity (2026-11-03)

| Device | Tailscale IP | OS |
|---|---|---|
| `jani-laptop` | 100.75.67.111 | Windows (Tailscale 1.104.5, service auto-start) |
| `tecno-camon-40` | 100.80.72.82 | Android |

| Test | Path | Latency |
|---|---|---|
| Phone on home Wi-Fi | DERP relay (Dubai) at first, then direct LAN | 271 ms → 59 ms |
| Phone on **mobile data** | **Direct P2P over the internet** (NAT traversal succeeded, no relay) | ~270–900 ms; the first 2 of 5 ICMP pings timed out (likely the phone radio waking up) |

**Result: PASS.** The phone reaches the laptop over mobile data at PKR 0. The latency is fine for commands; remote desktop over mobile data will feel somewhat laggy.

## 20. Confirmed Requirements vs Pending Decisions

### Confirmed (from requirements document)

- Budget PKR 0; no paid APIs, hosting, VPS, DB, remote desktop, or automation services.
- No additional hardware in current plan.
- Devices: Windows laptop (executor) + Android phone (controller); more later.
- V1 = internet-based; laptop ON and online.
- Remote desktop: view, mouse, click, double-click, scroll, keyboard, apps, files.
- AI agent performs real, multi-step tasks; reports results.
- App control: Chrome, ChatGPT, VS Code, Claude, File Explorer, Settings, Terminal; modular for more.
- File management incl. delete with confirmation.
- Voice: push-to-talk + wake word "Jani".
- Languages: English, Urdu, Roman Urdu (incl. mixed).
- Hybrid cloud + local AI.
- Safety: confirm before destructive/irreversible/unsafe/security-sensitive ops; ask before alternative approaches; never do a different task; ask when ambiguous.
- Security: authorized devices only, pairing, strong auth, encryption, no public unauthenticated endpoint, session mgmt, secure credentials, logs, revocation.
- Phased development; approval before major architecture decisions.

### Pending decisions (proposed, not yet approved)

| Decision | Proposal | Status |
|---|---|---|
| Connectivity | Tailscale | **Owner chose** (Q2) |
| Remote desktop | RustDesk via Tailscale, launched from app | **Owner chose** (Q3) |
| Agent language | Python | **Owner chose** (Q10) |
| Mobile framework | Flutter | Pending (architecture approval) |
| Storage | SQLite on laptop | Pending (architecture approval) |
| STT | Android on-device primary + Groq Whisper fallback (revised, §19.2) | **Owner approved** |
| Cloud LLM provider(s) | Free tiers with fallback chain; all data types allowed | **Owner allowed data** (Q4); provider pick pending |
| Local AI | Rule/intent engine now; local LLM deferred (hardware) (§19.2) | **Owner approved** |
| Wake word engine | openWakeWord (or Porcupine), foreground only | **Foreground only chosen** (Q8); engine pending |
| VS Code run approach | Open in VS Code + managed terminal | **Owner chose** (Q6) |
| Locked laptop handling | Detect lock; file/shell tasks run; GUI tasks ask to unlock via RustDesk | **Owner chose locked** (Q5) |
| Image generation | Not in scope now | **Owner chose** (Q7) |
| Internet sharing | Deferred | **Owner chose** (Q9) |
| Project location | `D:\Flutter\jani-ai` | **Owner chose** (Q11) |

---

## 21. Summary (Roman Urdu)

Ye sab free mein ban sakta hai. Laptop aur phone ko **Tailscale** se connect karenge, remote desktop ke liye **RustDesk**. Laptop par ek **Python agent** chalega — AI sirf plan banayega, asal kaam whitelisted tools karenge, aur delete/risky kaam se pehle aap se poochenge. Voice ke liye **Whisper** (free), AI ke liye pehle simple rules → phir local model → phir free cloud model.

Kuch cheezein mumkin nahi ya mushkil hain: laptop band (shutdown) ho to extra hardware ke baghair on nahi hoga; laptop lock ho to app kholna/click karna nahi chalega; free cloud AI ki daily limits hain.

§19 ke 11 sawalon ke jawab dein — phir architecture final karke `REQUIREMENTS.md` banaunga. **Approval ke baghair koi code nahi likhunga.**

---

*End of Technical Proposal v0.1*
