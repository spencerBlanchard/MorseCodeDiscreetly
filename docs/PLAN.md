# Pocket Morse Trainer — Plan

A pocket-sized Morse code device that lets its owner practice and learn Morse
code — and have short conversations with an AI assistant — by sending Morse
code with the device. A button press on the device encodes a letter or word
in Morse code, transmitted over Bluetooth to a phone app that displays,
plays (audio/haptics), scores, and remembers everything.

> **Status:** plan only. Not yet built.

---

## Table of contents

1. [Goal & use case](#1-goal--use-case)
2. [How it works — system overview](#2-how-it-works--system-overview)
3. [End-to-end flow](#3-end-to-end-flow)
4. [Features](#4-features)
5. [Hardware & parts list](#5-hardware--parts-list)
6. [Firmware design](#6-firmware-design)
7. [Phone app design](#7-phone-app-design)
8. [LLM conversations](#8-llm-conversations)
9. [Enclosure](#9-enclosure)
10. [Signal / timing protocol](#10-signal--timing-protocol)
11. [Power design](#11-power-design)
12. [Build order](#12-build-order)
13. [Risks & open questions](#13-risks--open-questions)
14. [Decisions summary](#14-decisions-summary)

---

## 1. Goal & use case

**What it is:** a small, discreet pocket device that speaks Morse code in
response to a button press.

**Who/why:** the user wants to practice Morse code while out and about —
pocket-sized, battery powered, no screen, no visible indicators. The phone
app is the "trainer" surface: it shows what the device sent, remembers
conversations, plays the audio/haptic rhythm, scores training runs, and —
in conversation mode — relays the user's Morse to an LLM and plays its
reply back in Morse.

**Modes:**
- Passive — just talk Morse and watch the phone respond (display + playback + history)
- Trainer — the phone prompts a letter/word; the user sends it; the phone scores accuracy + speed
- Conversation — the user sends free-form Morse; the phone relays it to an LLM and plays the reply back (text + Morse)

**Non-goal (important):** Morse code is a low-power medium, not an encryption
scheme. Discretion is about not being recognized — it is not a privacy
guarantee. In conversation mode, anything the user sends **leaves the phone**
to a cloud LLM provider (see §8).

**Key constraints:**

- Discreet: no visible display, no blinking LED (cased), button is the only
  obvious surface feature besides the power switch.
- Battery powered: days of use from a small cell.
- Screenless device: everything happens on the phone.

---

## 2. How it works — system overview

```mermaid
flowchart LR
    subgraph pocket["Pocket device (XIAO ESP32C6)"]
        BTN["Tactile button<br/>GPIO1 (D1)"] --> DEB["Debounce +<br/>timing measure"]
        DEB --> DEC["Morse decoder<br/>letter + word"]
        DEC --> MSG["BLE message<br/>text + morse + timing"]
        BLE["BLE 5 radio<br/>+ onboard antenna"] --> MSG
        BATP["3.7V LiPo<br/>via BAT pads"] --> PWR["XIAO power mgmt<br/>(charge via USB-C)"]
        SW["Slide switch<br/>in series with BAT line"] --> BATP
        USB["USB-C<br/>charging"] --> PWR
        PWR --> MCU["ESP32-C6<br/>dual RISC-V"]
        MCU --> BLE
        MCU --> LED["User LED GPIO15<br/>(hidden, cased)"]
        MCU --> ADC["A0 battery monitor<br/>200k divider"]
    end

    BLE <-->|"BLE notify<br/>(letters & words)"| PHONE

    subgraph phone["Phone app (Capacitor)"]
        direction TB
        UI["UI: display messages<br/>+ history"]
        BLE["BLE client<br/>@capacitor-community/bluetooth-le"]
        AUD["Audio: Web Audio<br/>beeps"]
        HAP["Haptics: @capacitor/haptics<br/>vibrate"]
        TRN["Trainer: prompt +<br/>score + history"]
        CONV["Conversation mode<br/>send / reply"]
        STO[("IndexedDB<br/>history store")]
        UI --> BLE
        UI --> TRN
        UI --> CONV
        UI --> AUD
        UI --> HAP
        UI --> STO
    end

    CONV -->|"decoded text (opt-in)"| LLM["LLM provider<br/>(cloud API)"]
    LLM -->|"short reply"| CONV
```

The device flow is **one-directional device → phone** (messages), with an
optional phone → device Write for settings (dit duration, app mode).
The device never holds an API key; the phone app is the only egress to the LLM.

---

## 3. End-to-end flow

Passive / trainer flow:

```mermaid
sequenceDiagram
    participant U as User
    participant D as Pocket device
    participant P as Phone app (Capacitor)

    U->>D: Press button
    D->>D: Debounce (~20ms)
    D->>D: Measure dit/dah durations + gaps
    D->>D: Decode Morse → letter / word
    D-->>P: BLE Notify: { text, morse, letters, ditMs, elapsedMs }
    P->>P: Show message (passive or trainer mode)
    P->>P: Opt-in: beeps + haptics (replayed from Morse)
    P->>P: Append to history (IndexedDB)
    P-->>U: Display message + history
    U->>D: Slide switch OFF → device off
    Note over P: History stays on the phone (offline)
```

Trainer-mode variant:

```mermaid
sequenceDiagram
    participant U as User
    participant P as Phone app
    participant D as Pocket device

    P->>P: Pick prompt (letter or word)
    P-->>U: "Send the letter 'E'" / "Send 'SOS'"
    U->>D: Send prompt over the Morse code
    D-->>P: BLE Notify: { text, morse, ditMs, elapsedMs }
    P->>P: Compare decoded text to prompt
    P->>P: Score (accuracy + speed), store in history
    P-->>U: "Correct — 100% accuracy, 5.4 chars/sec"
```

Conversation-mode variant (detailed in §8):

```mermaid
sequenceDiagram
    participant U as User
    participant D as Pocket device
    participant P as Phone app
    participant L as LLM provider

    U->>D: Compose Morse on the button
    D->>D: Decode Morse → text
    D-->>P: BLE Notify: { text, letters, ditMs }
    P->>P: Show user turn (word/letter as it arrives)
    P-->>U: "Send to AI?"
    U->>P: Tap send
    P->>L: POST: system prompt + user text
    L-->>P: Short reply text
    P->>P: Re-encode reply (text → Morse locally)
    P-->>U: Show AI turn (text + Morse) + play audio/haptics
    P->>P: Persist both turns in history
```

---

## 4. Features

### F1 — Passive mode
- Whatever the device sends is displayed on the phone (decoded text + Morse
  string + timestamp).
- Haptics + audio playback of the received message (opt-in toggle).
- A simple history of messages grouped by session.

### F2 — Guided trainer mode
- Phone prompts for a letter or a word (user selectable).
- Device is kept in the pocket; user sends the prompt in Morse.
- Phone compares the decoded text to the prompt → accuracy
  (correct letters / total target letters).
- Speed: elapsed time from prompt-shown to message-received → chars/sec.
- Per-session stats and history of trainer runs.

### F3 — Conversation mode with an LLM
- See §8.
- User sends free-form Morse on the device.
- Phone relays the decoded text to an LLM and plays its reply back as
  text + Morse (haptics/audio), all in the same session history.
- Short replies only; opt-in; history stays on the phone — no backend.

### F4 — History & conversations
- Each BLE session = a conversation.
- Each message (letter / word / AI reply) is a thread entry with a timestamp and a role (user / assistant / trainer-run).
- Stored in IndexedDB; no backend.
- History is filterable by mode (passive / trainer / conversation).

### F5 — Audio & haptic playback
- Passive + trainer + conversation modes.
- Audio: sine beeps (dit = 1 unit, dah = 3 units, letter gap = 3 units,
  word gap = 7 units) via Web Audio API.
- Haptics: vibration pattern matching the Morse of the message.
- Both opt-in, and toggle-able; haptics require the Capacitor wrapper.

### F6 — Power & status
- Light-sleep idle, instant wake on button press.
- Battery-voltage readout via A0 (optional); low-battery indicator.
- Charging indicator via USB-C (red LED on the XIAO, hidden in case).

### F7 — Settings (phone → device Write)
- Dit/dah baseline duration (default ~120ms)
- Device mode / advertisement toggle
- Exercise: nothing more required from the device side — the phone owns
  every decision.

### F8 — Discretion
- No user-visible display. No status LED visible (cased).
- Hidden button + slide switch. Silent (no buzzer/speaker on the device).

---

## 5. Hardware & parts list

### Pocket device

| Part | Approx. price | Notes |
|---|---|---|
| Seeed Studio XIAO ESP32C6 | ~$5.20 | 21 x 17.8mm, 512KB SRAM, 4MB flash, onboard antenna, BLE 5.0/5.3 |
| 2x 3-pin/7-pin headers (soldered) | ~$1.00 | Antenna covers the header/pad edge |
| 3.7V LiPo cell (200–300mAh) | ~$4–8 | ~30 x 20 x 5mm; e.g. 3.7V 250mAh IMR-style flat cell |
| 6x6mm tactile push button | ~$0.30 | Debounce in firmware; rated 100k+ cycles |
| Slide switch (mini, 3-pin) | ~$0.50 | In series with BAT line; poke-through on case |
| 2x 200kΩ resistors (A0 divider) | ~$0.10 | 1:2 attenuation for battery-voltage monitoring |
| Jumpers / solder / small PCB (optional) | ~$2–5 | BAT pads are on the XIAO under the antenna edge — wire directly |

### Case

| Part | Notes |
|---|---|
| 3D printed PETG/TPU case | Pocket-sized: ~40 x 25 x 12mm external |
| Filament | PETG or TPU (pocket wear) |
| No screens, no displays | All UI happens on the phone |

### Phone side (no hardware)
- iPhone or Android phone with the Capacitor app
- USB-C cable for charging the device (not pocket-carried)
- Optional: one of Anthropic / OpenAI / Gemini's API keys for conversation mode

### Total estimated BOM
~$15–25 for the device + case, plus the pocket phone and (optional) LLM API credits.

---

## 6. Firmware design

### Toolchain
- Arduino IDE (esp32 board package **≥ 3.0.0**, `XIAO_ESP32C6` variant), or
  PlatformIO / ESP-IDF for more control. **Recommended: Arduino.**
- Target: `XIAO ESP32C6` variant
- BLE via NimBLE (built into Arduino-ESP32 core ≥ 3.0)

### Key design

```mermaid
flowchart TB
    BTN["Button edge interrupt"] --> TIMER["micros() timing"]
    TIMER --> DEBOUNCE["Debounce filter<br/>(≥20ms stable)"]
    DEBOUNCE --> CLASSIFY["Classify dit / dah<br/>(ratio vs baseline)"]
    CLASSIFY --> SEQUENCE["Accumulate letter"]
    SEQUENCE --> WORD_CHECK{"Gap detected?"}
    WORD_CHECK -->|"letter gap (3x dit)"| LETTER["Decode letter"]
    WORD_CHECK -->|"word gap (7x dit)"| WORD["Decode word<br/>+ send BLE"]
    LETTER --> SEQ["Send letter<br/>(optional)"]
    WORD --> MSG["Format JSON"]
    MSG --> BLE["BLE notify"]
    BLE --> SLEEP["Light sleep<br/>(idle)"]
```

### Timing rules
- Baseline: `ditMs` (default 120ms), configurable via BLE settings.
- Element ratio: dah ≈ 3x dit (±20% tolerance window to classify).
- Gaps: 1x dit = intra-letter, 3x dit = intra-word letter gap, 7x dit = word
  gap. `ditMs`-relative timing is measured with `micros()` — no wall-clock
  dependency.

### BLE design
- Device advertises as `"MorseTrainer"`.
- Service UUID: custom (e.g. `FEFE00C6-0000-0000-0000-000000000006`).
- Characteristics:
  - `Notify` — messages (JSON text): `{ v, kind, text, letters, morse, ditMs, elapsedMs, wordDone }`
  - `Write` — settings (JSON): `{ ditMs, mode }` — optional, for v2
- One message per letter/word (small payloads, ~100 bytes).
- Queue last-N messages; flush on reconnect.
- The device never holds an API key or makes outbound connections.

### State machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Active : button pressed or BLE connection
    Active --> LightSleep : idle timeout (~60s) or disconnected
    LightSleep --> Active : button pressed or BLE connection
    Active --> Sleep : slide switch OFF (BAT cut)
    LightSleep --> Sleep : slide switch OFF (BAT cut)
```

- `Light sleep` (~3.1mA) with button ext1 wake is the steady state.
- Deep sleep (~15µA) is v2 (needs external reconnection strategy).

---

## 7. Phone app design

### Technology
- **Capacitor 8** — shared web code, native iOS + Android shell.
- **BLE:** `@capacitor-community/bluetooth-le` (Android + iOS)
- **Haptics:** `@capacitor/haptics` (Android + iOS)
- **Secure storage:** `@capacitor/secure-storage` (API keys; Keychain / Keystore)
- **Audio:** Web Audio API (any browser)
- **Persistence:** IndexedDB — local storage, no backend
- **UI:** a small single-page app — vanilla TypeScript or React; exact
  choice at scaffold time. **No backend, no account.**

### UI (simplified)

```
┌──────────────────────────────┐
│ Morse Trainer            ●    │  ← status dot (connected / connecting)
├──────────────────────────────┤
│   [HELLO, HOW ARE YOU?]      │  ← current message (user) or AI reply
│   .... . .-.. .-.. .... .    │  ← Morse string
│   ▶ [audio] [haptics]        │  ← playback controls
├──────────────────────────────┤
│ Conversation                 │  ← conversation mode
│   You: HELLO, HOW ARE YOU?   │
│   AI:  I'm fine, thanks!     │
│   ▶ [send to AI]             │
├──────────────────────────────┤
│ History                      │
│  16:02  HELLO · 5 chars      │
│  16:00  SOS …                │
├──────────────────────────────┤
│ Passive | Trainer | Conv     │  ← mode switch
└──────────────────────────────┘
```

### Transport & history schema (IndexedDB)

```js
sessions:  { id, startedAt, endedAt }
messages:  { id, sessionId, role: "user" | "assistant" | "trainer",
             kind: "letter" | "word", text, morse, letters,
             ditMs, elapsedMs, timestamp }
runs:      { id, prompt, target, response, accuracy, speed, timestamp }
```

Examples with role `user` are user-sent Morse (passive/trainer/conversation).
Role `assistant` is an LLM reply — same shape, with the Morse re-encoded locally.

### Audio pattern
Sine oscillator at ~700Hz; play dits/dahs at `ditMs` rates. Toggle on/off.

### Haptics pattern
```js
function hapticPattern(morse, ditMs) {
  // dit = ditMs, dah = 3*ditMs, letter gap = 3*ditMs, word gap = 7*ditMs
  // returns Vibrate pattern array (or Capacitor Haptics pattern)
}
```

### Trainer scoring (v1)
- **Accuracy** = `correct letters / total target letters` (case-insensitive).
- **Speed** = `targetLength / (elapsedMs / 1000)` chars/sec.
- Both shown per-run; cumulative stats per session.

---

## 8. LLM conversations

**What this enables:** the user sends short free-form messages in Morse on the
device; the phone relays them to an LLM; the reply shows on the phone as text
+ Morse, and plays audio/haptics so the conversation is fully experienced in
Morse.

### Flow (conversation mode)

```mermaid
sequenceDiagram
    participant U as User
    participant D as Pocket device
    participant P as Phone app
    participant L as LLM provider

    U->>D: Compose Morse in the pocket
    D->>D: Decode → text
    D-->>P: BLE Notify (decoded Morse + text)
    P->>P: Show user turn (letters accumulate in real time)
    P-->>U: "Send to AI?" (explicit tap; auto-send off by default)
    U->>P: Tap send
    P->>L: POST: system prompt + user text (cloud API)
    L-->>P: Short reply text
    P->>P: Re-encode reply text → Morse (local table, no AI)
    P-->>U: Show AI turn (text + Morse) + play audio/haptics
    P->>P: Persist both turns in history (IndexedDB)
    Note over P: App cools down ~5s before the next send
```

### Behavior
- **Opt-in only, default off.** Conversation mode stays disabled until the
  user explicitly enables it; each send is a deliberate tap.
- **Explicit send.** One BLE message → one button tap ("Send to AI") → one
  LLM call. **No automatic sends.** Off-by-default: the user must tap send
  each time.
- **Short replies.** System prompt instructs the LLM to reply in 1–2 short
  sentences (Pocket-sized answers; Morse is already slow — don't add
  verbosity).
- **Short conversations.** UI guidance to keep exchanges to a few turns.
- **Morse re-encoding.** The reply is encoded to Morse locally in the app
  (a dot/dash table — no AI involved in encoding).
- **Cooldown.** ~5 seconds between sends (anti-spam, avoids accidental
  double-taps).

### LLM provider

**Cloud API (default for v1)**
- Provider: Anthropic, OpenAI, or Google Gemini (configurable in the app).
  Exact provider and API tier decided at build time.
- API key: entered in the app, stored in `@capacitor/secure-storage`
  (iOS Keychain / Android Keystore). Never in the repo, the bundle, or the
  device firmware. Never logged.
- The phone calls the provider's API directly — **no backend of ours**.
- Cost: a few cents per session depending on provider/model.
- User messages leave the phone to the provider. The UI labels the send
  tap "Send to AI" with a one-line note on what is sent.

**Optional alternatives (future, not default)**
- Local companion (e.g., Ollama on a LAN device): no API key, stays on the
  user's WiFi, but needs a network-reachable host and extra setup.
- On-device small model (e.g., WebLLM / ONNX): fully private, no network, but
  WebGPU support on iOS is uncertain — v2 candidate only.

### History & storage
- Both turns (user + assistant) persisted in IndexedDB with the same
  `messages` schema as passive/trainer — each entry carries `role`
  (user / assistant), `kind`, `text`, `morse`, `letters`, `ditMs`,
  `elapsedMs`, `timestamp`.
- Conversations browse as a thread (user/assistant/trainer entries
  interleaved). A session is a conversation.

### Errors & offline behavior
- Network error / timeout: show a clear "offline" / "couldn't reach the
  AI" state. The user's turn stays in history.
- LLM returns empty/error: same — no fake reply, no retry loop.
- Never invent an AI reply on the phone.

### What the LLM is asked to do
- Acknowledge the user's message warmly but briefly.
- No planning, no task lists, no tools — short conversationalist
  responses. (Keeps responses short, keeps the "morse" rhythm tight.)
- May be lightly Morse-aware: e.g., "I don't know how to reply in Morse
  verbally — use your app's playback."

### Consent & trust
- Conversation mode is off by default.
- First time the user enables it, the UI states what leaves the phone (user
  messages sent to the cloud provider). Explicit confirm required.
- Toggle back to passive/trainer at any time; the setting is remembered.

---

## 9. Enclosure

```mermaid
graph BT
    TOP["Pocket case - top"] --> BTN["Button cutout<br/>6x6mm + 1mm clearance"]
    TOP --> SW["Slide switch poke-through<br/>3x3mm opening"]
    BOTTOM["Pocket case - bottom"] --> RECESS["Battery recess<br/>~32 x 22 x 7mm"]
    RECESS --> XIAO["XIAO ESP32C6<br/>21 x 17.8mm<br/>+ 200k divider"]
```

- Size target: ~40 × 25 × 12 mm external, pocket-friendly.
- Materials: PETG or TPU (pocket wear).
- Button: 6x6mm through-holed with a ~2mm raised rim.
- Slide switch: 3-pin mini poke-through (side or top mount).
- Battery: soldered onto BAT pads; negative near silk "D8", positive near silk "D5".
- USB-C charging port recessed in the case (charging while pocket-held is fine as long as it doesn't stick out).
- No display, no projectors, no LEDs visible.

---

## 10. Signal / timing protocol

**Unit:** `ditMs` (default 120ms). Ratios: dah = 3×dit; gaps: 1× dit
(intra-letter), 3× dit (intra-word letter gap), 7× dit (word gap).

**Classification tolerance:** `dit` < `1.5 × ditMs`, `dah` ≥ `2.5 × ditMs`,
in-between → nearest.

**Letter decoding:** standard Morse code table (A–Z, 0–9, space). Letters are
sent as messages once a letter-boundary gap is detected (or a short idle
timeout fires). Words are sent on the word-gap detection.

**Example message (JSON):**

```json
{
  "v": 1,
  "kind": "word",
  "text": "SOS",
  "morse": "...---...",
  "letters": ["...", "---", "..."],
  "ditMs": 120,
  "elapsedMs": 1850,
  "wordDone": true
}
```

The phone uses `letters` (not the `morse` string) to compute the haptic/audio
pattern without re-parsing. `ditMs` scales all durations.

**Letter-level messages** (trainer + conversation) include `kind: "letter"`
with `text` as the single letter and `morse` as the letter's symbol.

---

## 11. Power design

| Mode | Current | Notes |
|---|---|---|
| Modem sleep | ~30mA | Connected / BLE active |
| Light sleep | ~3.1mA | Idle / disconnected — steady state |
| Deep sleep | ~15µA | v2 option (needs ext1 wake + re-connect strategy) |

- 3.7V LiPo 200–300mAh — days of use.
- Battery monitoring: 200k/200k divider on A0 (`analogReadMilliVolts`,
  halved to 3.7V range).
- USB-C charging: built-in XIAO power management; red LED on XIAO — hidden
  by the case. **Do not use the 5V pin in battery mode (no 5V voltage while
  on battery).**
- Slide switch in series with **BAT line only**. Charging works when the
  switch is off.

---

## 12. Build order

1. **Firmware bring-up** — Arduino sketch on the XIAO: button + timing +
   Morse decode + USB/Serial logging. Prototype on breadboard.
2. **BLE messaging** — NimBLE service + Notify characteristic. Verify an end-to-end message flow with a ble-client or a web tester.
3. **Phone app skeleton** — Capacitor scaffold (iOS + Android). BLE connect,
   receive messages, display, history.
4. **Haptics + audio** — message→pattern playback. Verify on a real iPhone
   early (haptics need the native wrapper).
5. **Trainer mode** — prompt + scoring + cumulative history.
6. **Battery + switch** — wire BAT pads + slide switch; battery monitoring;
   recharge via USB-C.
7. **Enclosure** — CAD, print, fit test.
8. **Assembly + test + iterate.**
9. **Conversation mode (LLM)** — after steps 1–5 work end to end. Cloud API
   with explicit opt-in + secure-storage key handling.

Optimized path: step 9 can be interleaved with steps 7–8 where it does not
block hardware work.

---

## 13. Risks & open questions

### Risks
| Risk | Mitigation |
|---|---|
| Community BLE plugin on iOS quirks | Real iPhone test early; one-directional BLE; small device firmware |
| BLE reconnection after light sleep | Device never sleeps while BLE connection is alive |
| Battery life estimate (~3.1mA idle) | Verify with a real unit before launching trainer mode |
| Onboard antenna in pocket | Real-world BLE through case+pocket: ~5–15m (measured). Acceptable pocket-range. If not, external UFL antenna (rejected by pocket-fit) |
| History storage | IndexedDB on the phone; no backend |
| iOS Haptics API not in browser | Use `@capacitor/haptics` native plugin |
| No pairing in v1 | Device name advertisement only; v2 could add pairing |
| **Conversation mode** | Opt-in only; explicit "Send to AI" tap; UI states what leaves the phone before first send |
| **API key exposure** | Secure storage only; never in the repo/bundle/firmware; key entry screen with clear language |
| **LLM latency** (seconds) | Explicit send flow; show a "thinking…" state; erratic response length is expected |
| **LLM cost** | Provider-dependent; trainer/passive modes are free. Keep conversations short |
| **iOS/Android Capacitor shell quirks** | Real-device test early |

### Open questions
- Exact trainer scoring formula (accuracy vs speed vs both).
- Exact haptic pattern — amplitude-encoded vs time-encoded.
- Whether the device sends letters one-by-one or words only.
- BLE device name (`"MorseTrainer"` vs something user-friendly).
- LLM provider default + exact API tier for conversation mode.
- Conversation mode default (off, always; no auto-send).
- Whether letter-by-letter arrival is default in conversation mode.
- Whether the device should repeat the LLM's reply (no — no actuator).

---

## 14. Decisions summary

| Topic | Decision |
|---|---|
| MCU | XIAO ESP32C6 |
| Connectivity | Bluetooth 5 LE |
| Input | External 6mm tactile button on GPIO1 (D1) |
| Power | 3.7V LiPo via BAT; slide switch on BAT line; USB-C charging |
| Sleep | Light sleep + instant wake (steady state); deep sleep v2 |
| Phone app | Capacitor — iOS + Android from one codebase |
| History | IndexedDB — no backend |
| Trainer | Passive + guided (both modes) |
| Haptics | `@capacitor/haptics` (native) |
| Audio | Web Audio API |
| LLM | Cloud API (default for v1); explicit send, opt-in; key in secure storage |
| Case | 3D printed PETG/TPU; pocket-sized; no screens or visible LEDs |
| Safety | No backend of ours; device is screenless; Morse is not encrypted; conversation mode is opt-in |
