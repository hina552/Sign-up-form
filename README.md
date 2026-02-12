**Odin Sign-Up: Rebuilt with Grid**

This is a new version of the last project. the first one was held together by complex calc() math and "eyeballed" alignment. It worked, but it was brittle.

This refactor replaces those hacks with CSS Grid and Subgrid. Now, the sidebar and the form share the same layout logic, so they stay perfectly aligned without me having to guess pixel values.

**What’s New:**

**Subgrid:** The logo section and the form are now "linked" If one moves, the other follows.

**Fluid Text:**Used clamp() so the typography scales smoothly between phone and desktop.

**responsive Fixes:** i Used minmax(0, 1fr) to stop the inputs from breaking the layout when the screen gets tiny now it shrinks when the viewport changes.

