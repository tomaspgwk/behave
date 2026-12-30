# Port of the lists

Paths are from `packages/core/src/foundation` of the original. "No counterpart" gives the reason.

An entry has no key of its own here: its identity is its place in the `[Entry]` of the application. When the list changes, the application gives the new place of each old entry to `relist`. A value from another run of the application, or from a server, goes through that same map.

The original keeps one element for each item, thus it can give the focus to an item. In `ui` each node with a click is one more stop of `Tab`. For this reason a list is one node: it gets the pointer and the keys, and a function of the application says which entry is at a place of it. The entries draw the highlight.

## focus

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

## selection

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

## text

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

## lists

| Original | behave |
| --- | --- |
| `lists/listbox-engine.ts`: highlight, steps, search, end of the list | `list_nav.blood`: `ListNav`, `ListRule`, `ListEvent`, `ListDone`. |
| `lists/listbox-engine.ts`: items that mount, labels that it remembers, `ListData`, pinned items, warnings | No counterpart: the application has the entries as data. A control that selects all is not an entry: see `selection_all`. |
| `lists/listbox-engine.ts`: separators, `capData` | The application draws a line where two entries of `shown` have different groups, and cuts `shown` at its maximum. |
| `lists/listbox-engine.ts`: `revealInList`, `revealInWindow` | `ListDone.show` is the entry to put in view, and `VirtualEvent.Jump` does it. |
| `lists/listbox.ts`: filter and ranking, with groups | `text_match.blood`: `match_entries`, `ranked`, `MatchMore`. |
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
