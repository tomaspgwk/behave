# The part of the hand

Rows for `PORT.md`. The files of the original are in `packages/core/src/foundation`.

| Original | behave |
|---|---|
| `direct-manipulation/area.ts` | `pad.blood` (`area.blood` is another thing) |
| `direct-manipulation/hold.ts` | `hold.blood` |
| `direct-manipulation/repeat.ts` | `repeat.blood` |
| `direct-manipulation/move.ts` | `move.blood` |
| `direct-manipulation/resize.ts` | `resize.blood` |
| `direct-manipulation/spans.ts` | `spans.blood` |
| `direct-manipulation/swipe-actions.ts` | `swipe_actions.blood` |
| `direct-manipulation/preview.ts` | `preview.blood` |
| `direct-manipulation/index.ts` | No counterpart: `behave` has one flat namespace. |
| `drag-and-drop/reorder.ts` | `arrange.blood` (all sizes, lines, grids and groups) and `sort.blood` (long lists of equal rows that draw only the ones on the screen). The keys and the notes are in `sort_keys.blood`. |
| `drag-and-drop/transfer.ts` | `transfer.blood` |
| `drag-and-drop/tree-reorder.ts` | `tree_sort.blood` |
| `drag-and-drop/auto-scroll.ts` | `auto_scroll.blood` |
| `drag-and-drop/draft-move.ts` | The `held` state of each file, and its `follow` when the data changes during a drag. The wait for a controlled value, the refused change and the return of the focus to an element have no counterpart: the application owns the value, and the node with the focus is the container. |
| `drag-and-drop/drag-preview.ts` | `copy_area` of `Arrange`, `Transfer` and `TreeSort`, and `Held.top` of `Sort`. The copy of an element has no counterpart: the application draws the entry again. |
| `drag-and-drop/pointer.ts` | `DRAG_MIN` and `Spot.is_drag` in `spot.blood`, and `repeat.blood` for `repeatWhileHeld`. The capture, one drag at a time, the missed release and the click after a drag are in `ui`. The lock of the pointer has no counterpart: `ui` does not have it. |
| `drag-and-drop/index.ts` | No counterpart: `behave` has one flat namespace. |
| `canvas/viewport.ts` | `canvas_view.blood` |
| `canvas/connect.ts` | `connect.blood` |
| `gestures.mdx` | `velocity.blood`, `snap.blood` and `sector.blood` (part of the popups). The pull to refresh and the sheet are movements of a finger. |

## Parts without a counterpart

| Part of the original | Reason |
|---|---|
| Fingers and pens in all the files: a second finger, `touch-action`, the menu of a long press, a tap that steps at its release | `ui` has only one pointer on the desktop. |
| `createViewport`: the pinch of two fingers, and `bindFindable` | There are no fingers, and a window has no search of the browser. `CanvasView.reveal` shows the thing that has the focus. |
| `createViewport`: the middle button over a thing that has a behavior | `ui` 0.0.27 stops that press at the first `on_input`. The user can hold Space. |
| `resizeCursors`, and the cursor while a view moves | `ui` 0.0.27 has no cursor for a node. |
| `snap` with `guides`, and `onDraftChange`, of `createMove` and `createResize` | The application calls `Move.snap` or `Resize.snap` after each `Pull`, and draws the lines from the same state. |
| `step` of `createReorder` and `createTransfer` (to measure before and after a change) | The application knows the layout, and `ui` animates the change of a place. |
| The English messages (`moveMessage`, `reorderMessage` and the others) | A text is a parameter. The notes have the data for it. |
| `move()`, `moveTo()`, `update()` and `remove()` from code | The value is of the application. The pure functions make the new one: `arranged`, `transferred`, `tree_moved` with `tree_fit`, `MoveRules.place`, `resized`, `SpansRule.changed`. |

## Differences

- A drag of a box, or a new range, near a limit: the grid of the original can take a box out of its bounds, change its ratio, or make a range that is too short or past the end of its track. Here it cannot.
- A move of a box does not put its size on the grid.
- An axis without a movement does not go to the grid, so that an axis that is locked does not move.
- In `transfer.blood` and `tree_sort.blood`, the arrows with Control, Command or Option do nothing while an entry is in the hand.
- `Move` has a locked axis, which the original does with `snap`.
- Shift and the wheel move a canvas to the side, as a browser does before the event.
- While the hand has the view of a canvas, the wheel and the keys do not change it.
