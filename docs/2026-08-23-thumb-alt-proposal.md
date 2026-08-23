# Proposal: Phase 2.2 — thumb-Alt + mirrored Cmd rails

Status: PROPOSED 2026-08-23 (owner leaning A; not approved, not built).
Origin: AeroSpace × Silakka54 keybind audit in the dotfiles repo
(`~/Dev/dotfiles/docs/aerospace-silakka54-audit.md`) plus a brainstorm
session with the owner. This document is the complete record for the
resuming ZMK agent: all candidate architectures, the full pros/cons and
consequences of the preferred one, and the open decisions.

## Fixed constraints (settled with owner 2026-08-23)

1. **AeroSpace keeps alt, including alt-f.** Zellij is the evictable
   tenant: its keybinds are fully redefinable (`config.kdl`,
   `keybinds clear-defaults=true`, or the 0.41+ "non-colliding" preset
   behind a Ctrl-g lock). Multiplexer choice is uncommitted (kitty
   native is the long-standing default; tmux and zellij are
   experiments), so the WM must not depend on any multiplexer outcome.
2. **ZMK-side fixes may be primary.** Owner approved.
3. **Bare-laptop fallback is mandatory.** Silakka54 is the main board
   everywhere, laptop sometimes; Karabiner on the work machine is
   possible but NOT guaranteed. Therefore aerospace.toml must remain
   fully drivable on a stock MacBook internal keyboard with no
   Karabiner. This kills Hyper/F13-F20 as the primary scheme.
4. **Bounded deviation from a standard keyboard.** Owner's words.

## The problems being solved

- Three AeroSpace chords are physically impossible on the current
  layout (all four corner mods live on pinky outer columns):
  `alt-shift-semicolon` (service mode), `alt-shift-tab`
  (move-node-to-monitor), `alt-shift-1` / `alt-shift-0`.
- Every reachable alt+shift chord forces a same-hand pinky-corner hold
  under the tapping fingers — the defect stage 0.1 eliminated for plain
  alt+hjkl, reintroduced by the two-modifier layer.
- Owner's stated ergonomic complaint: the hand lives bottom-left
  (pinky Shift + thumb cluster); the jump to top-left LAlt "always
  trips me up".
- Alt is oversubscribed: AeroSpace (global grab), terminal Meta
  (`macos_option_as_alt yes` in kitty), zellij defaults.

## Candidate architectures

### A. Thumb-Alt + mirrored Cmd rails — RECOMMENDED, owner leaning yes

Physical changes (exactly three keys change identity):

| Position | Today | Proposed |
|---|---|---|
| 0 (top-left corner) | LALT | **LGUI** |
| 11 (top-right corner) | RALT | **RGUI** |
| 48 (left outer thumb) | LGUI | **LALT (plain held kp)** |

Everything else — Shift bottom corners, RCtrl, esc_ctl, quote,
Lower/Raise/Space/Ret/Bspc — unchanged. aerospace.toml stays a standard
alt scheme, so the laptop fallback is automatic and Karabiner-free.

### B. Config-only (board untouched)

AeroSpace rebinds around reachability: service mode → `alt-semicolon`,
move-node-to-monitor into service mode, `alt-shift-1/0` stay dead until
bake-off Phase 3 stickies. Cheapest; leaves the top-left reach — the
owner's actual complaint — completely unfixed. Fallback if A's Cmd
retrain proves intolerable.

### C. WM layer on the thumb emitting pre-chorded LA()/LA(LS()) codes

REJECTED: strictly more ZMK machinery than A for zero gain. A plain
held LAlt on the thumb composes with Shift naturally and stays
standard-semantics.

### D. Hyper/F13-F20 WM layer (the bake-off's parked adjunct)

REJECTED as primary by constraint 3 (untypeable on a bare internal
keyboard). Remains available later as an *additive* layer — AeroSpace
tolerates duplicate bindings, so hyper variants could be added alongside
the alt scheme without replacing it.

### E. Single Cmd rail variant (top-right only, keep a corner Alt)

REJECTED: cmd + right-hand letters (cmd-p, cmd-o, cmd-i) would have no
cross-hand path at all. If A is adopted, both rails or nothing.

## Architecture A — full consequence analysis

### What it fixes (verified chord by chord)

- alt + any finger key: left thumb + finger, either hand. Same gesture
  class as Lower/Raise layer holds. Top-left trip-up gone.
- alt-shift + right-hand key (hjkl moves, 6-0): LAlt thumb + LShift
  pinky — a bottom-left claw, both anchors where the hand already
  lives — plus the target. The audit's "structurally wrong" finding
  dissolves.
- alt-shift-semicolon: LAlt(thumb) + LShift(L pinky) + semi(R pinky).
  POSSIBLE. Service mode returns from the dead.
- alt-shift-tab: LAlt(thumb) + RShift(R pinky) + Tab(L pinky). POSSIBLE.
- alt-shift-1: LAlt + RShift + N1. alt-shift-0: LAlt + LShift + N0.
  Both POSSIBLE. Workspaces 1 and 10 accept windows again.
- alt-enter: two different thumbs. alt-backspace (macOS word-delete):
  two different thumbs. alt+arrows (kitty word-nav maps): LAlt thumb +
  Raise (right thumb) + hjkl. All fine.
- Cmd rails, opposite-corner rule: cmd-c/v/x/z/a → RGUI cross-hand;
  cmd-p/o/i/u → LGUI cross-hand; cmd-1..5 → RGUI, cmd-6..0 → LGUI
  (kitty tabs fine); cmd-space → LGUI(L pinky)+Space(L thumb), pinky
  and thumb are different digits, so the Raise+Space `LG(SPACE)` macro
  becomes redundant (keep or drop — owner call); cmd-tab → RGUI + Tab
  cross-hand.

### Cons and risks — the honest list

1. **Cmd retrain is the dominant cost.** 17+ cmd chords in the measured
   inventory (incl. cmd+1..9 kitty tabs) move from a thumb hold to
   corner rails with an opposite-corner discipline. The bake-off
   research says modifier changes take weeks to months; expect a noisy
   friction log. Note: bakeoff-plan.md's own rejected-items list
   already concedes "every winning architecture relocates or demotes
   the dedicated Cmd thumb" — this was anticipated, not contradicted.
2. **cmd-shift + right-hand letters becomes the new worst chord
   class.** cmd-shift-p (VS Code palette, heavy use), cmd-shift-l,
   cmd-shift-o: whichever pairing is chosen, the right hand ends up
   holding a pinky corner while its own ring/middle finger taps.
   Exactly the cramp being evicted from alt-shift, transferred to a
   lower-frequency but non-trivial family. Mitigations, in order:
   Phase 3 stickies dissolve it later; app-side remaps; accept it.
   cmd-shift + left letters (cmd-shift-t, cmd-shift-4 screenshot) are a
   milder stretch (LShift + same-hand letter + RGUI cross).
3. **Screenshot chord regresses.** cmd-shift-4 today is a comfortable
   thumb+pinky+index claw; it becomes RGUI + LShift + 4 with a
   pinky-bottom-to-number-row same-hand stretch.
4. **cmd-tab sustained hold moves to a pinky corner.** Browsing the app
   switcher means holding RGUI at the top-right corner, not resting a
   thumb. Fatigue watch-item, not a blocker.
5. **alt-space chords become impossible** (LAlt and Space share the
   left thumb). Nothing currently binds plain alt-space (AeroSpace's
   alt-shift-space is being deleted; service-mode `f` covers the
   floating toggle). Latent constraint — document, monitor.
6. **alt + Lower-layer keys become impossible** (LAlt outer thumb,
   Lower middle thumb, same digit). Alt+F1-F10 chords can never exist.
   No current consumer. The parked F-chord WM adjunct would need the
   Raise side or a different trigger if ever revived.
7. **Left thumb load rises.** Getreuer warning (bake-off finding 7):
   one frequent key per thumb is the safe load. Left thumb would carry
   Space (tap-heavy) + Lower (hold) + Alt (hold, WM spam). Counterpoint:
   the spam load moves off the pinky (weakest digit) onto the thumb
   (strongest), and holds strain less than taps. Log fatigue explicitly.
8. **Cross-device divergence changes shape, not size.** Today Alt
   diverges between boards (corner vs option key); after A, Cmd
   diverges (top corners vs bottom thumb row on the laptop). One
   divergence traded for another; the traded-away one is the
   higher-frequency-spam modifier, which is the right direction.
9. **Bake-off baseline resets.** Phase 1+2 measurement (started
   2026-08-11) is superseded; Phase 2.2 restarts the friction-log
   clock (minimum 7 days, extend to 14 if promising-but-unstable, per
   the locked decision rules). Phase 3 (Callum stickies) still runs
   afterward against the new baseline — A does not preempt it, and
   cons 2-4 are exactly what Phase 3 would be measured on.
10. **Tap of the new thumb key emits bare Alt.** Harmless on macOS (no
    default bare-Alt action). Do not make it a hold-tap now (YAGNI;
    bake-off bias against dual-role keys).

### Companion changes (dotfiles side, under A)

- aerospace.toml: prune `alt-slash` (duplicate of `alt-e`); collapse
  the accordion triplet to `alt-comma` alone (drop `alt-s`, `alt-w`);
  delete `alt-shift-space` (service `f` covers it) and
  `alt-shift-minus/equal` (resize mode covers it; minus is not on the
  Silakka base layer anyway); remove the dead `exec-and-forget
  sketchybar` startup line. Service mode STAYS on
  `alt-shift-semicolon` — reachable again under A, and unchanged for
  the laptop.
- `home/.zshrc`: add `bindkey -e`. zsh is currently in viins by
  accident (`EDITOR='nvim'` contains "vi"; verified live), which
  silently breaks kitty's alt+right word-forward map (ESC-f arms vicmd
  find-char and eats a keystroke).
- Zellij, if ever adopted: non-colliding preset or full remap in
  config.kdl. Never resolved on the AeroSpace side.

## Decision points for the resuming agent

1. Owner approval of A as bake-off amendment Phase 2.2 (leaning yes as
   of 2026-08-23; cons 1-3 above are the material ones to re-present).
2. Keep or drop the now-redundant Raise+Space `LG(SPACE)` binding.
3. cmd-shift-p mitigation choice (accept / app remap / defer to
   Phase 3).
4. Amend bakeoff-plan.md (it is LOCKED — amendment needs explicit owner
   sign-off) and restart the friction-log baseline on flash day.
