# Agent Note: The settling composer regains focus when its seat reappears

Status: implemented

English | [中文](2026-08-16-settling-composer-refocus.zh.md)

## Problem

ConversationRoot hides the composer seat with CSS `visibility: hidden` while a replaying session's hero/docked posture is unknown (the `settling` phase: `composerPhase === 'blank'`, `openState === 'loading'`, summary not proving blank). The hide itself is deliberate — it prevents flashing the centered hero and snapping to the docked bar (or vice versa).

The composer bar's unlock-focus effect (mount / session switch) has no knowledge of that window. The session scope already exists while the seat is hidden, so the effect runs inside it — and focusing an element inside a `visibility: hidden` subtree is a browser no-op (verified in Chromium: `activeElement` does not move to the hidden textarea). When loading finishes and the seat becomes visible again, nothing re-runs the effect: its dependencies (`locked`, `sessionId`) never changed. The composer surfaces with no focused textarea, and keystrokes land on `document.body` until the user clicks into the card or switches sessions.

On a slow host or remote connection the settling window is seconds long, and the failure is intermittent — fast loads and cached summaries skip the window entirely — which reads to the user as "the input bar keeps turning off" and "I'm typing and nothing appears". A second hazard sits inside the window: Chromium retains `activeElement` on a focused element whose ancestor became `visibility: hidden` while dropping its keystroke delivery, so a reconnect-driven settle mid-typing silently discards input.

## Decision

`ConversationRoot` now passes its `settling` computation to the bar as the `hidden` owner prop (the sanctioned channel for parent-known facts), and the bar's unlock-focus effect guards on it and re-arms on it: no focus attempt while hidden, and the focus handoff runs again the moment the seat becomes visible. The prop is the composer bar contract's (`ComposerBarOwnerProps.hidden`), so a replacement bar learns the same fact.

The keystroke-discard during the window is unchanged: the strokes are lost either way (there is nothing rendered to receive them), and the meaningful repair — the composer is focused the instant it can be — is what the re-armed effect provides.

## Alternatives considered

**Blur on entering settling and refocus on leaving.** Blur alone changes nothing user-visible (strokes are dropped with or without it), and the refocus half is exactly what this change implements; adding the blur only widens the diff.

**Stop hiding the seat and accept the flash.** The hide exists to prevent a real, measured flash (the startup auto-selection case); removing it trades an intermittent focus loss for a guaranteed layout flash on every slow open.

**Focus via `requestAnimationFrame` polling in ConversationRoot.** Reaching into the slot child's DOM from the owner breaks the slot boundary the four-shares discipline draws; the owner prop is the sanctioned route and is smaller.

## Consequences

- A composer that mounts or unlocks inside the settling window now receives focus when the seat becomes visible; typing works without a click after startup auto-selection, reconnect resync, or any slow session open.
- `ComposerBarOwnerProps` gains `hidden?: boolean`; existing bar occupants ignore it safely (optional, default false).
- The keystrokes typed during the hidden window are still discarded; making them buffer would require not hiding the seat, which is the flash tradeoff rejected above.

## Testing

`packages/client/ui-conversation/tests/input-bar.client.spec.tsx` gains a case: a bar mounted with `hidden: true` takes no focus, and a rerender clearing the prop performs the focus handoff (`preventScroll: true`), matching the session-switch refocus case beside it. `pnpm run test:gui` passes (272 files, 3758 tests).
