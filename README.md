<p align="center">
  <img src="docs/icon.png" width="160" alt="Rugintosh icon">
</p>

<h1 align="center">Rugintosh</h1>

<p align="center">
  <b>A real rug for your Mac desktop. Sweep your mess under it.</b><br>
  Cloth physics · swaying fringes · 24 hand-picked rugs with their stories · a cat that naps on it
</p>

<p align="center">
  <a href="https://github.com/mozgor19/rugintosh/releases/latest"><b>⬇︎ Download for macOS</b></a>
  &nbsp;·&nbsp; macOS 13 Ventura or later · Apple Silicon & Intel · free
  &nbsp;·&nbsp; <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="A rug on the desktop with a folded corner, files hidden underneath and a cat asleep on top">
</p>

<!-- Add a screen recording here once you have one:
<p align="center"><img src="docs/demo.gif" alt="Rugintosh in action"></p>
-->

## What it does

Rugintosh lays a rug on your desktop, just above your desktop icons and below every window. Lift a corner, slide files underneath, let it fall back, and they're gone from sight. Your files stay exactly where they were; the rug only covers them.

- **It behaves like a real rug.** Grab it anywhere and it bends, folds over itself and wrinkles like heavy wool. Let go and it stays put. Fold a corner back and it stays folded.
- **Fringes that move.** The tassels are simulated thread by thread: they swing when you fling the rug, hang when you lift it and trail behind when you drag it.
- **24 rugs, each with a story.** From Anatolian kilims and Uşak star rugs to Tabriz medallions, Japanese waves and mid-century modern. Every rug comes with a short introduction and "Did you know?" notes about the culture behind it.
- **10 colorways for every rug.** Navy, emerald, turquoise, mustard, burgundy, plum, dusty rose, sand, charcoal and the original. The recoloring keeps the pattern's contrast, so every rug stays readable in every colorway.
- **Move, rotate, resize.** Hold <kbd>⌥ Option</kbd>: corner handles appear. Drag a corner to rotate and resize (it snaps to straight angles), drag the middle to move it.
- **One-key cover-up.** <kbd>⌥ Option</kbd> <kbd>⇧ Shift</kbd> <kbd>R</kbd> rolls the rug out over your whole desktop, perfect before a screen share. Press again and it goes back exactly as it was, folds and all.
- **A cat.** Every now and then a cat (ginger, silver tabby or tuxedo) walks in, turns a few circles on the rug and falls asleep. Click it and it purrs. Pull the rug and it bolts.
- **Daylight.** The light follows the clock: warm morning sun from the left, white at noon, orange in the evening, a cosy lamp at night. Shadows move with it.
- **Sound (off by default).** Soft wool rustle when you drag the rug, a muffled thump when it lands, a purr when you pet the cat. Everything is synthesized on the fly; no audio files.
- **All desktops, or just one.** The rug is on every desktop by default, because your desktop files are too. Prefer a rug-free workspace? Pin it to the desktop you're on, and it'll slide in and out smoothly as you switch desktops.
- **Light on your battery.** When nothing moves, the simulation and rendering go to sleep.

## The rugs

<p align="center"><img src="docs/rugs.jpg" alt="All 24 rugs"></p>

## Every rug, ten colors

<p align="center"><img src="docs/colors.jpg" alt="One rug in ten colorways"></p>

## The cat

<p align="center"><img src="docs/cats.jpg" alt="Three cats walking, sitting, sleeping and stretching"></p>

## Install

1. Download **Rugintosh-x.y.z.dmg** from the [latest release](https://github.com/mozgor19/rugintosh/releases/latest).
2. Open it and drag **Rugintosh** into **Applications**.
3. Open Rugintosh. A rug appears on your desktop and a little stag icon appears in the menu bar.

### "Apple could not verify Rugintosh…"

Rugintosh isn't notarized by Apple yet, so macOS shows a warning the first time you open it. To open it anyway:

- **macOS 15 Sequoia and later:** open the app once and click **Done** on the warning. Then go to **System Settings → Privacy & Security**, scroll down to the message about Rugintosh and click **Open Anyway**. Confirm with your password.
- **macOS 13–14:** right-click Rugintosh in Applications, choose **Open**, then click **Open** again.
- **Or in Terminal:** `xattr -dr com.apple.quarantine /Applications/Rugintosh.app`

You only need to do this once.

## Using it

| | |
|---|---|
| Drag the rug | It bends, folds and slides like cloth |
| Fold a corner back | It stays folded; slide files underneath, then flip it back |
| Hold <kbd>⌥</kbd> | Handles appear: corners rotate and resize, the middle moves, **Halılar** opens the rug picker |
| <kbd>⌥</kbd><kbd>⇧</kbd><kbd>R</kbd> | Cover the whole desktop / put the rug back (also brings a pinned rug to the desktop you're on) |
| Menu bar stag icon | Rug picker, show/hide, straighten, sound, daylight, cat, call the cat, all desktops / this desktop only, quit |
| Click the sleeping cat | ♥ (and a purr if sound is on) |

The interface is in Turkish for now.

## Privacy

Rugintosh needs no special permissions (no Accessibility, no Screen Recording), never connects to the internet and collects nothing. The only things it saves are your own settings: which rug, which color, where it lies and how it's folded.

## Uninstall

Quit Rugintosh from its menu bar icon and move it to the Trash. To also remove its settings:

```
defaults delete com.mozgor.rugintosh
```

## Credits

Made by [Mustafa Özgör](https://github.com/mozgor19).
The cloth and fringe physics, the recoloring and the sounds are written from scratch. The rug and cat artwork was created with AI image generation and then processed by hand for the app.

Rugintosh is free to download and use. See [LICENSE](LICENSE).
