# Popups, focus, motion, shortcuts and preferences

The paths start at `packages/core/src/foundation`. A row without a file of `behave` gives the reason.

## platform

| Original | behave |
|---|---|
| `platform/position.ts` | `position.blood`: `place_beside`, `Place.arrow`, `Place.grows_from`, `in_view`. The application places again in each view, thus there is no position to watch |
| `platform/sides.ts` | `position.blood`: `PlaceSide`, `PlaceAlign` |
| `platform/layers.ts`, `platform/bind-layer.ts` | `layers.blood` |
| `platform/anchoring.ts` | None. It is the CSS anchor positioning of the browser. `place_beside` calculates each place |
| `platform/announce.ts` | None. `ui` has `Window.a11y_announce(text, polite)`, for the two priorities. It is output, thus the application calls it |
| `platform/button.ts` | None. A node of `ui` with `on_click` is a button for the keyboard and for the screen reader. For a disclosure, `on_disclosure` |
| `platform/field.ts` | `ShortcutsAt.typing` in `shortcuts.blood`. The application knows which nodes are fields |
| `platform/keyboard.ts`, `platform/viewport.ts` | None. They measure the keyboard on the screen of a phone. The space that is free is a parameter of `place_beside` and of `SheetBox.new` |
| `platform/moves.ts`, `platform/layout.ts` | None. They find when and where the DOM moved. `ui` gives the rectangle of a node after each layout |
| `platform/scrollbar.ts` | None. A scrollbar of `ui` is part of the window, not of the system, and a press on it is a press in its layer |
| `platform/connected.ts`, `platform/env.ts`, `platform/platform.ts`, `platform/style.ts`, `platform/index.ts` | None. Life of the DOM, detection of the browser, shadow roots, style sheets and lists of exports |

## popups

| Original | behave |
|---|---|
| `popups/create-popup.ts`, `popups/popup.ts`, `popups/popup-steps.ts` | `popup.blood`: `Popup.hear`. There is no promise and no cancel of a change: the application changes the state, or does not |
| `popups/popup-behavior.ts`, `popups/popup-presets.ts`, `popups/popup-hover-presets.ts` | `popup.blood`: `PopupKind.rules`, `PopupKind.layer` |
| `popups/popup-features.ts` | Placement: `position.blood`. Press, hover, focus and the warm group: `popup.blood`. One `Popup` for many controls gives the change from one to the other |
| `popups/hover.ts` | `popup.blood`: `PopupRules.hover_ms`, `close_ms`, `on_popup`, `on_popup_body` |
| `popups/bridge.ts` | `safe_area.blood`: `bridged`, `bridge_gap`. `popup.blood`: `popup_bridge` |
| `popups/safe-area.ts` | `safe_area.blood`: `SafeArea` |
| `popups/dismissal.ts` | `popup.blood`: `PopupRules.closable`, `PopupWhy.dismisses`, `PopupDone.Refused`. `layers.blood`: `Layers.hear` |
| `popups/modal.ts` | `layers.blood`: `LayerModal`, `on_layer`. An overlay of `ui` that blocks already stops the scroll, the keys and the focus of the page below |
| `popups/popup-payload.ts` | `Popup.from`. The application gets the data of the control with this name |
| `popups/popup-modality.ts` | `Popup.by` |
| `popups/presentation.ts` | `sheet.blood`: `SheetWhen` |
| `popups/sheet.ts`, `popups/sheet-pointer.ts`, `popups/sheet-presentation.ts` | `sheet.blood`: `Sheet`, `SheetBox`, `on_sheet` |
| `popups/sheet-axis.ts` | `sheet.blood`: `SheetBox.area`, `on_sheet` |
| `popups/sheet-effects.ts` | `sheet.blood`: `SheetBox.dim`, `SheetBox.expand`. The application draws the page behind the sheet with these numbers |
| `popups/sheet-layers.ts` | `layers.blood`, and `sheet.blood`: `SheetBox.page_in_use` |
| `popups/sheet-driver.ts`, `popups/sheet-scroll-snap.ts` | None. A sheet that is a native scroll of the browser. `behave` has one way to move a sheet |
| `popups/frame-guards.ts` | None. There are no iframes |
| `popups/modal-attribute.ts`, `popups/popup-slots.ts`, `popups/popup-elements.ts`, `popups/index.ts` | None. Attributes, parts and exports of the DOM adapters |
| `popups/theme-color.ts` | None. It is the bar of Safari |

## focus

| Original | behave |
|---|---|
| `focus/focus-recovery.ts` | `focus_return.blood`: `focus_after_loss`. For a layer that closes: `FocusReturn` |
| `focus/keep-focus.ts` | None. `ui` keeps the focus with the name of the node, thus a node that moves or that `ui` draws again keeps it |
| `focus/move-wait.ts` | None. The node of a list keeps the focus and its state has the item, thus an item without a node is not a problem |
| `focus/press-keeps-focus.ts` | None. In `ui` a press always moves the focus to the node. The application gives it back with `cmds.focus` |
| `focus/roving-scope.ts`, `focus/index.ts` | None. They join parts of different DOM components |

`focus/tabbable.ts`, `focus/spatial.ts`, `focus/roving-focus.ts`, `focus/grid-focus.ts` and `focus/collection.ts` are not in this part.

## motion

| Original | behave |
|---|---|
| `motion/velocity.ts`, `motion/rubber-band.ts` | `velocity.blood`: `Velocity`, `band`, `band_pull`, `band_slope` |
| `motion/projection.ts` | `velocity.blood`: `thrown`. `snap.blood`: `snap_to` |
| `motion/snap-points.ts` | `snap.blood`: `SnapPoint`, `snap_stops`, `snap_find`, `snap_near` |
| `motion/sector.ts` | `sector.blood`: `sector_of` |
| `motion/machine.ts`, `motion/handoff.ts`, `motion/content-scroll.ts` | `sheet.blood`: `Sheet.hear`, `SheetScroll`, `SheetDone.scroll` and `fling` |
| `motion/physics.ts` | `sheet.blood`: `SheetFeel`, `SHEET_CALM` |
| `motion/curves.ts` | `sheet.blood`: `SheetBox.dim`, `SheetBox.expand` |
| `motion/presence.ts` | `presence.blood` |
| `motion/panel.ts` | `presence.blood` and `disclosure.blood`. The search of the browser in a closed panel has no counterpart |
| `motion/spring.ts` | None. The package `motion` has the springs, and `sheet.blood` uses them |
| `motion/wheel-rest.ts` | None. It corrects the `scrollend` event of Safari |
| `motion/gesture.ts`, `motion/index.ts` | None. Lists of exports |

## disclosure, gauge, shortcuts, preferences and storage

| Original | behave |
|---|---|
| `disclosure/disclosure.ts` | `disclosure.blood`: `on_disclosure`, with `presence.blood` for its panel |
| `gauge/gauge.ts` | `gauge.blood` |
| `shortcuts/shortcuts.ts`, `shortcuts/create-shortcuts.ts` | `shortcuts.blood`: `Shortcuts`, `on_shortcuts`, `shortcut_clashes`. `ui` does not say that a key repeats, thus only an application that knows it can set `ShortcutPress.repeat` |
| `shortcuts/shortcut-order.ts` | `layers.blood`: `Layers.key_order`. `shortcuts.blood`: `ShortcutsAt`, `ShortcutInFields` |
| `shortcuts/shortcut-slot.ts` | `shortcuts.blood`: `shortcut_text`, `Shortcuts.hints`. `ui` has no `aria-keyshortcuts` |
| `preferences/color-scheme.ts` | `color_scheme.blood`: `ColorScheme`. The preference of the system is a parameter |
| `preferences/preference.ts` | `color_scheme.blood`: `saved_choice` |
| `preferences/pointer-kind.ts` | None. `ui` does not report the kind of the pointer. Where it is important, `touch` is a parameter: `SheetWhen.now` |
| `storage/storage.ts` | None. It is input and output. `saved_choice` examines the value that the application read |
| The `index.ts` of these five | None. Lists of exports |

## Limits

- A press out of a window without `LayerModal.Pointer` or `LayerModal.Window` can land on a control of the page. The layer does not hear it, thus the application closes the window when it hears the message of the page.
- After Tab closes a window, the focus goes to its control and not to the control after it: `ui` has no command for the next control.
- A layer cannot keep the focus in and also let the pointer use the page: in `ui`, the same overlay does the two things.
- A shortcut with a symbol, as `?`, uses the keys of a keyboard of the USA when the system gives the key without Shift.
