# Friction log — modifier bake-off

One line per event via the `kblog` shell function. Nightly: tally
misfires/hour-of-typing, wrong-modifier events, FATAL events (unintended
destructive action in vim/terminal), subjective speed 1-5.

Phase 1+2 (merged, shipped 2026-08-11): esc/ctrl mod-tap + mirrored
alt/shift rails. Baseline measurement starts here.

---

2026-08-23 STRUCTURAL top-left LAlt reach trips owner on every WM chord;
hand lives bottom-left (pinky Shift + thumbs). Recurring, not a one-off.
2026-08-23 STRUCTURAL alt+shift chords feel unnatural — audit confirmed
mechanics: every cross pair leaves one hand pinky-corner-holding under
its own tapping fingers; alt-shift-semicolon/tab/1/0 physically
impossible (dotfiles docs/aerospace-silakka54-audit.md).
2026-08-23 STRUCTURAL zellij defaults fully shadowed by AeroSpace's
global alt grab (alt-f et al.); resolution assigned to zellij remap,
not the WM. See docs/2026-08-23-thumb-alt-proposal.md.

---

Phase 2.2+3 combined (flashed 2026-08-23): thumb-Alt + Cmd rails +
left-home stickies + utility keys. Baseline RESTARTS here; entries above
belong to the retired Phase 1+2 baseline. Tags: rail (dedicated-chord
event), sk (sticky-path event), to (sticky timeout).

2026-08-23 15:19 aerospace.toml changed mid-baseline: pruned alt-s/alt-w/alt-slash/alt-shift-space/alt-shift-minus/alt-shift-equal + sketchybar line, alt-m gained --wrap-around, alt-semicolon = workspace-back-and-forth added; alt-tab removal pending owner verify of alt-m.
2026-08-23 15:41 alt-m wrap-around verified by owner; alt-tab unbound in aerospace.toml (option-tab now passes through to apps).

---

Thumb Cmd + bottom-row mods + Both layer (flashed 2026-12-02, left half):
Enter hold = Cmd, C/comma hold = Ctrl, dot hold = Alt, Lower+Raise =
kitty layer (workspaces 1-9, pane focus, maximize, Go to, cmd+PgUp/PgDn).
Baseline RESTARTS here. Tags: ret
(Enter-hold event), brm (bottom-row mod event), both (Both-layer event).
