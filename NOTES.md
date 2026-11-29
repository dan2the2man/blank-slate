# Blank Slate word cards

Live: https://blank-slate-taupe.vercel.app
Repo: https://github.com/dan2the2man/blank-slate
Vercel: https://vercel.com/ohalloran/blank-slate (team OHalloran, auto-deploys on push to `main`)

Single-file static site. Source of truth is `index.html`; the original was authored in the Nov 27 session as `blank-slate.html`.
317 cards (159 "before" + 158 "after"), Space/arrows to advance, fullscreen button, how-to-play dialog, reshuffle at end of deck.

## 2026-11-29 — controls, instructions, motion and sound (branch `qa/controls-and-instructions`)
- Space/Enter no longer get hijacked by whichever button has focus; the dialog no longer hands focus back to "How to play" (which made Space reopen it). Keys: Space/Enter/→ next, ← back, R new deck, M sound, F full screen, ? help.
- End of deck is explicit: the primary button reads "Shuffle a new deck" and the wrap is announced instead of silently re-dealing card 1.
- First-run intro replaces the thin overlay-only rules; the dialog now carries set-up, turn order, scoring and keys. Card hint is side-aware ("before"/"after" the cue).
- Motion only where it earns it: a riffle on reshuffle, a deal-in on the first card, a dialog fade, a note fade. Ordinary advance is instant because it repeats hundreds of times (no animation on keyboard-driven repetition). All of it respects `prefers-reduced-motion`.
- Sound: WebAudio synth only, no audio files. Advance tick, softer back tick, deck riffle, end-of-deck chime. Toggle in the header and on M, persisted in localStorage, unlocked on first gesture.
- Cross-platform: safe-area padding, `100dvh` with a `100vh` fallback, `touch-action:manipulation`, 44px minimum tap targets, viewport-specific type scales, short-viewport rules for phone landscape, dialog fallback when `showModal` is missing, full-screen button hidden where the API is absent (iOS Safari).

## 2026-11-29 (later) — icons, gradient ornament, larger type
- Replaced the lettered kickers with a small inline SVG icon set (deck, pencil, eye, plus, question, speaker on/off, expand, arrows, shuffle, people, check). Icon-only header actions on phones keep `aria-label`s.
- Added a soft three-stop gradient wash plus a fine dot grain behind the page, and a two-card deck stack behind the play card; the reshuffle now fans that stack.
- Rebuilt the intro as one left-aligned 640px column: heading, `Write / Reveal / Score` with icons, what you need, one primary action.
- Small type raised for a mixed-age table: legend 14.5px, dialog body 14.5px, hints and counters 13.5px.
- On phones the scoring legend only shows in the intro, so the play screen is just the card and its two controls.
