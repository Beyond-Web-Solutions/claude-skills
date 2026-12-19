---
name: expo-ui-ios-design
description: How we design iOS screens in Expo apps built with @expo/ui (SwiftUI) so they feel like a real Apple app with their own character - Human Interface Guidelines basics (buttons, hierarchy, press states, loading, dark mode) plus our preferred direction - show what data means with custom visuals (meters, scales, signs) instead of plain rows, a big hero value in its meaning colour, hero maps under a transparent bar, and plain-language explanations for beginners. Use this only for iOS screens in Expo with @expo/ui/swift-ui (.ios.tsx files) - not for Android, web or other stacks. Use it whenever you design, build or review such a screen, when the user says a screen looks plain, cluttered, unclear, "not Apple-like" or "ugly", or asks to make an app nicer, clearer or more special.
---

# Expo UI iOS design

Scope: iOS only, Expo apps rendering with `@expo/ui/swift-ui` (in `.ios.tsx`
files, see `expo-platform-variants`). Android and web follow their own platform
guidelines; do not apply this there.

Goal: a screen a beginner understands in one glance and an expert still finds
depth in. Follow Apple's Human Interface Guidelines for structure and
behaviour; add character with a few custom visuals, never with decoration.

Source: https://developer.apple.com/design/human-interface-guidelines/
(readable as JSON: `https://developer.apple.com/tutorials/data/design/human-interface-guidelines/<page>.json`).
Check the page for the component you build instead of guessing.

## 1. HIG rules we always apply

- **One or two prominent buttons per view.** The main action is a full-width
  capsule (`controlSize("large")`, prominent style); a second one sits next to
  it in a row, bordered. Everything else is a row, a menu or a toolbar item.
- **Style, not size.** Show importance with weight, colour and placement, not
  with giant controls.
- **Every tappable thing has a press state.** List rows keep the default button
  style (they highlight); don't make them `plain`.
- **Feedback for every action:** haptic (selection on tap, success/error on
  finish), a spinner in the row that is loading, and content as soon as possible.
- **System colours and text styles** (`label`, `secondaryLabel`,
  `secondarySystemGroupedBackground`, `title3`, `subheadline`, `footnote`) so
  dark mode and Dynamic Type work. Check every custom colour in dark mode:
  black on dark and white on light both vanish.
- **Standard navigation:** back button where iOS puts it, swipe-back keeps
  working, no custom tab bars. Tabs stay full size.

## 2. The direction we like

Not a fixed card template, but a taste. Screens should **show meaning, not
just list data**: a beginner sees at a glance what something is and what it
means for them, an expert finds the exact numbers underneath. Ways to get there:

- **Visualise what a value means.** Where a row would say "Steepest: 24°",
  show it on a scale coloured like the real world (blue/red/black), with a
  marker. Other forms: a stacked bar for a mix, a journey line
  (from → duration → to), a sign or badge in its real colour, a meter.
  Pick the form that fits the data; invent one if none does.
- **One hero per block.** The value that matters is big, bold and rounded in
  its meaning colour; supporting values smaller and quieter.
- **Talk to the user.** A short verdict in their terms ("Fits your level",
  "Challenging for you") with a why, and one plain sentence explaining a
  number or rule. No jargon without an explanation.
- **Calm, native surfaces.** Grouped backgrounds, soft rounded containers with
  continuous corners, rounded system type, generous spacing, flat shapes. The
  character comes from the content visuals, not from decoration.
- **Delight in small doses**, like the onboarding pickers: symbol bounce on
  selection, haptics on slider steps, accent colour that carries meaning.

Example of this taste (Talvia, piste page, "Hoe steil?"): a title, the
steepest angle large in the piste colour with the average smaller next to it,
a blue/red/black scale with white markers where this piste sits, and a
footnote with the rule of thumb. Use it as a reference for the feel, not as a
component to copy everywhere.

A detail page reads roughly: what it is → main action → what it means for
you → key numbers → visuals → details → sources.

## 3. Example: hero header

For a detail page about a place or object: a full-bleed visual (map, photo)
running under the status bar, with **no navigation bar band** - hide the
header and float a glass circular back button at the safe-area top. Fade the
visual into the page background with a gradient, then overlap it with an
icon-like sign (white border, shadow) and a `largeTitle` bold rounded title,
a capsule chip (colour dot + label) and a one-line summary.

## Avoid

Opaque bars that clip content, tiny close buttons, centred multi-line text in
cards, emoji as icons, gradients as decoration, more than two prominent
buttons, numbers without a unit or label, jargon without an explanation.

## Checklist

- [ ] Max two prominent buttons; all taps have a press state and haptic.
- [ ] Key values are shown as meaning (a visual, a verdict), not only as rows.
- [ ] Plain-language explanation where a beginner could get lost.
- [ ] Looked at in light and dark mode, in the simulator.
- [ ] Nothing under the status bar or bars is clipped; swipe-back works.
