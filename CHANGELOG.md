# Changelog

Every version of Material Thingy, what changed and why. For the full write-up with pictures, see the [design story](docs/design-story.md) or the version tabs on the [website](https://luxry-xy.github.io/material-thingy/).

These stayed the same in every version:
- Outside size: 9.75 × 4 × 5.00 in.
- Material: 1/4 in. (6.35 mm) wood.

---

## V4.1: Open sections (final)

**Problems**
- Cross dividers inside the pen sections took space away from the pens and pencils, and there are a lot of them.
- The index-card mods weren't needed, because there's already a card holder.
- Some parts stuck out of the board, so they couldn't be laser-cut flat.

**Added**
- An open marker section (left) and an open pen/pencil section (right).
- A handle bar across the top of each section, stopping 3 in. above the floor so pens fit under it.
- Cut files: 29 DXF files in mm, a parts list (CSV), a cut preview and a STEP model in mm.

**Removed**
- Cross dividers inside the sections.
- The 0.75 in. gap between the two sections.
- Index-card mods C1–C5 and layout D.

**Fixed**
- The locator tabs and floor keys are now small separate pieces that glue into slots, so all 47 parts are flat.
- The story top and bottom are now identical, so one file cuts both.
- The STEP model exported in metres. It was converted to mm.

## V4: Drawer story

**Problems**
- The organizer needed to hold more.
- The tape roller made everything more complicated.
- 3D prints should only be used when they're necessary.

**Added**
- A 2 in. drawer story under the box, so the full stack is 7.00 in. tall. It sits underneath so it doesn't cover the tall pens.
- A drawer with 3 bays. One bay is 3.25 in. wide to fit 3 × 3 sticky pads.
- 4 locator tabs that drop into the box's floor slots. Matching slots underneath let another story stack below.

**Removed**
- The tape stud (TP1–TP3) and the B6 tape slots. The base goes back to B4.

**Changed**
- Everything is wood with tab-and-slot joints. There are no 3D prints.
- Each floor slot is now shared. The front half takes a section key and the back half takes a story tab.

## V3: Lift-out sections and clip-ons

**Problems**
- Pens and markers take about 75% of the space.
- You couldn't pull a whole section out, like the markers.
- Sticky notes and trays took up room inside the box.
- There was no place for tape.

**Added**
- Lift-out sections K1–K5, each with a handle and floor keys. Picks: K3 (grid) and K2 (rows).
- Clip-on sticky-note mods CS1–CS5 that hang outside from the notches. Pick: CS1.
- Clip-on tray mods CT1–CT5. Pick: CT2.
- A tape stud on the short side, TP1–TP3. The pick, TP2, adjusts for 3 tape widths and comes out.
- Base B6: B4 plus slots for the tape stud.

**Changed**
- The height is locked at exactly 5.00 in.

## V2: Notch rail and mods

**Problems**
- The box only held pens, pencils and markers.
- The dividers were glued in, so nothing could be rearranged.

**Added**
- Base B4: a notch rail with 10 notches per long wall, plus a floor slot under each notch. B1–B5 were compared.
- Removable mods, 5 designs each with one pick:
  - Sticky notes S1–S5 (pick S2).
  - Pens P1–P5 (pick P5).
  - Trays T1–T5 (pick T3).
  - Phone D1–D5 (pick D3).
  - Index cards C1–C5 (pick C4).
  - Tools L1–L5 (pick L5).
- Layouts A–D: everyday desk, phone + supplies, art and craft, and study cards.
- One Onshape FeatureScript ([`cad/organizer_v2.fs`](cad/organizer_v2.fs)) that builds every design from a code.

## V1: Original

- A 9.75 × 4 × 5 in. box with butt joints and glued-in dividers.
- It held pens, pencils and markers only.
