# behave

Behavior of controls for the `ui` package of Blood, without a look. The application owns the state and draws the parts. It is for desktop applications, and [Vercel UI SDK](https://github.com/vercel-labs/ui) gave the idea. Blood is pre-alpha, thus each version of `behave` is for one version of Blood.

| behave | Blood |
|---|---|
| 0.1.0 | 0.0.27 |

## Install

```sh
blood pkg add ui --allow-ffi --allow-callback blood_ui_live_relayout_cb
blood pkg add github:tomaspgwk/behave@v0.1.0
```

`behave` uses the `ui` of your package, and has no other permission.

## Contents

| File | Behavior |
|---|---|
| `split.blood` | The width of a pane, from its edge: limits, fold, double click, arrow keys |
| `sort.blood` | A long list whose rows the hand or the keyboard moves, with scroll at its edges |
| `sort_keys.blood` | The keys and the notes for a screen reader that the ordered lists share |
| `arrange.blood` | The order of entries of any size, in a list, a line or a grid, also in groups |
| `transfer.blood` | Entries that move between lists |
| `tree_sort.blood` | The order and the levels of a tree |
| `auto_scroll.blood` | The scroll of the parts of a window during a drag |
| `move.blood` | A thing that the user puts in any place |
| `resize.blood` | A box that the user changes from its edges and corners, or draws |
| `spans.blood` | Ranges on tracks: a calendar, a plan, a video |
| `pad.blood` | A value in two dimensions |
| `swipe_actions.blood` | Actions behind a row |
| `hold.blood`, `repeat.blood` | A press that must last, and a press that repeats its action |
| `preview.blood` | An option that the user tries before the choice |
| `canvas_view.blood`, `connect.blood` | The movement and the zoom of a surface, and lines between its ports |
| `spot.blood` | Points, and how far is a drag |
| `scroll.blood` | The visible lines, the thumb and the wheel of a long list |
| `slide.blood` | A value along a line |
| `tip.blood` | The wait and the place of the name of a control |
| `layer.blood` | A menu or a dialog that takes all the input |
| `area.blood` | A press with a name, a hand without a look, and a shield for what is below |
| `position.blood` | The place of a window beside its control, with its arrow |
| `layers.blood` | The windows that are open: which one gets a press out, the Escape and the keys |
| `popup.blood` | When a menu, a popover, a dialog or a tooltip opens and closes, and where the focus goes |
| `safe_area.blood` | The way of the pointer from a control to its window |
| `focus_return.blood` | Where the focus goes when a layer or an item goes away |
| `sheet.blood` | A panel that the hand moves from an edge, with places where it rests |
| `velocity.blood`, `snap.blood`, `sector.blood` | The speed, the throw, the rubber band, the places of rest and the direction of a hand |
| `presence.blood` | What stays on the screen until its motion ends |
| `disclosure.blood`, `gauge.blood` | The button of a panel, and a bar with a value |
| `shortcuts.blood` | Keyboard shortcuts and sequences, for each layer and scope, and their text |
| `color_scheme.blood` | Light, dark or as the system, and a saved choice |

A behavior has three parts:

1. A state without input or output, and one function that applies an event to it: `Split.hear(event, range)`.
2. A function that puts the pointer and the keyboard on a node, and sends events: `on_split`, `on_sort`.
3. No colour, no font and no text. The name for a screen reader is a parameter.

```blood
// In the state, and in the update:
side: behave.Split = behave.Split { size: 240.0 }
.SizeSide(event) => { let _ = s.side.hear(event, RANGE) }
// In the view:
v.rect("edge", ui.Box { w: .Fixed(8.0), h: .Fill, style: look })
behave.on_split(mut v, s.side, RANGE, 16.0) { e => .SizeSide(e) }
```

- `on_split`, `on_wheel` and `shield` use the node just closed. `on_sort` and `press` use the open container.
- `ui` gives an event only to the nearest `on_input`. A row with its own handler MUST send the wheel to its list.
- The functions with a composite (`on_arrange`, `on_transfer`, `on_tree_sort`, `on_spans`, `on_preview`) go on the container. The application gives them the areas of the entries, because `ui` does not tell them. The entries MUST NOT have a handler of their own, but a button in an entry gets its click.
- The application keeps the present text of a note (`Sort.note`, `Arrange.note`) and gives it as `said`.
- When the data changes during a drag, call `follow` (`Arrange`, `Transfer`, `TreeSort`, `Spans`).
- After `SortDone.Land`, send `Settle` after `LAND_MS`. Without it, the row stays above the list.

## Test

```sh
blood test --release --timeout=100
```

The tests with `model:` in their name examine each order of the events of a behavior, with `verify`.
