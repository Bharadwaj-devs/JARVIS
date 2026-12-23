# JARVIS Current Phase

## Baseline

Current release checkpoint: v0.1.2-alpha.1 — Phase 1B Task 3: Microphone Path Instrumentation
Baseline release: v0.1.1 — Sleep/Wake Reliability
Foundation release: v0.1.0 — Mark LIV Foundation
Repository: Bharadwaj-devs/JARVIS

The v0.1.0 release remains the recoverable clean Mark LIV foundation. v0.1.1 records the completed Phase 1A sleep/wake reliability work. v0.1.2-alpha.1 records the completed Phase 1B Task 3 instrumentation checkpoint.

## Current phase

Phase 1C — Truthful Tool Failure Handling

## Current objective

Inspect `main.py::_execute_tool` and `main.py::speak_error`. Ensure tool failures are represented in the actual `FunctionResponse` using `[TOOL_FAILED]`. Prevent fake user turns and duplicate spoken error responses. Preserve the existing tool-response pipeline and user-facing behaviour outside this task.

## Phase 1A — COMPLETE

Phase 1A — Input + Sleep/Wake Reliability is complete.

Validated outcomes:

- Manual SLEEP NOW remains asleep instead of being reversed by stale/in-flight wake events.
- Wake word still wakes JARVIS after an explicit Sleep.
- The wake/sleep state path and visible UI state remain synchronized with the authoritative core state.
- The corrected sleeping microphone routing remains intact.
- The completed changes were physically validated on the actual Windows microphone/wake-word path.

Release milestone:

`v0.1.1` — Sleep/Wake Reliability

## Phase 1B — Task Status

- **Task 1 — Sleep/Wake Race Reproduction + Instrumentation: COMPLETE.**
- **Task 2 — Sleep/Wake State Fix: COMPLETE.**
- **Task 3 — Microphone Path Instrumentation: COMPLETE.**
- **Task 4 — Microphone Reliability Fix: COMPLETE.**
- **Task 5 — Truthful Tool Failure Channel: NEXT.**

## Phase 1B Scope

Use the existing V3 reliability contract.

Primary files to inspect:

`main.py:_listen_audio`
`main.py:_send_realtime`
`core/echo.py`
`core/audio_devices.py`

Required observability:

```text
mic callback frames received
frames dropped: asleep
frames dropped: speaking
frames dropped: mute
frames dropped: PTT
frames dropped: phone relay
frames dropped: echo guard
frames sent to Gemini
outgoing queue depth / drops
last microphone callback timestamp
last outgoing audio timestamp
last user transcription timestamp
wake detections
wake detections suppressed as stale epoch / already awake
```

No threshold redesign before the discard/delay boundary is identified.

## Task 3 — Completion Evidence

Task 3 is complete. The instrumentation is implemented in `main.py` and was exercised on the target Windows microphone runtime.

Observed validation:

```text
~15.6 Hz microphone callback cadence
PC microphone audio successfully reaching Gemini
normal-load queue depth remaining healthy
wake detections and wake-state transitions functioning
repeated wake-word testing while already awake performed manually
```

The Task 3 telemetry establishes the evidence boundary for Task 4. It does not claim that the underlying microphone reliability problem is already fixed.

## Task 4 — Completion Evidence

Task 4 is complete. The fix was applied to `core/echo.py` only — commit `0fedff7`.

Implementation:

- Removed the warm-up condition that forcibly classified every block as non-speech.
  - Before: `speech = (not warming) and best_res >= thr`
  - After:  `speech = best_res >= thr`
- Residual calibration and gain-learning behavior remain intact.
- No changes to `main.py`, queue policy, echo-tail duration, threshold constants,
  `_run / _RELEARN_RUN`, wake/sleep logic, or Phase 1A code.

Live validation on the actual Windows microphone runtime:

```text
4,661 microphone callbacks
~15.6 Hz callback cadence
3,297 successful audio sends to Gemini
1,153 speaking-gate drops
137 echo-gate drops
Zero asleep, PTT, mute, phone or queue-full drops
Queue depth: 0 at final snapshot
Queue wait p99: 3.6 ms
Send wait p99: 2.8 ms
Three input overflows were recorded
```

Known limitation: The user reports that very short, rapid replies are occasionally missed.
This is currently acceptable to the user. Task 4 does not claim perfect speech capture and
does not propose further threshold tuning.

## Next step

Run **Task 5 — Truthful Tool Failure Channel**.

Inspect and patch:

```text
main.py::_execute_tool
main.py::speak_error
```

Acceptance:

```text
forced tool exception
→ [TOOL_FAILED] FunctionResponse
→ no fake user turn
→ no duplicate spoken response
```

Only after Task 5 should application/file verification and the result-delivery watchdog be implemented.
