---
name: unity-qa-with-local-agent
description: Run segmented runtime QA on a Unity project using a local screen agent (vision model + UI automation on the same machine), before Asset Store submission or release. Use when compile/import checks pass but nobody has actually played the build, or when setting up repeatable pre-submission QA.
license: MIT
---

# Unity QA with a local agent

Import/compile passing is not QA. Real bugs — inverted input, broken moving
platforms, boss-arena keys, stomp detection — survive compilation and die
only in play. This workflow plays the game in segments with a local agent so
screenshots never leave the machine; only text verdicts travel.

## Setup

- [ ] **Mode lock**: one heavyweight at a time on a 16 GB card. Stop the
      local LLM server / ComfyUI before Unity QA; verify VRAM cleared with
      `nvidia-smi`. The vision eye and the game share the GPU budget.
- [ ] **Local eye**: vision model on the same machine reads screenshots and
      returns text only. If the eye is slow or blind, fix that first —
      QA verdicts from a blind eye are fiction.
- [ ] **Hand**: UI automation (accessibility tree first, OCR second, vision
      grounding for small icons). Coordinate clicks need screenshot context
      and DPI scaling accounted for; a click that "should" land is not a
      click that landed — verify state after every action.
- [ ] Never run Unity/Hub elevated; licensing IPC breaks in confusing ways.

## Segmented QA design (the part that works)

Do not ask an agent to "play the whole game". Split into mechanism segments,
each with a debug teleport/setup so the agent starts at the thing being
tested:

- [ ] Movement: left/right, acceleration, stopping
- [ ] Jump: height, coyote/buffer if claimed, landing
- [ ] Pause/resume, restart after death
- [ ] Hazards: pit fall, enemy contact, stomp kill
- [ ] Pickups/keys/doors, boss arena entry and exit
- [ ] HUD: health/score update, game over and win screens
- [ ] Menus: title → play → pause → quit, settings persistence
- [ ] Template-specific claims: every feature named in the store copy gets
      one segment. If the listing says it, QA proves it.

Each segment: setup → action → **observable assertion** (screen state, HUD
value, scene name) → pass/fail with evidence text.

## Logic tests underneath

- [ ] Pure-logic systems (damage, economy, dialogue graph, save/load) get
      unit-style test cases run headlessly first — hundreds of cases are
      cheap and catch the bugs playtesting walks past.
- [ ] Cross-review test cases with a second model/person; the author of the
      code writes tests that agree with the code.
- [ ] Check sibling code for the same bug class once one is found.

## Pre-submission checklist

- [ ] Clean import into an empty project on the target LTS version, zero
      console errors *and* warnings
- [ ] Demo scene runs from a cold start; no missing references, no pink
      materials, no placeholder text
- [ ] Namespaces/asmdefs tidy; no third-party assets without license proof
- [ ] AI-generated content disclosed per store policy
- [ ] Price, cover art, and copy agree with each other (regenerate covers
      when price changes; use new filenames to dodge client caching)
- [ ] Copyright line on title screen; documentation matches actual controls

## Reporting

```
Segment: <name>  Result: PASS/FAIL
Evidence: <what the local eye saw, in text>
Bug: <repro steps if fail>  Severity: blocker/major/minor
```

Rules: never report "QA passed" from compile results; never report a
window closed / build finished without verifying actual state locally;
a segment not run is "not run", not assumed green.
