# Native tablet app: UI upgrade

New files
- app/src/main/java/.../ui/components/ToolIcons.kt        custom icons: ballpoint, fountain nib, highlighter, eraser, lasso, magic wand, shapes, text
- app/src/main/res/drawable/ic_launcher_{background,foreground,monochrome}.xml   new adaptive launcher icon (navy tile, notebook page + amber pencil)

Edited files
- ui/components/StylusToolbar.kt   uses ToolIcons; tool buttons now animate (colour fade + springy select)
- ui/components/PageNavigator.kt   "New Page" button removed (the floating page pill is no longer shown at all)
- ui/components/NoteTabBar.kt      top-bar "+ Page" button removed
- ui/screens/MainTabletScreen.kt   page navigator only shows while scrolling / changing page (fades after ~1.8 s);
                                   end-of-notebook "Add page" is now a quiet outlined button
- ui/theme/Color.kt, Theme.kt      refined indigo-blue palette, cooler canvas, new dark palette, rounded shapes
- res/mipmap-anydpi-v26/ic_launcher*.xml   point to the new icon (incl. Android 13 themed icon)

Not compiled here (no Android SDK in my sandbox). Kotlin syntax of every changed file was checked with kotlinc,
and ToolIcons.kt was type-checked against Compose API stand-ins. If the GitHub Actions build reports an error, send me the log.

## Round 2: palm / zoom / pin / clear fixes
- InkCanvas.kt: (1) when a stylus starts a gesture, all other touches are ignored (previously pen + resting palm = "two fingers" = pinch-zoom + pan);
  (2) finger touches while the pen is hovering/just used (1.2 s) are rejected as palm; (3) new `isZoomLocked` parameter blocks pinch zoom / two-finger pan;
  (4) removed a per-frame list allocation and an unconditional per-frame filter.
- MainTabletScreen.kt: zoom-lock button (lock icon) in the zoom pill, locked by default; bigger zoom buttons;
  Unpin now actually hides the toolbar (the "expanded" flag is reset, and collapses after a stroke); Clear Page asks for confirmation.
- NotebookHeader.kt: unpinned state keeps the pin icon (dimmed) instead of a dash.
