# Current controls

Thumb positions, in keymap order:

| Position | Tap | Hold |
| --- | --- | --- |
| 36, left | Space | Function; both trackballs scroll |
| 37, left | Backspace | Numbers |
| 38, left | Delete | Media |
| 39, right | Enter | Media |
| 40, right | Space | Shift |
| 41, right | Escape | Numpad; both trackballs scroll |

The existing thumb bindings and tap/hold settings are unchanged. Function and
Numpad keep their key assignments. Holding either top thumb key enables scrolling
on both trackballs, for same-hand or opposite-hand use. Function and Numpad are
the fourth and fifth layers (ZMK indices 3 and 4). Releasing the last active
scroll-layer hold restores ordinary cursor processing. Vertical scroll is
reversed relative to each ball's cursor orientation. Both scroll overrides use an X/Y scaler of `1/4` before mapping to wheel events,
then a wheel scaler of `1/16`, for effective `1/64` sensitivity and a 16 ms rate
limit. This gives one quarter of the previous scroll output. Fractional motion
is retained, so slow movements accumulate instead of being discarded.

Auto Shift is disabled on Base and Numbers. Those keys use ordinary key presses;
uppercase and shifted symbols require explicit Shift. The custom Auto Shift
macros have been removed. Thumb tap/hold behavior, including Space/Shift,
retains its previous timing.

## Media

Holding Delete or Enter enables Media without enabling scrolling. An independently
held Function or Numpad layer still enables scrolling on both balls.

```text
                   LEFT                                 RIGHT
 —       —       —       —     ALT   LCLICK | LCLICK ALT    F7    F8    F9   F12
 —       —       —     WIN←   WIN→  RCLICK | RCLICK SLCK   F4    F5    F6   F11
 —     WIN↑    WIN↓   CAPTURE    —      —   | INSERT PAUSE  F1    F2    F3   F10
```

`—` means disabled. Media's click, Alt, function-key, window-switching, and
capture bindings retain their previous positions.

## Maintenance

From Base, press either pair within 50 ms and hold it for about 500 ms:

```text
LEFT THUMBS                          RIGHT THUMBS
[36 Space] [37 Backspace] [38 Delete] | [39 Enter] [40 Space] [41 Escape]
 \--------- Maintenance ----------/    \--------- Maintenance --------/
```

After the guard expires, keep both thumbs held and press the command key.
Releasing either participating thumb exits Maintenance. A short recognized
chord does nothing: its constituent tap actions are consumed. Other key presses
cannot shorten the guard, but hold/tap processing may buffer them; wait for the
guard to finish before pressing a command. Entry is available from Base only.

```text
┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐                     ┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│ BTSEL 0 │ BTSEL 1 │ BTSEL 2 │ BTSEL 3 │ BTSEL 4 │    —    │                     │    —    │ BTSEL 4 │ BTSEL 3 │ BTSEL 2 │ BTSEL 1 │ BTSEL 0 │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤                     ├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│ BT PREV │ BT NEXT │ OUT TOG │  STUDIO │    —    │    —    │                     │    —    │    —    │  STUDIO │ OUT TOG │ BT NEXT │ BT PREV │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤                     ├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│  RESET  │  BOOTLD │  BT CLR │    —    │    —    │    —    │                     │    —    │    —    │    —    │  BT CLR │  BOOTLD │  RESET  │
└─────────┴─────────┴─────────┴─────────┼─────────┼─────────┼──────────┬┬─────────┼─────────┼─────────┼─────────┴─────────┴─────────┴─────────┘
                                        │    —    │    —    │    —     ││    —    │    —    │    —    │
                                        └─────────┴─────────┴──────────┘└─────────┴─────────┴─────────┘
```

In the diagram, `—` means disabled. All six thumb positions and unused finger
positions are disabled on this layer.
Bluetooth commands operate on the central keyboard's host profiles, whichever
half provides the command key. CLEAR clears the selected profile's pairing.
Reset and bootloader commands target the half where the command key is pressed.
OUTPUT toggles USB/Bluetooth output, and STUDIO unlocks ZMK Studio.

The right half is central. Its 39+41 combo remains usable when the left half
is disconnected. A disconnected left half cannot receive software reset/boot
commands and needs its physical recovery mechanism.

Positions 37 and 40 are not added to any new combos. Existing combos, including
38+39 Undo and 1+2+37+40 Tab, are unchanged. Positions 36 and 41 now participate
in a 50 ms combo window on Base, which can briefly defer their normal actions.

## Hardware checks

1. Confirm the left, right, and settings-reset CI builds pass before flashing
   the regular firmware artifacts to the matching halves.
2. Check that holding a letter/number no longer automatically shifts it, and
   that explicit Shift still works. Check all six thumb taps and holds, especially
   rapid Backspace and Space,
   Space/Delete overlaps, Enter/Escape overlaps, and the existing Undo combo.
3. On Media, exercise every formerly dangerous position: none should select a
   profile, clear pairing, reset, or enter bootloader. Check both click/Alt groups.
4. Hold left Space/Function and move each ball: both should scroll. Hold right
   Escape/Numpad and repeat: both should scroll. Test same-hand and opposite-hand
   use, vertical/horizontal direction, sensitivity, and return to cursor movement
   on release. Hold both thumb layers, release one, and confirm scrolling stays
   enabled until the other is released.
5. Try each maintenance chord briefly: no command or thumb tap should occur.
   Hold for 500 ms, select a profile, release either thumb, and verify exit.
   Repeat with the other release order and the other half's entry chord.
6. With the left half off, verify the right chord still opens Maintenance.
   Test mirrored reset/bootloader commands one half at a time when ready to
   reconnect or flash that half; clearing pairing requires pairing again.
