---
summary: "In-game header: round icon buttons left and right, centred title. Built-in actions (back, archive, theme, hint, more) plus custom buttons with callbacks."
when:
  - Top of the game screen.
whenNot:
  - "Landing pages: the ZON frame provides that header."
faq:
  - question: Handlers, events or customActions?
    answer: 'Svelte / vanilla: `handlers`. Angular: `(zon-nav)="…"`. Game-specific buttons (print): `customActions`.'
  - question: The theme button changed this whole site. Why?
    answer: Its default action toggles `html.color-scheme-dark`, the ZON frame convention, and fires `colorscheme` on window. This site uses the same convention.
  - question: How do I put focus back on a button when my own dialog closes?
    answer: "`nav.focusAction('more')`. The buttons are inside the shadow root, so an id or `document.querySelector` from the page does not find them. A `<zon-game-dialog>` opened through `<action>-dialog` returns focus by itself."
  - question: The bar appears late and the board jumps. What do I do?
    answer: Load `critical.css`. It holds the bar's height until the script has run. For a visible placeholder see the Skeletons guide.
a11y:
  - topic: Names
    text: Every icon button has a German aria-label; override with `<action>-label`.
  - topic: Theme
    text: role="switch" with aria-checked, synced with the frame’s colour scheme.
  - topic: Menus
    text: archive and more have aria-haspopup="dialog" and aria-expanded.
  - topic: Focus
    text: "`focusAction(action)` returns focus to a bar button after a menu or dialog the game manages itself."
  - topic: Disabled
    text: aria-disabled keeps disabled buttons discoverable.
replaces:
  - sudoku `game/game-header` + `darkmode-toggle` (copied by wortiger)
  - Wortgeflecht `GameHeader.svelte`
---
