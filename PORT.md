# Port of UI SDK

Where each part of [Vercel UI SDK](https://github.com/vercel-labs/ui) (`packages/core`, commit `15e4f4b`) is in `behave`, or why it has no counterpart.

## Port of the lists

Paths are from `packages/core/src/foundation` of the original. "No counterpart" gives the reason.

An entry has no key of its own here: its identity is its place in the `[Entry]` of the application. When the list changes, the application gives the new place of each old entry to `relist`. A value from another run of the application, or from a server, goes through that same map.

All the states of the lists that have the place of an entry or of a cell have `relist`, except these:

| State | Reason |
| --- | --- |
| `Virtual` | `Virtual.fill` gets the identity of each line, and the heights and the last jump go with it. |
| `Typeahead` | It keeps only letters. The place where it starts is a parameter. |
| `AsyncOptions`, `LoadMore`, `ListCount`, `Stick` | They keep numbers of pages, texts and distances, and no place. |
| `Sort` | The row in the hand has the point where it was, thus a new place is not sufficient. Call `Sort.give_up` before the list changes. `Arrange`, `Transfer` and `TreeSort` have ids of the application, and `follow`. |

The original keeps one element for each item, thus it can give the focus to an item. In `ui` each node with a click is one more stop of `Tab`. For this reason a list is one node: it gets the pointer and the keys, and a function of the application says which entry is at a place of it. The entries draw the highlight.

### focus

| Original | behave |
| --- | --- |
| `focus/collection.ts`: `stepFor`, `radioStep`, `moveIndex` | `roving.blood`: `roving_key`, `roving_step`, `RovingRule`. |
| `focus/collection.ts`: `rovingStop` | `roving.blood`: `Roving.stop`. |
| `focus/collection.ts`: `scrollToShow` | `virtual.blood`: `VirtualEvent.Jump` with `VirtualAlign.Near`. The space of a head is `VirtualRule.head`. |
| `focus/collection.ts`: `fieldKeepsKey` | No counterpart: a text field of `ui` has the focus and its keys, and the group does not get them. |
| `focus/collection.ts`: `orientationOf`, `inOrder`, `Direction` | No counterpart: the first reads an attribute. The value of a selection is in the order of the presses, and the application sorts it by place. The component that moves a panel knows its direction from two places. |
| `focus/roving-focus.ts` | `roving.blood`: `Roving`, `on_roving`. `remember`, `preferred` and `disabled` are in the rule, in a parameter and in `Entry.off`. |
| `focus/roving-focus.ts`: items that join, leave or come later, `claims`, `reveal`, `createClaim`, `rovingStopOf`, `stopFor` | No counterpart: the focus is on the group, thus an entry can come or go and the keys still work. `Roving.relist` follows an entry that has another place. |
| `focus/roving-scope.ts` | No counterpart: it joins the parts of two components in one group. Here the application gives one list of entries. |
| `focus/move-wait.ts` | No counterpart: it waits for an element that is not in the page yet. The active entry does not need to be drawn. |
| `focus/grid-focus.ts` | `grid_nav.blood`: `GridNav`, `grid_step`, `grid_key`, `on_grid`. |
| `focus/grid-focus.ts`: Page Up and Page Down to a row that is off | `grid_step` goes to the nearest row that is on. The original goes to the row next to the page, also when that row is off, and then the focus does not move. |
| `focus/spatial.ts` | `spatial.blood`: `nearest`, `spatial_key`, `on_spatial`, `area_at`. |
| `focus/index.ts`, `selection/index.ts`, `lists/index.ts`, `text/index.ts` | No counterpart: they only export the other files. |
| `focus/tabbable.ts`, `focus/press-keeps-focus.ts`, `focus/keep-focus.ts`, `focus/focus-recovery.ts` | Not in this part: they are with the popups. |

### selection

| Original | behave |
| --- | --- |
| `selection/listbox-range.ts` | `selection.blood`: the private parts of `Selection.hear`. |
| `selection/selection-model.ts` | `selection.blood`: `Selection`, `SelectionEvent`, `SelectionRule`. |
| `selection/selection-model.ts`: a change that the owner refuses | A refused value ends the range, because the state sees a value that is not its own. The original keeps the last anchor. |
| `selection/cell-range.ts` | `cell_range.blood`: `CellPick`, `CellRange`, `CellBounds`, `cell_pick_key`, `on_cells`, `cells_to_text`, `text_to_cells`. |
| `selection/cell-range.ts`: scroll while the pointer paints | The application scrolls, and sends `Paint` again with the cell that is now below the pointer. |
| `selection/cell-range.ts`: `cellRangeMessage`, `byCellRange` | No counterpart: the words belong to the application, which has the bounds. The second one selects which elements draw again. |
| `selection/cell-range.ts`: Escape during a drag | Escape also ends the drag. In the original the next movement paints the range again. |
| `selection/lasso.ts` | `lasso.blood`: `Lasso`, `on_lasso`. |
| `selection/lasso.ts`: message and `style` | No counterpart: the words and the rectangle belong to the application. |
| `selection/indicator.ts` | No counterpart: it measures the selected element and moves a line to it with CSS. In a view, `v.spring` with the place of the selected entry does it. |

### text

| Original | behave |
| --- | --- |
| `text/typeahead.ts`: `createTypeahead` | `typeahead.blood`: `Typeahead`. The time is a parameter, thus there is no timer. |
| `text/typeahead.ts`: `isTypeaheadKey` | No counterpart: `ui` gives letters as text and shortcuts as keys. |
| `text/typeahead.ts`: `labelOf`, `textOf` | No counterpart: `Entry.text` is the text. |
| `text/typeahead.ts`: `normalize` | `text_match.blood`: `fold_text`. |
| `text/match.ts` | `text_match.blood`: `match_ranges`, `match_pieces`, `MatchMode`. The ranges are in bytes. |
| `text/match.ts`: `setMatchLocale`, languages | No counterpart: Blood has no table of collation. All languages use the rules of English, thus a Swedish `ä` is an `a`, and a Turkish `ı` is not an `i`. |
| `text/match.ts`: letters | The accents come from the Unicode table of Blood. The case is a table of Latin, Greek, Cyrillic and Armenian. The capital letters of the phonetic and African blocks (`U+0181` to `U+024F` without an accent) keep their case. |
| `text/fuzzy.ts` | `text_match.blood`: `fuzzy_score`, and `match_entries` with `MatchMode.Fuzzy`. |
| `text/text-match.ts` | No counterpart: it only exports `match.ts` and `fuzzy.ts`. |
| The other files of `text/` | Not in this part: they are with the data models. |

### lists

| Original | behave |
| --- | --- |
| `lists/listbox-engine.ts`: highlight, steps, search, end of the list | `list_nav.blood`: `ListNav`, `ListRule`, `ListEvent`, `ListDone`. |
| `lists/listbox-engine.ts`: items that mount, labels that it remembers, `ListData`, pinned items, warnings | No counterpart: the application has the entries as data. A control that selects all is not an entry: see `selection_all`. |
| `lists/listbox-engine.ts`: separators, `capData` | The application draws a line where two entries of `shown` have different groups, and cuts `shown` at its maximum. |
| `lists/listbox-engine.ts`: `revealInList`, `revealInWindow` | `ListDone.show` is the entry to put in view, and `VirtualEvent.Jump` does it. |
| `lists/listbox.ts`: filter and ranking, with groups | `text_match.blood`: `match_entries`, `ranked`, `MatchMore`, and `MatchFold` for a long list. |
| `lists/listbox.ts`: `filterAttribute` | No counterpart: it reads an attribute of a custom element. |
| `lists/listbox-behavior.ts` | `list_nav.blood`: `on_list`, `on_list_field`. `ListNav.top` is its `move("first")`, and `ListNav.keep` takes the highlight from an entry that is gone. |
| `lists/listbox-keyboard.ts` | `list_nav.blood`: `list_key`. Page Up and Page Down go 10 entries. |
| `lists/listbox-keyboard.ts`: `listKeyDown` | No counterpart: it is for the focus of a touch screen reader in an option. |
| `lists/listbox-keys.ts`, `lists/listbox-listing.ts` | No counterpart: the first makes ids of elements, and the second selects which elements draw again. |
| `lists/listbox-value.ts`: `toggled`, `without`, `isSelected` | `selection.blood`: `SelectionEvent.Toggle`. The application asks its own value. |
| `lists/listbox-value.ts`: `formatLabels` | `selection.blood`: `selection_text`. The words between the entries are a parameter. |
| `lists/listbox-value.ts`: restore of a form, values that are objects, labels learned from elements | No counterpart: there are no forms of a page, and the value is a list of places. |
| `lists/listbox-select-all.ts` | `selection.blood`: `selection_all` for what it shows, and `SelectionEvent.All` for what it does. With the entries of one group as `order`, it is the control of that group. |
| `lists/listbox-search.ts`: `announceResults`, `describeList` | `list_count.blood`: `ListCount`. The words belong to the application. |
| `lists/listbox-search.ts`: `createLoadMore` | `async_options.blood`: `LoadMore`, with `ListDone.last` and `Virtual.near_end`. |
| `lists/listbox-search.ts`: `itemTextPart` | `text_match.blood`: `match_pieces`. |
| `lists/listbox-search.ts`: `opensIntoList` | No counterpart: it is for VoiceOver on iOS. |
| `lists/listbox-parts.ts`, `lists/item-icon.ts`, `lists/field-name.ts` | No counterpart: parts, attributes, hidden inputs and names of elements. `describe_entry` says an entry to a screen reader. |
| `lists/listbox-control.ts`, `lists/listbox-popup.ts`, `lists/autocomplete-core.ts` | No counterpart here: they join the engine with a popup, a form and a field. The select, the combobox and the command menu do that with `ListNav`. |
| `lists/composition.ts` | No counterpart: a text field of `ui` keeps the text of an input method apart, and its value changes only when the text is complete. |
| `lists/virtualizer.ts` | `virtual.blood`: `Virtual`, `VirtualRule`, `VirtualEvent`. `scroll.blood` stays for lines of known heights. |
| `lists/virtualizer.ts`: smooth jump, box that grows some frames later, observers | No counterpart: the scroll is a number of the application, thus it is always the correct one. A motion is `v.spring` on it. |
| `lists/virtualizer.ts`: `keep` | No counterpart: the focus is on the list, and not on a line that can go out. |
| `lists/virtualizer.ts`: `onEnd` | `Virtual.near_end` with `LoadMore`. |
| `lists/findable-rows.ts` | No counterpart: it gives hidden lines to the search of a browser. |
| `lists/stick-to-bottom.ts` | `stick.blood`: `Stick`. The lines that stay still when others come above them are the `hold` of `Virtual.fill`. |
| `lists/stick-to-bottom.ts`: who made a scroll | No counterpart: only the user sends `StickEvent.Scroll`. |
| `lists/stick-to-bottom.ts`: `prepend` and then a scroll before the content comes | The distance is the one after that scroll. In the original it is the one before, thus a log that follows again stops short of its end. |
| `lists/tree-collection.ts` | `tree_data.blood`: `TreeData`, `tree_from_paths`. Two nodes that are each the parent of the other go to the top. |
| `lists/tree-collection.ts`: `treeDataNodes`, `visibleTreeRows` | `TreeData.of` and `TreeData.visible` with `TreeData.level`. |
| `lists/tree-checked.ts` | `tree_data.blood`: `TreeCheck`, `TreeMark`, `TreeData.marks`, `TreeData.check`. |
| `lists/async-options.ts` | `async_options.blood`: `AsyncOptions`, `AsyncRule`. The application makes the request and keeps the error. |
| `lists/async-options.ts`: next page after a new query that was cancelled | It asks for the first page of the new query. The original asks for the second one, and puts it after the entries of the old query. |
| `lists/inline-edit.ts` | `inline_edit.blood`: `InlineEdit`, `inline_start`, `on_inline`, `on_inline_field`. |
| `lists/scroll-picker.ts` | `scroll_picker.blood`: `ScrollPicker`, `picker_position`, `picker_nearest`, `on_scroll_picker`. The application gives the centers, and draws each option at its distance from `ScrollPicker.glide`. |
| `lists/scroll-picker.ts`: snap of CSS, touch, transforms, observers | No counterpart: the application has the places of the options. |

## Popups, focus, motion, shortcuts and preferences

The paths start at `packages/core/src/foundation`. A row without a file of `behave` gives the reason.

### platform

| Original | behave |
|---|---|
| `platform/position.ts` | `position.blood`: `place_beside`, `Place.arrow`, `Place.grows_from`, `in_view`. `ui` tells where a node is only in an event of the node, thus nothing watches a position. `Floating.follow` gets the place of the control when the page scrolls or the layout changes, and a movement of the pointer on the control tells it too. When a scroll hides the control in a part of the window, send `Close(.AnchorGone)` |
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

### popups

| Original | behave |
|---|---|
| `popups/create-popup.ts`, `popups/popup.ts`, `popups/popup-steps.ts` | `popup.blood`: `Popup.hear`. There is no promise and no cancel of a change: the application changes the state, or does not |
| `popups/popup-behavior.ts`, `popups/popup-presets.ts`, `popups/popup-hover-presets.ts` | `popup.blood`: `PopupKind.rules`, `PopupKind.layer`. `selectPreset` is `List`, and `comboboxPreset` is `FieldList` |
| `popups/popup-features.ts` | Placement: `position.blood`. Press, hover, focus and the warm group: `popup.blood`. One `Popup` for many controls gives the change from one to the other |
| `popups/popup-features.ts`: `focusOpening`, which opens only for a focus of the keyboard | `PopupEvent.Focus` has `by_key`, and `Floating` compares the layers before and after the focus. `ui` does not say what moved the focus: see the limits |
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

### focus

| Original | behave |
|---|---|
| `focus/focus-recovery.ts` | `focus_return.blood`: `focus_after_loss`. For a layer that closes: `FocusReturn` |
| `focus/keep-focus.ts` | None. `ui` keeps the focus with the name of the node, thus a node that moves or that `ui` draws again keeps it |
| `focus/move-wait.ts` | None. The node of a list keeps the focus and its state has the item, thus an item without a node is not a problem |
| `focus/press-keeps-focus.ts` | None. In `ui` a press always moves the focus to the node. The application gives it back with `cmds.focus` |
| `focus/roving-scope.ts`, `focus/index.ts` | None. They join parts of different DOM components |

`focus/tabbable.ts`, `focus/spatial.ts`, `focus/roving-focus.ts`, `focus/grid-focus.ts` and `focus/collection.ts` are not in this part.

### motion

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

### disclosure, gauge, shortcuts, preferences and storage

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

### Limits

- A press out of a window without `LayerModal.Pointer` or `LayerModal.Window` can land on a control of the page. The layer does not hear it, thus the application closes the window when it hears the message of the page.
- After Tab closes a window, the focus goes to its control and not to the control after it: `ui` has no command for the next control.
- Each node of `ui` that hears the pointer is a stop of `Tab`, and it cannot be taken out. A window with a shade has one more stop, the shade. A drawer has the shade and the panel. A window without a shade has its panel.
- `ui` does not say if the keyboard or the application moved the focus. A tooltip does not open when a window that opened from its control gives the focus back, or when a window takes the focus from a control with a tooltip. In the other cases, write the name of the control in `Popup.returns` before you move the focus to it.
- `ui` tells no node about a press before it moves the focus. A press on a control that no movement and no wheel put below the pointer opens the tooltip until the release.
- After a press out closes a window with a motion, its shade keeps the page until the end of the motion, and `ui` refuses the focus for a control of the page. Move the focus after the layer is gone.
- A layer cannot keep the focus in and also let the pointer use the page: in `ui`, the same overlay does the two things.
- A shortcut with a symbol, as `?`, uses the keys of a keyboard of the USA when the system gives the key without Shift.

## Port of the data models

Paths are from `packages/core/src` of the original. "No counterpart" gives the reason.

### foundation/number

| Original | behave |
| --- | --- |
| `number.ts`, `index.ts` | No counterpart: they only export the other files. |
| `steps.ts` | `number.blood`: `NumberRange`, `NumberMove`, `NumberScrub`, `decimals_of`, `round_to`, `wrap_number`. The snap points are parameters and not a part of the range, so that the range is `Copy`. Different: without a step, an arrow goes a hundredth of the range and a large step a tenth. The original goes 1. |
| `steps.ts`: `roundTo` | `round_to` rounds the decimal digits that a person reads, thus 1.005 gives 1.01. `toFixed` rounds the binary value and gives 1.00. |
| `scale.ts` | `number.blood`: `fraction_of`, `value_at`, `NumberScale`. A scale of the application has no variant: give `fraction_of` the three numbers after its function, with `.Linear`. |
| `keys.ts` | `number.blood`: `number_key`. It answers nothing with Ctrl or Command, a check that the original leaves to each caller. A key of an input method does not come as a key in `ui`. |
| `format.ts` | `number_text.blood`: `NumberStyle`, `format_number`, `number_parts`, `format_number_range`, `NumberStyle.for_step`. There is no `Intl`: `Locale` has the marks, and the style has the text of the unit. |
| `format.ts`: format function, compact and scientific notation, names of units and currencies, words for a number | No counterpart: they need the data of `Intl`. The application formats these. |
| `format.ts`: `numberFormatter` and its cache | No counterpart: there is no formatter object to make. |
| `parse.ts`: `parseNumber`, `isPartialNumber` | `number_text.blood`: `parse_number`, `is_partial_number`. |
| `parse.ts`: `parseRange` | No counterpart: it reads the text that a range sends in an HTML form. |

### foundation/date

| Original | behave |
| --- | --- |
| `date.ts`, `index.ts` | No counterpart: they only export the other files. |
| `plain-date.ts` | `date.blood`: `Date`, `days_in_month`, `month_grid`, `parse_iso_date`. A date is a struct and not a text, thus a bad date is not possible after `Date.of`. |
| `plain-date.ts`: `toISODate` of a `Date` or of `Temporal` | No counterpart: these types are of JavaScript. `Date.at_unix` makes a date from an instant. |
| `week.ts` | `locale.blood`: `Locale.week_start`. The table of regions has no counterpart: each `Locale` says its day. |
| `format.ts` | `date_text.blood`: `format_date`, `format_date_range`, `weekday_names`, `date_tokens`. `Locale` has the names of the months and the patterns, with the letters of CLDR. |
| `format.ts`: `todayDate` | `Date.at_unix` with the minutes after UTC. There is no clock and no table of time zones in a state. |
| `format.ts`: calendars that are not Gregorian, `dateFormatter` | No counterpart: they need the data of `Intl`. |
| `parse.ts` | `date_text.blood`: `parse_date`, `date_order`; `Locale.placeholder` for the hint. |
| `parse.ts`: eras, Buddhist years, months with a space in their name, scripts without spaces, languages with two numeric orders | No counterpart: no `Locale` of the package needs them. |
| Time of the day (`components/date-input/date-input-model.ts`: `parseTime`, `dayPeriodsOf`, `hourCycleOf`) | `date.blood`: `DayTime`, `DateTime`; `date_text.blood`: `format_time`, `parse_time`; `Locale.half_days`, `am`, `pm`. |

### foundation/color

| Original | behave |
| --- | --- |
| `color.ts`, `index.ts` | No counterpart: they only export the other files. |
| `convert.ts` | `color_model.blood`: `Color`, `ColorSpace`, `Color.to`. `Color.paint` and `Color.of_paint` are new: `ui` draws in linear sRGB. The transfer function of sRGB is the one of the package `color`. |
| `parse.ts` | `color_text.blood`: `parse_color`. The hex form comes from the package `color`. Its functions for `rgb()` and `oklch()` are not used, because they answer bytes of sRGB and lose the space and the missing channels. |
| `names.ts` | `color.lookup_named` of the package `color`. |
| `format.ts` | `color_text.blood`: `format_color`, `Color.hex`. |
| `gamut.ts` | `color_mix.blood`: `ColorGamut`, `Color.is_in`, `Color.fit`. |
| `mix.ts` | `color_mix.blood`: `mix_colors`, `HueWay`. |
| `compare.ts` | `color_mix.blood`: `color_distance`, `color_contrast`. |

### foundation/text and foundation/kernel

| Original | behave |
| --- | --- |
| `text/caret.ts`: `textDiff`, `replace`, `textBefore` | `text_edit.blood`: `text_diff`, `replace_text`, `text_before`. |
| `text/caret.ts`: mirror of the field, value ranges, `insertText`, events of composition | No counterpart: `ui.TextField` has the caret, the undo and the composition, and `ui.FieldChange` says each edit. |
| `text/text-editor.ts` | `TextRange` in `text_edit.blood`. The adapter has no counterpart: there is one text field, and it is of `ui`. |
| `text/input-history.ts` | `text_edit.blood`: `InputHistory`, `history_key`, `is_at_text_edge`. |
| `text/input-history.ts`: first and last row of a line that wraps | No counterpart: only the layout knows the rows. A control with many lines must add this check to `is_at_text_edge`. |
| `text/locale.ts` | `locale.blood`: `locale_of` reads the tag of a system. The language of a page has no counterpart. |
| `text/labels.ts`, `text/accessible-name.ts`, `text/apart.ts`, `text/name-check.ts`, `text/name-check-stub.ts` | No counterpart: they read names from the elements of a page. In `ui` the name is a parameter that each control must have. |
| Digits of other scripts and wide forms (in `number/parse.ts`, `date/parse.ts` and the OTP model) | `plain_text.blood`: `plain_digits`, `narrow_text`. |
| `kernel/undo-stack.ts` | `undo.blood`: `Undo`. |
| `kernel/draft.ts` | `draft.blood`: `Draft`. As in the original, after the wait of one second an earlier value that the application takes late can show for a moment over a newer one. |

### foundation/forms

| Original | behave |
| --- | --- |
| `form.ts`: order of the first invalid control, reset, component validity | `form.blood`: `Form`, `FormCheck`, `FormProblem`. `Form.sending` stops a second send before the answer. |
| `components/field/field.ts`, `field-attrs.ts`, `field-control.ts`: when an error shows | `form.blood`: `Form.shown`. Nothing shows before a try to send, and a refusal of the server shows at once. |
| Dirty and touched | `form.blood`: `FormCheck.dirty`, `is_form_dirty`, `Form.is_touched`. The original leaves them to the library of the form. The application compares the values, because they are its values. |
| `form.ts`: hidden inputs, fieldsets, labels, `submitImplicitly`, messages of the browser, text before the hydration | No counterpart: they are of the DOM. `check_key` keeps the rule that Enter on a box sends its form. |
| `form-internals.ts` | No counterpart: `ElementInternals` of a custom element. |
| `field-root.ts` | No counterpart: it finds the field around an element. A field has a name here. |
| `control.ts` | No counterpart: it finds the control of a label in the page, and presses it. |
| `value.ts` | No counterpart: it hears the writes to the value of an element. The value is of the application. |
| `text-field.ts` | `caret_after_refusal` in `text_edit.blood`. The other parts are `ui.TextField` and the state of the application. |
| `toggle-control.ts` | `form.blood`: `Checked`, `check_key`. The value, the reset and the read only state are of the application. |
| `files.ts` | `files.blood`: `FileRules`, `FileChoice`, `accept_list`, `format_file_size`. Without `multiple`, `most` is 1. |
| `files.ts`: `relativePath`, `setRelativePath` | No counterpart: they keep the path of a browser file. A desktop application has the path. |
| `input-hints.ts` | No counterpart: `ui.FieldSpec` has no type of keyboard, automatic fill or correction. |
| `index.ts` | No counterpart: it only exports the other files. |

### foundation/image

| Original | behave |
| --- | --- |
| `crop.ts`: size, turn, mirrors and name | `crop.blood`: `Crop.size`, `Crop.map`, `crop_name`. |
| `crop.ts`: load, draw and encode, the circle | No counterpart: it is work with pixels, and the state has no input or output. The application draws with `CropMap`, and a circle is the ellipse of the result. |
| `image.ts`, `index.ts` | No counterpart: they only export the other files. |

### Models of components

| Original | behave |
| --- | --- |
| `components/calendar/calendar-model.ts` | `calendar_model.blood`: `DateMatch`, `DateSpan`, `DateRangeRules`, `DateRangePick`, `calendar_key`, `month_to_show`, `CalendarGrid`, `months_span`, `toggle_date`. |
| `calendar-model.ts`: `normalizeValue`, `selectedDates`, `isISOMonth` | No counterpart: the types do not permit a value with a wrong form. A month is the date of its first day. |
| `components/date-input/date-input-model.ts` | `date_segments.blood`: `SegmentShape`, `DateValue`, `DateFields`, `DateSegment`, `DateSegments.parts`. |
| `components/date-input/date-input-api.ts`: text, Backspace, paste, focus from part to part | `date_segments.blood`: `DateSegments.hear`, `date_segment_key`. Different: a person can write each day up to 31 over an old date. The day waits, and the value stays, until the month, the year or the date is complete. The original changes the day at once to the month of the old date, thus `31/12/2026` over `15/11/2026` gives a different date. |
| `date-input-api.ts`: `problemOf` | `DateValue.problem` and `DateSegments.is_partial`. The days that nobody can select are `is_date_in`. |
| `components/otp-input/otp-input-model.ts` | `otp_model.blood`: `OtpPattern`, `otp_code`, `otp_insert`, `otp_erase`, `otp_focus`, `otp_press`, `otp_key`, `otp_slots`. |
| `otp-input-model.ts`: regular expression as a pattern | `OtpPattern.Only` with the characters. There are no regular expressions in the standard library. |
| `otp-input-model.ts`: `slotSelection` | No counterpart: it corrects the caret of a native input. Here `otp_key` and `otp_press` make each selection. |
| `otp-input-model.ts`: `patternAttribute`, `inputModeFor` | No counterpart: attributes of an HTML input. |
| `components/pagination/pagination-range.ts` | `pagination.blood`: `page_range`, `clamp_page`, `page_count`. |

## The part of the hand

Rows for `PORT.md`. The files of the original are in `packages/core/src/foundation`.

| Original | behave |
|---|---|
| `direct-manipulation/area.ts` | `pad.blood` (`area.blood` is another thing). Without a step, an arrow goes a hundredth of the axis. |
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

### Parts without a counterpart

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

### Differences

- A drag of a box, or a new range, near a limit: the grid of the original can take a box out of its bounds, change its ratio, or make a range that is too short or past the end of its track. Here it cannot.
- A move of a box does not put its size on the grid.
- An axis without a movement does not go to the grid, so that an axis that is locked does not move.
- In `transfer.blood` and `tree_sort.blood`, the arrows with Control, Command or Option do nothing while an entry is in the hand.
- `Move` has a locked axis, which the original does with `snap`.
- Shift and the wheel move a canvas to the side, as a browser does before the event.
- While the hand has the view of a canvas, the wheel and the keys do not change it.

## Port of the components that choose

Paths are from `packages/core/src/components` of the original, and the last table is from `packages/core/src/foundation`. "No counterpart" gives the reason.

These rules are for all the components:

- An entry is a place in the entries of the application, and the value belongs to the application. A component answers with the new value.
- The keys, the focus and the highlight are on one node. The options are not elements.
- Reads, writes and events of a controller have no counterpart: the application has the state, and sends the same events as the user.
- Attributes, ids, icons, labels, groups, separators, form fields, reset, autofill and hidden inputs have no counterpart. The application draws, and `ui` has no forms.
- The sheet of a phone and the focus of a screen reader in an option have no counterpart. For a phone, use `sheet.blood`.
- The arrows go over an entry that is off (`RovingRule.skip_off`). In some of the original lists they stop at it, and it cannot be selected.

### listbox

| Original | behave |
| --- | --- |
| `listbox/listbox-root.ts`, `listbox/listbox-root-api.ts` | `listbox.blood`: `Listbox`, `ListboxRule`, `ListboxEvent`. |
| `listbox/listbox-root-keyboard.ts` | `listbox.blood`: `on_listbox`, with `list_key` of `list_nav.blood`. |
| `listbox/listbox-root-parts.ts`, `listbox/listbox-root-generic.ts` | No counterpart: parts of the page and types of TypeScript. |

### select

| Original | behave |
| --- | --- |
| `select/select.ts`, `select/select-api.ts` | `select.blood`: `Select`, `SelectRule`, `SelectEvent`, `SelectDone`. |
| `select/select-keyboard.ts` | `select.blood`: `on_select`, `on_select_list`, `on_select_field`. |
| `select/select-parts.ts`: the list over the control, with the selected entry on the value | `select.blood`: `place_over`. |
| `select/select-parts.ts`: press, drag and release in one movement | `select.blood`: `SelectHand`, `SelectEvent.Drag`, `SelectEvent.Up`. |
| `select/select-parts.ts`: other parts | No counterpart: parts of the page. |
| `select/select-scroll-arrow.ts` | `select.blood`: `SelectArrow`. |
| `select/select.ts`: `virtualFocus` | No counterpart: the list is always one node. |
| `select/select-generic.ts` | No counterpart: types of TypeScript. |

### combobox

| Original | behave |
| --- | --- |
| `combobox/combobox.ts`, `combobox/combobox-api.ts` | `combobox.blood`: `Combobox`, `ComboboxRule`, `ComboboxEvent`, `ComboboxDone`, `ComboboxView`. |
| `combobox/combobox-api.ts`: creation of a value | `ComboboxCreate`, `ComboboxDone.create` and `ComboboxDone.custom`. The application adds the entry and selects it. |
| `combobox/combobox-keyboard.ts` | `combobox.blood`: `on_combobox_field`. |
| `combobox/combobox-chips.ts` | `combobox.blood`: `ComboboxChip`, `chips_that_fit`. The field keeps the focus, and the active chip is a part of the state. A chip is not a stop of `Tab`. |
| `combobox/combobox-parts.ts` | `on_combobox_list`, `on_combobox_button`. The other parts are drawings. |
| `combobox/combobox-parts.ts`: a press on the field that has the focus opens the list | The application sends `ComboboxEvent.Press`. In `ui` a node cannot hear a press and also let the text field have it. |
| `combobox/combobox-generic.ts` | No counterpart: types of TypeScript. |

### autocomplete

| Original | behave |
| --- | --- |
| `autocomplete/autocomplete.ts`, `autocomplete/autocomplete-api.ts` | `autocomplete.blood`: `Autocomplete`, `AutocompleteRule`, `AutocompleteEvent`, `AutocompleteDone`. |
| `autocomplete/autocomplete-api.ts`: text that an entry fills in | `AutocompleteText`, `autocomplete_edit`. |
| `autocomplete/autocomplete-api.ts`: the arrow down after a text from outside | It gives the highlight to the first entry. The original opens the list without a highlight. |
| `autocomplete/autocomplete-parts.ts` | `on_autocomplete_field`, `on_autocomplete_list`. |
| `autocomplete/autocomplete.ts`: a filter that is a function | The application filters, and gives `AutocompleteRule.filter` as nothing. This is also for the other components. |

### command

| Original | behave |
| --- | --- |
| `command/command.ts`, `command/command-api.ts` | `command.blood`: `Command`, `CommandRule`, `CommandEvent`, `CommandDone`, `CommandPage`. |
| `command/command-data.ts` | `command.blood`: `CommandData`. A command of a page inside another one also shows in a search. |
| `command/command-parts.ts` | `on_command_field`, `on_command_list`. |
| `command/command-api.ts`: a promise of a command | `CommandEvent.Waits` and `CommandEvent.Ended`. |
| `command/command-api.ts`: shortcuts of the commands | `shortcuts.blood` finds the command, and the application sends `CommandEvent.Run`. |
| `command/command.ts`: commands that are links | No counterpart: the application opens the link. |

### token-input

| Original | behave |
| --- | --- |
| `token-input/token-input-model.ts` | `token_text.blood`: `TokenText`, `Token`, `TokenPiece`, `read_tokens`, `token_step`. |
| `token-input/token-input-model.ts`: another written form | The application writes it with `TokenText.pieces`, and gives a `TokenText`. |
| `token-input/token-input.ts`, `token-input/token-input-api.ts` | `token_input.blood`: `TokenInput`, `TokenInputRule`, `TokenInputEvent`, `TokenInputDone`. |
| `token-input/token-input-api.ts`: a promise of a token | `TokenStatus.Pending`, `TokenInputEvent.Settle`, `TokenInputEvent.Fail`. |
| `token-input/token-input-editing.ts` | `token_input.blood`: the private parts of `TokenInput.hear`. The undo is `undo.blood`. |
| `token-input/token-input-editing.ts`: tokens in the HTML of the clipboard | The written form is the text of the clipboard. With `TokenInputRule.copies_label`, a paste gives text and not tokens. |
| `token-input/token-input-editing.ts`: drag of a selection to another place | No counterpart: `ui` does not say when the text of a node is dragged. |
| `token-input/token-input-view.ts` | No counterpart: it writes the DOM and reads its selection. The application draws `TokenText.pieces`, and gives the place below the pointer and the place one line up or down. |
| `token-input/token-input-parts.ts` | `on_token_input`, `token_input_event`. The button of a token sends `TokenInputEvent.Remove`. |

### trigger-menu

| Original | behave |
| --- | --- |
| `trigger-menu/trigger-match.ts` | `trigger_match.blood`: `TriggerRule`, `TriggerMatch`, `TriggerDismissed`, `find_trigger`, `trigger_insertion`, `is_trigger_query`. |
| `trigger-menu/trigger-match.ts`: a pattern for the letters | `TriggerRule.others` has the signs. Letters, digits and accents are always permitted. |
| `trigger-menu/trigger-menu.ts`, `trigger-menu/trigger-menu-api.ts` | `trigger_menu.blood`: `TriggerMenu`, `TriggerMenuRule`, `TriggerList`, `TriggerItem`, `TriggerArgument`, `TriggerMenuDone`. |
| `trigger-menu/trigger-menu-api.ts`: loaders | `TriggerMenuDone.query` with `AsyncOptions`, `ListSource.status` and `TriggerMenuEvent.Refresh`. |
| `trigger-menu/trigger-menu-api.ts`: adapter of an editor | The text and the caret are parameters. `trigger_edit` and `TriggerWrite.put` are for a `ui.TextField`, and `token_input_event` joins it with a `TokenInput`. |
| `trigger-menu/trigger-menu-levels.ts` | `trigger_menu.blood`: `TriggerLevel`. |
| `trigger-menu/trigger-menu-levels.ts`: an edit of the application before an argument | The argument moves with the text. The original ends the match or replaces a wrong part of the text. |
| `trigger-menu/trigger-menu-levels.ts`: the caret moves in the query | The list searches the text before the caret, which is the part that an entry replaces. The original keeps the old query until the next letter. |
| `trigger-menu/trigger-menu-keyboard.ts` | `TriggerMenu.key`. Home and End close the list only when they move the caret out of the match. |
| `trigger-menu/trigger-menu-select.ts` | `TriggerPick`, `TriggerWrite`, `TriggerAfter`. An application that writes something else uses `TriggerPick.range`. |
| `trigger-menu/trigger-menu-select.ts`: a promise of `onSelect` | A token with `TokenStatus.Pending`. |
| `trigger-menu/trigger-menu-parts.ts` | `on_trigger_field`, `on_trigger_list`, `TriggerMenu.anchor`, `TriggerMenu.hint`. |
| `trigger-menu/trigger-menu-generic.ts` | No counterpart: types of TypeScript. |

### foundation

| Original | behave |
| --- | --- |
| `lists/listbox-control.ts`, `lists/listbox-popup.ts` | `list_search.blood`: `ListSource`, `ListAuto`, `ListStart`, and the parts that open the window and give the highlight. |
| `lists/listbox-control.ts`: form, name and restore of the value | No counterpart: `ui` has no forms of a page. |
| `lists/listbox-select-all.ts` | `ListSource.all_line`, with `selection_all` of `selection.blood`. |
| `lists/autocomplete-core.ts` | `autocomplete.blood`. The parts that the combobox also needs are in `list_search.blood`. |

## Menus, tabs, toolbars and trees

The paths start at `packages/core/src/components`. "None" gives the reason. These are the same for all of them, thus the table does not repeat them: elements, attributes, controllers, values without an owner, `cancel()`, the names of the elements, the actions for an agent, and the parts for an icon.

A composite is one node here, and its entries have no node with a click. Thus a function of the application says which entry is at a place.

### menu

| Original | behave |
| --- | --- |
| `menu/menu.ts`: options, data of a menu | `menu.blood`: `MenuItem`, `MenuKind`, `MenuRule`. The entries of all the levels are one list, and each one says its parent. A group, a separator, a label and the text of a shortcut are drawings of the application. |
| `menu/menu.ts`: `createMenuController`, payload, more than one trigger | `Menu.popup.from` is the control that opened it, `MenuEvent.Open` opens it from code, and `MenuButton` lets a press on another control take the open menu. |
| `menu/menu.ts`: shortcuts of the items while the menu is closed | None here. `shortcuts.blood` runs them. |
| `menu/menu.ts`: `presentation` | `MenuRule.sheet`. `sheet.blood` moves the sheet. |
| `menu/menu.ts`: `modal` | An open menu always takes the pointer, as `"pointer"`. The other two values are layers: see `layers.blood`. |
| `menu/menu-api.ts`: highlight, keys, search, submenus | `Menu.hear`, `menu_key`. The search also finds an entry that is off, because it can have the highlight. |
| `menu/menu-api.ts`: `hover`, `safeArea`, stationary pointer | `MenuEvent.Point`, `Menu.wakes_at`. The triangle to a submenu starts at the last place on the entry. In the original it starts at the first place out of it, thus one jump to another entry always waits 100 ms. |
| `menu/menu-api.ts`: `pointerPress` | `MenuEvent.Press`, `MenuEvent.Release`, `on_menu_button` |
| `menu/menu-api.ts`: `contextOpen` | `on_menu_area`, `MenuButton.context` |
| `menu/menu-api.ts`: Promise of an action, `pending`, `error` | None. The application sets `stays` and `off` while the work runs, and then sends `Close`. `Menu.turn` says if the menu closed and opened in that time. |
| `menu/menu-api.ts`: a submenu that refuses to close, or that its owner keeps open | None. A submenu has no owner of its own. `MenuRule.closable` is for the full menu. |
| `menu/menu-api.ts`: values of the check boxes and of the radio groups, also of groups without a name | None. The value is of the application, and `MenuDone.Used` says which entry changes. |
| `menu/menu-parts.ts`: long press on an area | None in the menu. `ui` does not report a touch. `hold.blood` can open it with `MenuEvent.Open`. |
| `menu/menu-parts.ts`: the key of the context menu | Shift with F10. `ui` has no name for the other key. |
| `menu/menu-parts.ts`: arrow, side and shift of the submenu | `Place.arrow`, `menu_beside` |
| `menu/menu-parts.ts`: item that is a link, trigger that is not a button, trigger that leaves the page | None. There are no links of a browser. When the control goes away, send `Close(.AnchorGone)`. |
| `menu/menu-generic.ts` | None. Types only. |

### menubar

| Original | behave |
| --- | --- |
| `menubar/menubar.ts` | `menubar.blood`: `Menubar`, `MenubarMenu`, `on_menubar`, `on_menubar_menu` |
| `menubar/menubar.ts`: `modal` | None. The open menu is above the bar, and it gives the pointer on a button to the bar. A screen reader does not see the bar while a menu is open. |
| `menubar/menubar.ts`: a menu that refuses to close | None. No menu refuses the next one. |

### navigation-menu

| Original | behave |
| --- | --- |
| `navigation-menu/navigation-menu.ts` | `navigation_menu.blood`: `NavMenu`, `NavItem`, `NavMenuRule` |
| `navigation-menu/navigation-menu-api.ts`: hover, delays, safe area, move along the line, close | `NavMenu.hear`, with `Popup` |
| `navigation-menu/navigation-menu-api.ts`: viewport and its size | None. The application draws the panel of `NavMenu.at`, and a spring on its size does the motion. |
| `navigation-menu/navigation-menu-api.ts`: press on a link, `closeOnSelect` | `NavMenuDone.Used`, `NavMenuDone.UsedLink`. The application closes the menu, or keeps it. |
| `navigation-menu/navigation-menu-api.ts`: a menu in a panel | A second `NavMenu`. The application closes the two. |
| `navigation-menu/navigation-menu-keyboard.ts` | `on_nav_menu`, `on_nav_panel`. `NavMenu.ahead` is `motionOf`. |
| `navigation-menu/navigation-menu-focus.ts` | The line is one stop of `Tab` and the panel is another one, just after it. In the original each item and each link is a stop, and `Tab` in the last link of a panel goes to the next item. |
| `navigation-menu/navigation-menu-focus.ts`: fields and check boxes in a panel | A field in the panel is a node with its own focus, thus its keys do not get to the panel. |
| `navigation-menu/navigation-menu-dom.ts` | None. It moves elements and hears the end of a click of the page. |
| `navigation-menu/navigation-menu-generic.ts` | None. Types only. |

### toolbar

| Original | behave |
| --- | --- |
| `toolbar/toolbar.ts` | `toolbar.blood`: `Toolbar`, `ToolbarItem`, `ToolbarRule`, `on_toolbar`. The toggles and the segments in it are more entries, and `ToolbarDone.Press` changes their value. |
| `toolbar/toolbar.ts`: groups | A group that is off sets `off` in each of its entries. |
| `toolbar/toolbar.ts`: `focusableWhenDisabled` of one item | `ToolbarRule.skip_off`, for all of them |
| `toolbar/toolbar.ts`: an item hidden by the page | The application does not give it. |
| `toolbar/toolbar-fields.ts` | `toolbar_field_key`, `on_toolbar_field`, `ToolbarDone.Field`. In `ui` a field is also a stop of `Tab` of its own, and the application knows its caret only after an edit. After an arrow or a click that moves only the caret, an arrow can leave the field too early or too late. |

### tabs, segmented-control and toggle

| Original | behave |
| --- | --- |
| `tabs/tabs.ts` | `tabs.blood`: `Tabs`, `TabsRule`, `on_tabs`. `tabs_first` is the tab without a value. |
| `tabs/tabs.ts`: a tab that leaves the page | `Tabs.relist`. As in the original, the first tab that is on takes its place. |
| `tabs/tabs.ts`: scroll to the selected tab | `TabsDone` says the tab, and `VirtualEvent.Jump` with `VirtualAlign.Near` does it. |
| `tabs/tabs.ts`: panels that stay, that go away, or that the browser searches | `presence.blood` for the motion. The state of a panel is of the application. |
| `tabs/tabs.ts`: direction | None. The application compares the old place with the new one. |
| `tabs/tabs-parts.ts` | None. The line below the selected tab is `v.spring` to its area. |
| `tabs/tabs-generic.ts` | None. Types only. |
| `segmented-control/segmented-control.ts` | `segments.blood`: `Segments`, `SegmentsRule`, `on_segments`. The value of a form is in `form.blood`. |
| `segmented-control/segmented-control-generic.ts` | None. Types only. |
| `toggle/toggle.ts` | `toggle.blood`: `on_toggle`, with `Checked` of `form.blood` |
| `toggle/toggle-group.ts` | `toggle.blood`: `ToggleGroup`, `ToggleRule`, `on_toggle_group` |

### stepper, timeline and pagination

| Original | behave |
| --- | --- |
| `stepper/stepper.ts` | `stepper.blood`: `Stepper`, `Step`, `StepperRule`, `on_stepper` |
| `stepper/stepper.ts`: focus when the panel leaves | `StepperDone.Value`: the application knows if the focus was in the panel. |
| `stepper/stepper-generic.ts` | None. Types only. |
| `timeline/timeline.ts` | `timeline.blood`: `TimelineEvent`, `TimelineRule`, `on_timeline`, with `Roving` as its state |
| `timeline/timeline.ts`: Page Down from a link in an event | None. The link has the focus, thus the timeline does not hear the key. |
| `timeline/timeline.ts`: `busy`, place of each event | `ui` has no word for them. The place goes in `said`. |
| `pagination/pagination.ts` | `pager.blood`: `page_go`, `page_step`, `on_page`, `on_page_step` |
| `pagination/pagination.ts`: links, the address that a link holds, focus after the page changes | None. There are no links of a browser. The focus stays because the name of a node is the number of its page. |
| `pagination/pagination-range.ts` | `pagination.blood` |

### tree

| Original | behave |
| --- | --- |
| `tree/tree.ts` | `tree.blood`: `Tree`, `TreeValue`, `TreeRule`, `TreeDone` |
| `tree/tree-api.ts`: keys, search, selection, check boxes, `reveal` | `Tree.hear`, `tree_key`, `Tree.reveal`, `tree_input` |
| `tree/tree-api.ts`: the press on a link in a label, `pending` | None. `TreeDone.used` is the action, and the application sets `off` while it runs. |
| `tree/tree-api.ts`: `loadChildren` | `TreeRule.loads`, `TreeDone.load`, `TreeDone.stop`, `TreeEvent.Loaded`. The application makes the request. |
| `tree/tree-api.ts`: a branch that opens because the one around it opened with Alt before its items were in the page | None. `TreeData` has all the entries. A branch that loads later opens with its own key. |
| `tree/tree-api.ts`: `announcement` | `Window.a11y_announce` of `ui`, with what `TreeDone` says |
| `tree/tree-api.ts`: item that is not drawn | It can have the focus, because the focus is on the tree. `TreeDone.show` puts it in view. |
| `tree/tree-api.ts`: animation of a group | `presence.blood` |
| `tree/tree-generic.ts` | None. Types only. |

## Popover, dialog, drawer, toast, accordion, scroll area, panes and carousel

The paths start at `packages/core/src/components`. A row without a file of `behave` gives the reason.

The popover, the hover card, the tooltip, the dialog and the drawer are one thing with different rules: a `Floating`, which has a `Popup`, a `Presence` and a layer in the `Layers` of the window. The application has one `Layers` for all of them, and makes the rules of each one again in each event and in each view, from the size of the window.

### Popover, hover card and tooltip

| Original | behave |
|---|---|
| `popover/popover.ts` | `popover.blood`: `popover_rules`, `on_hover`, `on_page_press`. `floating.blood`: `Floating`, `FloatingRules`, `float_window`. `popup.blood`: `on_popup` |
| `popover/popover.ts`: `presentation` as a sheet | `SheetWhen.now` says when. The application then uses a `Drawer` |
| `popover/popover.ts`: `modal`, `dismissible`, `closeDelay`, `disabled` | `FloatingRules.modal`, `PopupRules.closable`, `close_ms`, `off` |
| `popover/popover.ts`: `initialFocus`, `finalFocus` | `PopupDone.Opened` and `Closed` say when the focus goes in or back, and `FocusReturn` says where. The application knows its nodes |
| `popover/popover.ts`: `shortcut`, `inline`, `container`, `keepMounted` | `shortcuts.blood` has the keys. The others are places in the DOM |
| `hover-card/hover-card.ts` | `hover_card.blood`: `hover_card_rules`, `on_hover_card` |
| `tooltip/tooltip.ts` | `tooltip.blood`: `tooltip_rules`, `on_press` (`toggleable`), `on_tooltip`, `Floating.speaks`. `Floating.instant` is `data-instant` |
| `tooltip/tooltip.ts`: the small form | `tip.blood`: `Tips`, with `Tips.warm_ms` for the next name of a bar |
| `tooltip/tooltip.ts`: a text that describes a control with a name | None. `ui` has a name and a value for a node, and no description |
| `tooltip/tooltip-parts.ts` | None. Parts of the DOM. `Place.arrow` has the arrow |

### Dialog and alert dialog

| Original | behave |
|---|---|
| `dialog/dialog.ts` | `dialog.blood`: `DialogRules`, `DialogEvent`, `DialogDone` |
| `dialog/dialog-api.ts` | `dialog.blood`: `Dialog.hear`, `Dialog.follow`, `dialogs_above`. `LayersEvent.why` joins `Layers` to it |
| `dialog/dialog-api.ts`: `modal: "trap-focus"`, `persistentElements` | None. In `ui`, the overlay that keeps the focus is also the one that stops the page |
| `dialog/dialog-api.ts`: the Escape of a dialog beside the page | It closes the dialog also when the focus is on the page. `ui` does not say which layer has the focus. An application that knows it pushes the layer with `takes_escape: false` |
| `dialog/dialog-api.ts`: `open()` that gives a Promise, `returnValue`, `signal` | `DialogDone.Closed.button` is the answer. `PopupWhy.Code` is the close of the application |
| `dialog/dialog-parts.ts` | `dialog.blood`: `on_dialog_button`. `floating.blood`: `float_window` |
| `dialog/dialog-parts.ts`: title, description, backdrop, viewport, `method="dialog"` | Parts of the DOM. The name is a parameter, and the shade is a style of `float_window` |
| `dialog/dialog-primitive.ts` | None. It defines the slots of the DOM |
| `dialog/alert-dialog.ts` | `dialog.blood`: `alert_rules`. `confirm.blood`: `Confirm` for `confirm()` and its queue |
| `dialog/alert-dialog.ts`: the focus on the first Close part, the dialog of the host | The application moves the focus after `Opened`, and draws the question |

### Drawer

| Original | behave |
|---|---|
| `drawer/drawer.ts` | `drawer.blood`: `DrawerRules`, `drawer_window`, `on_drawer_handle`, `drawer_key`, `Drawer.can` |
| `drawer/drawer.ts`: outlet, backdrop | `SheetBox.expand` and `Drawer.dim`. The application draws the page behind |
| `drawer/drawer-api.ts` | `drawer.blood`: `Drawer.hear`, `Drawer.follow` |
| `drawer/drawer-api.ts`: the driver of the browser, `themeColor`, `preventEdgeSwipe`, the "back" of Android, the code that comes later | None. There is one way to move a sheet, and no phone |

### Toast

| Original | behave |
|---|---|
| `toast/toaster.ts` | `toast.blood`: `Toasts`, `Toast`, `ToastEvent`. `Settle` is the end of a Promise |
| `toast/toaster.ts`: `cancel()` in `onDismiss` | `Toast.asks` with `ToastsDone.asks` |
| `toast/toaster.ts`: content, `data`, `href`, callbacks | The application has them by the name of the toast |
| `toast/toast.ts` | `toast.blood`: `ToastRules` |
| `toast/toast-timers.ts` | `countdown.blood`: `Countdown`. `toast.blood`: `Toasts.waits`. `Stop` is a reason of the application |
| `toast/toast-api.ts` | `toast.blood`: `Toasts.hear`, `Toasts.places`, `ToastsDone.say`, `ToastsDone.focus` |
| `toast/toast-dom.ts` | `toast.blood`: `Toasts.places`. `throw.blood`: `throw_sides`. The height is an event (`Tall`), because the application knows the text |
| `toast/toast-dom.ts`: a press on a text that the user can select | None. `ui` has no selection in a text |
| `toast/toast-parts.ts` | `toast.blood`: `toast_view`, `ToastItem.part` for the bar of the time |
| `toast/toast-shortcut.ts` | `ToastEvent.Enter`. The application has the key in its `Shortcuts`, and selects the group when it has two |
| `toast/swipe.ts` | `throw.blood`: `Throw`, `on_throw`. `swipe_actions.blood` is another behavior |

### Accordion and collapsible

| Original | behave |
|---|---|
| `accordion/accordion.ts` | `accordion.blood` |
| `accordion/accordion-generic.ts` | None. It gives a type to the values |
| `collapsible/collapsible.ts` | `collapsible.blood`: `collapsible_panel`. `disclosure.blood` and `presence.blood` for the button and the state |
| Both: `hiddenUntilFound`, a link to a closed panel, `keepMounted` | None. A window has no search of a browser and no links to a place |
| Both: a button that is off and has the focus | None. A node of `ui` without a message is not a stop of `Tab` |

### Scroll area

| Original | behave |
|---|---|
| `scroll-area/scroll-area.ts` | `scroll_area.blood`: `ScrollRules`, `scroll_view`, `on_scroll_area`, `on_scroll_lane` |
| `scroll-area/scroll-area-model.ts` | `scroll_area.blood`: `ScrollArea.thumb`, `edges`, `shows`. `stick.blood`: `Stick`, which has its own distance to the end |
| `scroll-area/scroll-area-model.ts`: `wheelPixels` | None. `ui` gives the wheel in points |
| `scroll-area/scroll-area-pointer.ts` | `scroll_area.blood`: `ScrollEvent.Down`, `Move`, `Undo`. `repeat.blood` for the pages of a press |
| `scroll-area/scroll-area-view.ts` | `scroll_area.blood`: `ScrollArea.hear` with `Fit` and `Tick` |
| `scroll-area/scroll-area-view.ts`: the smooth way to an end, observers, frames, the corner | The scroll is a number of the application: a motion is `v.spring` on it. The application gives each lane its size, thus also the corner |
| A press on a bar that does not move the focus | None. In `ui` a press moves the focus |

### Resizable

`split.blood` stays for one pane with one edge.

| Original | behave |
|---|---|
| `resizable/resizable.ts` | `panes.blood`: `PanesRules`, `PanesEvent`, `PanesDone`, `on_pane_edge` |
| `resizable/resizable-layout.ts` | `panes_layout.blood` |
| `resizable/resizable-layout.ts`: `allHandleBounds`, `toCSS`, `rem` | None. The first is `handleBounds` for all the edges in one pass, and the others are of CSS. `pane_bounds` has one edge |
| `resizable/resizable-api.ts` | `panes.blood`: `Panes.hear`, `Panes.relist` |
| `resizable/resizable-api.ts`: the wait for a controlled layout | None. The state is of the application |
| `resizable/resizable-storage.ts` | `PanesRules.panes_of(saved)`, and `PanesDone.Keep` says when to save. The file is of the application |
| `resizable/resizable-handles.ts` | `panes.blood`: `on_pane_edge` |
| `resizable/resizable-handles.ts`: two edges that meet and move together, the area around an edge, the pointer | None. `ui` gives a press to one node, thus the node of an edge is as wide as its area. `ui` 0.0.27 has no pointer for a node |
| `resizable/resizable-dom.ts` | None. It finds and measures elements |

### Carousel

| Original | behave |
|---|---|
| `carousel/carousel.ts` | `carousel_layout.blood`: `CarouselRules`. `carousel.blood`: `CarouselEvent`, `CarouselDone` |
| `carousel/carousel-layout.ts` | `carousel_layout.blood`, and `Carousel.in_view`, `Carousel.goal_of` |
| `carousel/carousel-layout.ts`: `measureTrack`, `placeSlides`, `loopRotation`, `canLoop`; `carousel/carousel-loop.ts` | `CarouselRules.turns` and `Carousel.slide_at`. The application draws each slide in its place, thus no slide changes its order. Two slides are sufficient to go round |
| `carousel/carousel-layout.ts`: the margins of a slide | None. They are the scroll margins of CSS |
| `carousel/carousel-motion.ts` | `carousel.blood`: `Down`, `Move`, `Up`, `Wheel`, `Tick`, with `velocity.blood`, `snap.blood` and the spring of `sheet.blood` |
| `carousel/carousel-motion.ts`: fingers, `scrollend`, the snap of the browser | None. The scroll is a number of the application |
| `carousel/carousel-keyboard.ts` | `carousel_view.blood`: `carousel_key`. The focus of a control in a slide that goes away is of the application |
| `carousel/carousel-indicators.ts` | `carousel_view.blood`: `on_carousel_dots` |
| `carousel/carousel-autoplay.ts` | `countdown.blood`: `Countdown`. `Carousel.playing`, `over`, `hidden` |
| `carousel/carousel-api.ts` | `carousel.blood`: `Carousel.hear`, `progress`, `part` |
| `carousel/carousel-dom.ts` | None. It reads and writes elements. The name of a slide, as "1 of 5", is a text of the application |

### Limits

- `ui` gives a press on a button of the page only to that button. A window without a shade hears `on_page_press` on the empty parts of the page. The application closes the window in the message of a button.
- `ui` does not say when the focus goes in or out of a group of nodes. The application sends `PopupEvent.Hold`, and the focus on a button in a toast or in a slide does not stop the time.
- A node with a hand gets its click only from the keyboard. For this reason, `on_drawer_handle` makes the press from the movement of the hand.

### Differences

- `popover.ts` closes with a press on each part of the page. See the first limit.
- After a wheel, or a change of the page or of the sizes, a press without a movement also takes the slides of a carousel to their page.
- A wheel that goes back over the first page of a carousel that goes round takes the short way.

## Port of the inputs, the calendars and the fields

Paths are from `packages/core/src/components` of the original. "No counterpart" gives the reason. The value of each component belongs to the application, thus the controllers, the reasons of a change, `details.cancel()`, `defaultValue`, the reset of a form, the hidden inputs and the attributes have no counterpart in any of them. To refuse a change, the application does not take it.

### calendar

| Original | behave |
| --- | --- |
| `calendar/calendar.ts` | `calendar.blood`: `CalendarRules`, `CalendarEvent`, `CalendarDone`, `on_calendar`. |
| `calendar/calendar-model.ts` | `calendar_model.blood`. |
| `calendar/calendar-api.ts`: selection, range in progress, months, limits | `calendar.blood`: `Calendar.hear`, `Calendar.stop`, `Calendar.turn`, `Calendar.show`, `CalendarRules.takes`. |
| `calendar-api.ts`: state of a day, weeks, heading | `Calendar.day`, `Calendar.weeks`, `Calendar.heading`. The names of the days of the week are `weekday_names`. |
| `calendar-api.ts`: selects of the month and of the year | `Calendar.month_entries`, `Calendar.years`, and the events `Month` and `Year`. The list is a select of the application. |
| `calendar-api.ts`: focus of each cell, focus recovery, a focus that the application refuses | No counterpart: the calendar is one node, and a function says which cell is at a place. |
| `calendar-api.ts`: a press on a day out of the limits keeps the focus where it was | The day with the focus does not change, but the calendar gets the focus. In `ui` a press always moves the focus to its node. |
| `calendar-api.ts`: caches, today read on the client | No counterpart: there is no server, and today is a parameter. |

### date-input

| Original | behave |
| --- | --- |
| `date-input/date-input.ts` | `date_input.blood`: `DateInput`, `DateInputRules`, `date_field`. |
| `date-input/time-input.ts` | `date_input.blood`: `TIME_INPUT`, the shape of an input without a date. |
| `date-input/date-input-model.ts` | `date_segments.blood`. |
| `date-input/date-input-api.ts` | `date_segments.blood` for the edits; `date_input.blood`: `DateInput.problem`, `date_part_at` (the part nearest to a press). |
| `date-input-api.ts`: text that an input method writes in a part | `text_catcher.blood`: the field of `ui` gives only the complete text. |
| `date-input/date-input-parts.ts` | `date_field`. The control is one node with one name, and `Tab` goes from part to part in it. The original has one input for each part, thus a screen reader here says the full date and not the name of a part. |

### date-picker

| Original | behave |
| --- | --- |
| `date-picker/date-picker.ts` | `date_picker.blood`: `DatePicker`, `DatePickerRules`, `DatePickerEvent`, `DatePickerDone`. |
| `date-picker/date-picker-api.ts` | `date_picker.blood`: `DatePicker.hear`, `DatePicker.text`, `DatePicker.is_bad`, `DatePicker.problem`, `DatePicker.follow`. |
| `date-picker-api.ts`: a text that is not a day, and then a press on the selected day or on the start of a new range | The text goes away. In the original it stays over the value. |
| `date-picker/date-picker-parts.ts`: inputs, clear, presets | `date_picker_field`, and the events `Clear` and `Preset`. `CalendarRules.takes` says if a preset is on. |
| `date-picker-parts.ts`: trigger, content, sheet | `popup.blood`: `on_popup`, `PopupKind.Popover`; `position.blood`; `sheet.blood`. The application draws the window. |
| `date-picker-parts.ts`: hint | `Locale.placeholder`. |

### number-input

| Original | behave |
| --- | --- |
| `number-input/number-input.ts` | `number_input.blood`: `NumberInputRules`, `NumberInputEvent`, `NumberInputDone`, `number_field`, `on_number_button`, `on_number_pull`. |
| `number-input/number-input-api.ts` | `number_input.blood`: `NumberInput.hear`, `NumberInput.follow`, `number_input_key`, `NumberInputRules.can_step`, `NumberInputRules.is_at_limit`. |
| `number-input-api.ts`: default step of a percentage | `NumberStyle.unit_step`. The step is a number of `NumberRange`, thus the application gives it. |
| `number-input-api.ts`: the text loses its groups when the field gets the focus | After a press, the groups stay until the first edit: `ui` calculates the place of the caret in the text before the focus. |
| `number-input-api.ts`: a text that is not a number at the end | The value goes back to the last one that the text had, on the grid. The original keeps it out of the grid. |
| `number-input-api.ts`: pointer lock and its cursor | No counterpart: `ui` cannot lock the pointer. The pull stops at the edge of the screen. |
| `number-input-api.ts`: the focus goes to the field when a button goes down | It goes when the button goes up, because a button of `ui` that loses the focus loses its press. |
| `number-input.ts`: buttons that are not a stop of `Tab` | Not possible: in `ui` each node with a press is a stop. |
| `number-input.ts`: `inputMode` | No counterpart: a keyboard on the screen. |

### otp-input

| Original | behave |
| --- | --- |
| `otp-input/otp-input.ts` | `otp_input.blood`: `OtpInputRules`, `OtpInput.slots`, `otp_field`. |
| `otp-input/otp-input-model.ts` | `otp_model.blood`. |
| `otp-input/otp-input-api.ts` | `otp_input.blood`: `OtpInput.hear`, `OtpInputRules.clean`, `OtpInputRules.problem`. The real field over the slots is `text_catcher.blood`. |
| `otp-input-api.ts`: undo of the browser | `Undo`, because the text field of a control that draws its own text has no history. |
| `otp-input-api.ts`: badges of password managers, automatic fill | No counterpart: they are of a browser. |
| `otp-input/otp-input-style.ts` | No counterpart: styles that hide an HTML input. |

### password-input and input

| Original | behave |
| --- | --- |
| `password-input/password-input.ts` | `password_input.blood`: `PasswordInput`, `password_field`, `on_password_toggle`. `ui` has no password field, thus the window gets dots. |
| `password-input.ts`: Caps Lock | No counterpart: `ui` does not say that Caps Lock is on. |
| `password-input.ts`: hide when the form is sent or when the page hides | `PasswordInputEvent.Hide`. The application sends it. |
| `password-input.ts`: `autoComplete` | No counterpart: password managers of a browser. |
| `input/input.ts`: `input`, `inputGroup`, `InputClear` | `input.blood`: `Input`, `input_field`, `Input.can_clear`. The space around the field is `on_label`. |
| `input/input.ts`: `textarea` | `textarea.blood`: `TextareaSubmit`, `on_textarea`. |
| `input/input.ts`: `autoResize` | No counterpart: an editor of `ui` with the height `.Hug` grows with its text. |
| `input/input.ts`: no submit while an input method composes | No counterpart: the input method takes its Enter before `ui` gives a key. |

### field and label

| Original | behave |
| --- | --- |
| `field/field.ts` | `field.blood`: `Field`, `FieldLook`, `Field.shows`. When an error shows is in `form.blood`. |
| `field/field.ts`: announcement of an error | `FieldNote`. The application says the text with `Window.a11y_announce`. |
| `field/field.ts`: `focused` | No counterpart: `ui.Style.focus_for` draws the focus of another node. |
| `field/field-attrs.ts` | `field_name`: a control has only one text for a screen reader, thus the description and the errors go in its name. The other parts are attributes and ids. |
| `field/field-control.ts` | No counterpart: it reads the validity of an element. `FormCheck.problem` has it. |
| `field/field-outside.ts` | No counterpart: it draws the parts of a field that are not in one. Here a part is a function, as `on_label`, and does not need a field. |
| `field/field-set.ts` | `on_field_set`. In `ui`, a node that is off turns off all that is in it. |
| `field/field-set.ts`: `fieldGroup` | No counterpart: a part without a behavior. |
| `label/label.ts` | `label.blood`: `LabelFor`, `on_label`. The name that a screen reader says is a parameter of each control. |

### Limits

- A label is a stop of `Tab`, because in `ui` each node that hears a press is one. For a control that takes the focus, `Tab` goes past its label, but Shift with `Tab` stops on it.
- `ui` does not tell when the caret moves with a key or a press. After the button of a password, the caret is where the last edit was.
- While an input method composes, a hidden password shows the text of the input method.

## Port of the controls

Paths are from `packages/core/src/components` of the original. "No counterpart" gives the reason.

For all of them: the value, the reset, the first value and the cancel of a change are of the application, which gets the new value and takes it or not. The parts, the attributes, the controllers, the hidden inputs, the names of a form, the restore of a browser, the disabled `fieldset` and the generic types are of the DOM and have no counterpart. `ControlUse` in `form.blood` is `disabled` and `readOnly`.

### button

| Original | behave |
| --- | --- |
| `button/button.ts` | `button.blood`: `Button`, `ButtonOff`, `on_button`. |
| `button.ts`: the promise of a press | The events `Wait` and `Settle`. The application runs the action. |
| `button.ts`: text of a long action | `ButtonDone.Say`, one second after the start. The application says it with `Window.a11y_announce`. |
| `button.ts`: `type` submit and reset | No counterpart: the application sends the event to its `Form`. |
| `button.ts`: `aria-disabled` and `aria-busy` | `ui` takes the focus from a node with `ui.DISABLED`, and has no flag for a busy node. The text `said` says why the button does nothing. |

### checkbox and switch

| Original | behave |
| --- | --- |
| `checkbox/checkbox.ts` | `checkbox.blood`: `on_checkbox`. The three states are `Checked` of `form.blood`. |
| `checkbox/checkbox-group.ts` | `checkbox.blood`: `checkbox_group`, `checkbox_group_press`, `checkbox_group_press_all`, `checkbox_group_problem`. |
| `checkbox-group.ts`: checkboxes that join the group, their order in the page, the focus of the group | No counterpart: the application gives the entries, and each box is a node with its name. |
| A group in a group | `TreeData.check` of `tree_data.blood`. |
| `switch/switch.ts` | `switch.blood`: `on_switch`. |
| The role of a checkbox | `ui` has no such role. A box is a switch for a screen reader, as in the kit of `ui`, and `Part` is a text. |

### radio and rating

| Original | behave |
| --- | --- |
| `radio/radio.ts`, `radio/radio-api.ts` | `radio.blood`: `Radio`, `RadioRule`, `on_radio`. |
| `radio-api.ts`: radios in a toolbar | No counterpart here: the application gives the toolbar and its entries one `Roving`. |
| `radio-api.ts`, `radio-parts.ts`: indicator that goes away with a motion | `presence.blood`. |
| `radio/radio-parts.ts`, `radio/radio-generic.ts` | No counterpart: the parts, the attributes and the types. |
| `rating/rating.ts` | `rating.blood`: `Rating`, `RatingRule`, `rating_fill`, `on_rating`. `RatingRule.parts` is the number of scores of a star, thus 2 for a step of 0.5. |

### slider

| Original | behave |
| --- | --- |
| `slider/slider-values.ts` | `slider.blood`: `SliderRule.ends`, `moved`, `fit`, `part`, and private functions for the press. Without a step, the gap counts in hundredths of the line. |
| `slider/slider-api.ts` | `slider.blood`: `Slider.hear`, `on_slider`. |
| `slider-api.ts`: adjustment of a screen reader through the native input | No counterpart: `ui` has no such input. The node has the range for a screen reader. |
| `slider/slider.ts`: format of the value | `format_number` and `format_number_range` of `number_text.blood`, with `NumberStyle.for_step`. |
| `slider/slider.ts`: place of a thumb and of the filled part | `SliderRule.part`, `SliderRule.filled` and `slide_at` of `slide.blood`. A mark has its place with `SliderRule.part`: the original has no part for marks. |
| `slider/slider-edge.ts`, `slider/slider-style.ts`, `slider/slider-generic.ts` | No counterpart: rules of CSS and types. |
| Each thumb as a stop of `Tab` | The slider is one node. `Tab` goes from thumb to thumb and then out, but it comes in at the thumb that moved last. |
| Escape in a drag | It also takes back the keys that were down at the press. |

### progress, meter, separator, label and avatar

| Original | behave |
| --- | --- |
| `progress/progress.ts` | `progress.blood`: `progress_status`. The bar is `gauge_part` and `on_gauge` of `gauge.blood`. |
| `meter/meter.ts` | `gauge.blood`: `gauge_part`, `on_gauge`. |
| `separator/separator.ts` | No counterpart: it is only a role. `ui` has no separator for a screen reader, thus the line is a `rect` with `View.decorative`. |
| `label/label.ts` | No counterpart: it finds the control of a text in the page. The name is a parameter of each `on_x`. A text that must press its control goes in the node of the control. |
| `avatar/avatar.ts` | `avatar.blood`: `Avatar`. The pictures have numbers, thus a late result of an old one does nothing. |
| `avatar/image-status.ts` | No counterpart: it reads an `<img>`. The application loads the picture. |
| Initials of a name | The original takes them as a text of the application, and so does this one. |

### color-picker

| Original | behave |
| --- | --- |
| `color-picker/color-picker.ts`, `color-picker/color-picker-api.ts` | `color_picker.blood`: `ColorPicker`, `ColorRule`. |
| `color-picker-api.ts`: the color behind a text value | No counterpart: the application keeps the `Color` in the space of the rule, thus the hue of a grey stays. It writes it with `ColorRule.shown` and `Color.hex` or `format_color`. |
| `color-picker-api.ts`: `EyeDropper` | No counterpart: `ui` cannot read the screen. A color of the system goes in with `ColorEvent.Choose`. |
| `color-picker/color-picker-channels.ts` | `color_axis.blood`: `ColorEdit`, `ColorChannel`, `ColorAxis`. |
| `color-picker-channels.ts`: gradients of CSS | `ColorAxis.stops` and `ColorEdit.spectrum` give the colors, and the application draws them. |
| `color-picker-channels.ts`: `describeColor` | `Color.look` gives the parts of the name. The words are of the application. |
| `color-picker/color-picker-parts.ts`: area, slider | `on_color_area`, `on_color_line`. The line is a `Slider`: the hand takes the thumb without a jump, and Escape takes back the drag. |
| `color-picker-parts.ts`: input, channel input | `ColorEvent.Type`, `Commit`, `Revert` and `Number`, with a text field of the application. |
| `color-picker-parts.ts`: swatches | `on_roving` with `RovingAxis.Both`, `ColorRule.sample` for the selected one, and `ColorEvent.Choose`. |
| `color-picker-parts.ts`: canvas of an area | No counterpart: it is work with pixels. `ColorAxis.put` and `Color.is_in` give the color of each place and the edge of the gamut. |

### file-input

| Original | behave |
| --- | --- |
| `file-input/file-input.ts`, `file-input/file-input-api.ts` | `file_input.blood`: `FileInput`, `FileInputRule.add`, `on_file_list`. The button that opens the dialog is `on_button`. |
| `file-input-api.ts`: `describeChange` | No counterpart: it is a text. `FileInputAdd` has the numbers for it. |
| `file-input-api.ts`: keys of files, files of the hidden input, `capture`, `directory` | No counterpart: they are of the browser. A file has its place, and the dialog is of the application. |
| `file-input/file-input-dropzone.ts` | `FileInputEvent.Over` and `Out`, and `FileInputRule.add` for a drop or a paste. `ui` 0.0.27 does not deliver a drag of files, thus the events come from the host of the application. |
| `file-input/file-drop.ts` | No counterpart: it reads the drag, the folders and the clipboard of a browser. `ui` gives only the text of a clipboard. |

### image-cropper

| Original | behave |
| --- | --- |
| `image-cropper/image-cropper.ts`, `image-cropper/image-cropper-api.ts` | `image_cropper.blood`: `ImageCropper`, `on_crop`. |
| `image-cropper-api.ts`: load of the image, and its error | The application loads the image, and then takes `CropRule.start`. |
| `image-cropper-api.ts`: two fingers | No counterpart: `ui` has one pointer on the desktop. |
| `image-cropper/image-cropper-geometry.ts` | `crop_rule.blood`: `CropRule`, `CropLayout`. The region never goes out of the image when it goes to whole pixels. In an image smaller than the least size, the region is the largest one that fits. |
| `image-cropper/image-cropper-parts.ts` | `on_crop` for the region, its handles and the frame. The line of the zoom is `on_slider` with `CropEvent.ZoomTo` and `Rest`. The grid, the shape of a circle and the attributes are a look. |

### waterfall

| Original | behave |
| --- | --- |
| `waterfall/waterfall.ts`, `waterfall/waterfall-api.ts` | `waterfall.blood`: `Waterfall`, `on_waterfall`, on `TreeData`. |
| `waterfall-api.ts`: `visibleWaterfallRows` | `TreeData.visible` and `TreeData.level`. |
| `waterfall-api.ts`: a row that is not in the page yet | No counterpart: the focus is on the time line. `WaterfallDone.show` is the row to put in view. |
| `waterfall-api.ts`: all the rows open or closed | The application writes the list of the open spans. |
| `waterfall/waterfall-time.ts` | `waterfall_time.blood`: `WaterfallRange`, `WaterfallUnit`. The name of the unit is a text of the application. |
| The buttons of the zoom, in the example of the page | `WaterfallRange.zoomed`. |
## Kernel, page, testing and renderers

These parts join the behaviors to a page and to a framework. In `behave` the application owns each state and gets each event as a message, thus there is no registry of components, no instance and no renderer.

| Original | behave |
| --- | --- |
| `foundation/kernel/undo-stack.ts` | `undo.blood` |
| `foundation/kernel/draft.ts` | `draft.blood` |
| `foundation/kernel/action.ts` | `button.blood`: the wait and the error of an action. |
| `foundation/kernel/details.ts`, `foundation/kernel/change.ts`, `foundation/kernel/input-source.ts` | The `Done` and `Why` types of each behavior. There is no source for each change: the event that the application gets says what the user did. |
| `foundation/kernel/modality.ts`, `foundation/kernel/button-keys.ts`, `foundation/kernel/trusted.ts` | No counterpart: `ui` shows the focus only after a key, and gives Enter and Space to a node with a click. |
| `foundation/kernel/controlled-lists.ts`, `controller.ts`, `derive.ts`, `store.ts`, `selects.ts`, `watchers.ts`, `given.ts`, `keep.ts`, `item-key.ts`, `option-names.ts` (the same folder) | No counterpart: they keep a second copy of the values of the application and tell the elements that hear them. |
| `foundation/kernel/primitive.ts`, `primitive-types.ts`, `part.ts`, `live.ts`, `attrs.ts`, `render-attrs.ts`, `inline-style.ts`, `bound-keys.ts`, `after-bind.ts`, `early-text.ts`, `elements.ts`, `events.ts`, `order.ts`, `roles.ts`, `button-type.ts`, `index.ts` (the same folder), `renderer.ts` | No counterpart: elements, attributes and the adapters of the frameworks. The types of Blood do the checks of `roles.ts`. |
| `foundation/kernel/dev.ts`, `dev-stub.ts` | No counterpart: warnings of the console and an extension of the browser. |
| `page/shortcuts/shortcuts.ts` | `shortcuts.blood` |
| `page/observe/*` | No counterpart: the update function of the application gets each change. |
| `page/history/*` | `undo.blood` keeps the states of the application. The history of each component of a page needs the registry. |
| `page/overlays/overlays.ts` | `layers.blood`, `confirm.blood` and `toast.blood` are states that any part of the application can use. |
| `page/agent/*` | Not in the port. It is a bridge for an agent that reads and moves each component of a page through the registry. An application of `ui` has its accessibility tree for this. |
| `testing/*`, `testing.ts` | No counterpart: `ui.Scene` with `ui.FakeShell` sends the real pointer and keys. There is no check of a full accessibility pattern. |
