# Automation Proposal: Voice Assistant Navigation ("Hey Audi, navigate to Munich")

**Scope:** Connected-vehicle infotainment, group-wide software (one software line, several brands and hardware variants).
**Goal:** One generic, data-driven automated test that runs unchanged on every brand/hardware variant and plugs into the group's existing automation framework (Emma).

> Note on Emma: I have no verified documentation of the internal Emma framework, so this proposal is framework-neutral and organised as keyword/step libraries. Everything described as a "keyword" maps 1:1 to whatever Emma calls its reusable steps (keywords, actions, building blocks). Where Emma already provides a driver (flashing, DLT, CAN, screen capture), use the Emma driver instead of the one suggested here.

---

## 1. Test case decomposition

Manual test case, written as a machine-checkable scenario:

```gherkin
Feature: Voice assistant – navigation by voice

  Background:
    Given the target ECU runs software "<sw_version>" with coding profile "<brand>"
    And the vehicle is in terminal-15 ON with infotainment fully booted
    And the voice assistant prerequisites are fulfilled for brand "<brand>" and language "<lang>"
    And the simulated GNSS position is "<start_position>"      # e.g. Ingolstadt, NOT Munich
    And no route guidance is active

  Scenario Outline: Navigate to a city by wake word + command
    When the utterance "<wake_word>" is played into the microphone path
    Then the assistant enters listening state within 2 s          # chime + HMI state + DLT/bus signal
    When the utterance "navigate to <destination>" is played
    Then the recognised text contains "<destination>"              # HMI transcript / DLT
    And the navigation application is in foreground within 5 s     # HMI + app-state signal
    And a route to "<destination>" is calculated                   # nav status signal / DLT
    And the assistant asks to start guidance (prompt text or TTS "Start navigation?")
    When the utterance "yes" is played
    Then route guidance is active                                  # nav guidance signal = ACTIVE

    Examples:
      | brand | wake_word         | lang  | destination | start_position |
      | audi  | Hey Audi          | en-GB | Munich      | Ingolstadt     |
      | audi  | Hey Audi          | de-DE | München     | Ingolstadt     |
      | vw    | Hello Volkswagen  | en-GB | Munich      | Wolfsburg      |
      | skoda | Okay Laura        | en-GB | Munich      | Mladá Boleslav |
```

Everything that differs per brand is **data**, not test logic. That is the key to a group-wide generic test.

---

## 2. Target architecture (layered)

```
┌───────────────────────────────────────────────────────────────┐
│ L4  Test cases (Gherkin / Emma test case format, data-driven)   │
├───────────────────────────────────────────────────────────────┤
│ L3  Domain keyword library                                      │
│     Flash_Software · Apply_Coding · Set_Preconditions           │
│     Speak(utterance) · Expect_Listening · Expect_Nav_Route …    │
├───────────────────────────────────────────────────────────────┤
│ L2  Brand / variant abstraction (profiles in YAML/JSON)         │
│     wake word, menu paths, screen templates, expected texts,    │
│     signal names, display geometry, audio path type             │
├───────────────────────────────────────────────────────────────┤
│ L1  Tool drivers                                                │
│     Flashing (ODIS-E / DoIP-UDS) · Diagnostics (UDS)            │
│     Audio injection · Screen capture + OCR/template match       │
│     DLT trace · CAN/Ethernet (CANoe, restbus) · Power supply    │
│     GNSS simulator · Backend/connectivity control               │
└───────────────────────────────────────────────────────────────┘
```

Rules:

- Test cases (L4) never reference a tool or a brand-specific string.
- Keywords (L3) take only abstract arguments and read brand specifics from the active profile (L2).
- Drivers (L1) are swappable; the same keyword works on an HIL bench, a test car, or a virtual ECU as long as a driver exists.

---

## 3. Test bench setup (HIL / bench)

| Element | Purpose | Typical tooling |
|---|---|---|
| Infotainment ECU (MIB-class) + display + instrument cluster | Device under test | Brand/hardware variants on identical software |
| Power supply, controllable | Terminal 15/30 control, cold/warm start, reset between tests | Programmable PSU |
| Bus interface (CAN-FD, Automotive Ethernet) | Restbus simulation, signal readout, DoIP flashing | Vector VN interface + CANoe, or Emma's bus driver |
| Diagnostic stack | Flashing, coding, DID readout | ODIS-E / ODIS Service, or UDS over DoIP from the framework |
| Audio injection | Play utterances into the ECU microphone input | Preferred: electrical injection into mic line (or A2B/digital mic emulation). Fallback: calibrated loudspeaker + real mic in an acoustic box |
| Audio capture | Record TTS answers and chimes from the line-out | Audio interface + speech-to-text for verification |
| Display capture | HMI state verification | HDMI/LVDS grabber, or framework screenshot API if the ECU offers one in engineering mode |
| DLT client | Log/trace oracle for speech dialog, NLU result, nav events | DLT viewer / dlt-receive, or Emma trace driver |
| GNSS simulator or NMEA injection | Deterministic start position so the route is reproducible | GNSS simulator or position injection via bus/engineering interface |
| Connectivity | Online speech recognition, online POI search | Real SIM in the OCU/telematics unit, or backend emulator. Must be controllable (on/off) to test the hybrid online/onboard path |

---

## 4. Software flashing and coding (generic flow)

Flashing is a keyword, parameterised by the ECU and the software container. The same flow applies to every brand; only the variant data differs.

```
Flash_And_Prepare_ECU(sw_package, brand_profile):
  1. Identify ECU            read DIDs: part number, HW version, SW version, variant/coding
  2. Check compatibility     sw_package.hw_list contains HW version, else FAIL (do not flash)
  3. Flash                   ODIS-E / DoIP-UDS flash sequence (programming session, security
                             access, transfer, reset). Use the framework's flash driver if present.
  4. Verify                  read SW version DID == expected; read DTCs; clear DTCs
  5. Apply coding            brand_profile.coding (long coding / adaptation channels / parameter
                             set / feature-enable codes for voice assistant + online services)
  6. Verify coding           read back coding and compare to expected
  7. Restart & settle        terminal-15 cycle, wait for "HMI ready" (DLT marker or bus signal)
```

Points to clarify with the integration team before implementation (answers differ per project):

- Whether the voice assistant is enabled by **coding**, by a **parameter set/dataset**, or by a **feature/licence code** (Function on Demand). The test must set this explicitly, not assume it.
- Whether a **backend/user account** (brand user account, privacy consent) is required for online speech recognition. If yes, the bench needs a dedicated test account and the login must be a precondition keyword.
- Whether the **navigation map data** for the target region is part of the software package or a separate map container that also has to be flashed/verified.

---

## 5. Preconditions (set and verify, not assume)

Each item is a keyword that first **checks** the state and only changes it if needed. All checks are logged as evidence.

| # | Precondition | How to set | How to verify |
|---|---|---|---|
| 1 | Terminal 15 ON, infotainment booted | PSU + restbus | DLT "HMI ready" marker / bus signal |
| 2 | System language = test language | HMI menu path from profile, or engineering DID | HMI OCR of settings page |
| 3 | Voice assistant enabled, wake word enabled | HMI settings path from profile | Settings screen + DLT config dump |
| 4 | Online speech recognition / privacy consent accepted | HMI privacy settings, test account logged in | Settings screen; online status signal |
| 5 | Microphone not muted, volume at reference | HMI / bus | Audio level readback on mic path (play a tone, check DLT level) |
| 6 | Connectivity available | SIM / backend emulator up | Online status indicator + ping via DLT |
| 7 | GNSS position set to start position | GNSS simulator | Position signal on bus / nav "current position" |
| 8 | Map data present for region | Flash/verify map container | Nav map version DID / DLT |
| 9 | No active route, no active call, no pop-up/warning | Keyword "Reset_HMI_To_Home" | Screen template match "home" |
| 10 | Cabin noise condition defined | Noise injection off (default) or defined noise file | Logged |

---

## 6. Voice injection design (the critical part)

- **Utterance library:** pre-recorded WAV files per language and speaker (at least 2 voices, male/female), generated once with a neutral TTS or recorded speakers, stored with metadata (text, language, speaker, SPL). Never generate speech at run time: results must be reproducible.
- **Level calibration:** electrical injection at a fixed level equivalent to ~60–65 dB SPL at the mic. Calibrate once per bench with a reference tone and store the gain in the bench profile.
- **Timing:** wake word → wait for listening state (verified, not a fixed sleep) → command → wait for dialog step. Only use fixed delays as upper time-outs.
- **Two-step vs one-shot:** test both "Hey Audi … (pause) … navigate to Munich" and the one-shot "Hey Audi navigate to Munich".
- **Robustness variants** (separate test cases, same keywords): background noise at 70 km/h, music playing, different utterance phrasings ("take me to Munich", "drive to Munich", "Munich please").

---

## 7. Verification oracles (use at least two per step)

| Step | Primary oracle | Secondary oracle |
|---|---|---|
| Wake word detected | DLT event from speech engine / bus signal "dialog active" | HMI listening overlay (template match) + chime on audio out |
| Recognition result | DLT NLU result (intent = navigation.start, slot = destination) | HMI transcript via OCR |
| Navigation opened | Application-state signal (foreground app id) | Screen template match of nav view |
| Route calculated | Nav status signal (route available, distance > 0) | DLT route-calc event; destination text via OCR |
| "Start?" prompt | TTS text from dialog manager in DLT | Audio capture → speech-to-text contains "start" |
| Guidance active | Nav guidance status signal | HMI guidance view template |

Prefer signals and traces over images; use image/OCR as confirmation. This keeps the test stable across different display sizes and brand skins.

Timing KPIs recorded on every run (not pass/fail by default, but trended): wake-word latency, recognition latency, time to nav foreground, route calculation time, end-to-end time.

---

## 8. Brand/variant profile (example)

```yaml
# profiles/audi_mib3_high.yaml
brand: audi
wake_word:
  en-GB: "Hey Audi"
  de-DE: "Hey Audi"
hmi:
  display: { width: 1920, height: 720 }
  templates: templates/audi/        # home, listening, nav_view, guidance_view
  settings_paths:
    voice_assistant: ["Settings", "Voice control", "Audi assistant"]
    wake_word:       ["Settings", "Voice control", "Hey Audi"]
    privacy:         ["Settings", "Privacy", "Online speech recognition"]
expected_texts:
  en-GB: { start_prompt: ["Start navigation", "Start route guidance"] }
  de-DE: { start_prompt: ["Zielführung starten"] }
signals:
  dialog_active:      "Speech_DialogState"
  nav_foreground:     "HMI_ActiveApp == NAV"
  route_available:    "Nav_RouteStatus == CALCULATED"
  guidance_active:    "Nav_GuidanceState == ACTIVE"
dlt:
  speech_ctx: "SPCH"
  nav_ctx:    "NAVI"
diagnostics:
  ecu_address: 0x5F
  sw_version_did: 0xF189
  coding: coding/audi_mib3_high.json
audio:
  injection: electrical_mic
  gain_db: -12.0
```

A VW or Škoda profile changes only values; the test and the keywords stay identical.

---

## 9. Keyword library (pseudo-code, maps to Emma steps)

```python
# L3 domain keywords – framework-neutral signatures

def flash_and_prepare_ecu(sw_package: str, profile: Profile) -> None: ...
def set_voice_preconditions(profile: Profile, lang: str) -> None: ...
def set_gnss_position(name: str) -> None: ...
def reset_hmi_to_home(profile: Profile) -> None: ...

def speak(utterance_id: str, lang: str, speaker: str = "f1") -> None:
    """Play a pre-recorded utterance via the bench audio driver."""

def expect_listening(timeout_s: float = 2.0) -> Evidence:
    """Wait for dialog_active signal OR DLT wake event; attach screenshot + audio."""

def expect_recognised_text(contains: str, timeout_s: float = 5.0) -> Evidence: ...
def expect_app_foreground(app: str, timeout_s: float = 5.0) -> Evidence: ...
def expect_route_to(destination: str, timeout_s: float = 15.0) -> Evidence: ...
def expect_start_prompt(lang: str, timeout_s: float = 5.0) -> Evidence: ...
def expect_guidance_active(timeout_s: float = 5.0) -> Evidence: ...
```

Each `expect_*` keyword returns an `Evidence` object (screenshot, DLT excerpt, signal trace window, audio clip) which the reporter attaches to the test step.

---

## 10. Test suite structure

```
tests/
  voice/
    nav_by_voice_basic.feature          # the scenario above, all brands × languages
    nav_by_voice_robustness.feature     # noise, music, phrasing variants, one-shot
    nav_by_voice_negative.feature       # unknown city, offline mode, assistant disabled
    nav_by_voice_regression.feature     # after flashing: smoke on every build
profiles/      audi_*.yaml  vw_*.yaml  skoda_*.yaml  seat_*.yaml
utterances/    en-GB/  de-DE/  (wav + metadata.json)
templates/     per brand screen templates
coding/        per variant coding sets
keywords/      L3 library
drivers/       L1 adapters (flash, dlt, can, audio, screen, gnss, psu)
```

---

## 11. Implementation roadmap

| Phase | Deliverable | Exit criterion |
|---|---|---|
| 0 – Discovery (1–2 wk) | Confirm with integration team: coding vs licence for assistant, account/privacy needs, available DLT contexts and bus signals for speech and nav, Emma driver inventory | Signed-off list of oracles and prerequisites |
| 1 – Bench bring-up (2 wk) | Audio injection calibrated, DLT and bus readout working, flash keyword working on one Audi variant | Manual scenario reproducible on bench with injected audio |
| 2 – Keywords + first profile (2–3 wk) | L3 library, Audi profile, scenario passing end-to-end with evidence | 10 consecutive green runs, no flaky step |
| 3 – Generalisation (2 wk) | VW + Škoda profiles, data-driven test, no brand strings in test logic | Same test green on 3 brands |
| 4 – CI integration (1–2 wk) | Triggered per software build: flash → preconditions → smoke suite; KPI trend report | Nightly results published automatically |
| 5 – Robustness & negative suites | Noise/music/phrasing/offline | Coverage agreed with test lead |

---

## 12. Risks and mitigations

- **Flaky speech recognition** → fixed, calibrated utterances; two oracles per step; retry policy only at scenario level (max 1 retry, both results reported).
- **HMI skin differences between brands** → signal/DLT-first verification; templates and texts only from profiles.
- **Online dependency** → controllable connectivity; separate onboard-only test case; backend emulator for CI.
- **Flashing wrong variant** → hardware compatibility check before flashing, abort on mismatch.
- **Non-reproducible routes** → GNSS simulator with fixed start position; assert route exists rather than exact distance.
- **Account/consent state lost after flash** → precondition keywords always verify and re-apply.

---

## 13. Open questions for the project team

1. Which Emma drivers already exist for: flashing, DLT, bus access, screen capture, audio playback?
2. Is the voice assistant enabled via coding, dataset, or Function-on-Demand licence on the current software line?
3. Which DLT contexts/log levels expose the NLU result and the dialog-manager TTS text?
4. Which bus signals (CAN/SOME-IP) carry dialog state, active application, route status, guidance state?
5. Is a test backend / test user account available for online speech recognition on the bench?
6. Which languages and brands are in scope for the first release?
