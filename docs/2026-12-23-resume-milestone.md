# Receiver continuity: first physical milestone

**23 December 2026 — development log**

The experimental receiver now restores a previously approved, non-sensitive local view when reopened on physical MemoMind One glasses. This is a hardware-confirmed partial milestone, not a finished remote dashboard or a public release.

## What was observed

- A single receiver installation was followed by a successful local view restore after closing and reopening it, without reinstalling or scanning another QR code.
- The SDK acknowledged local rendering in 759 ms measured from the start of drawing. This is not end-to-end startup or voice-command latency.
- Closing the display page on request removed the overlay from the physical glasses.
- Starting the receiver before the voice conversation allowed the local view and voice to operate together. Launching the plugin during a voice conversation can still be blocked by the host.
- The receiver retained the approved local view and its safe configuration across reopen.

## What we learned

Real hardware can behave differently from a simulator. We reproduced a network compatibility mismatch with the physical receiver. Our approach is to identify the exact expected source and preserve authentication and access checks rather than disable cross-origin restrictions. Isolated regression tests pass, but authenticated remote resume is not yet physically verified.

## Next acceptance criteria

1. Restore the actual last acknowledged scene with the correct current task after a reconnect.
2. Verify transitions between Wi-Fi and mobile data, screen suspension and process restart separately.
3. Measure end-to-end user-visible latency; keep SDK acknowledgement separate from visual confirmation.
4. Provide a display-hide mode that preserves the session and avoids unnecessary power use.
5. Keep private details, endpoints, credentials, personal information and production data outside this repository. All public demos will use synthetic data.

This is independent experimental work using the official SDK. No public installable release is claimed.
