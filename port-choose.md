# Port of the components that choose

Paths are from `packages/core/src/components` of the original, and the last table is from `packages/core/src/foundation`. "No counterpart" gives the reason.

These rules are for all the components:

- An entry is a place in the entries of the application, and the value belongs to the application. A component answers with the new value.
- The keys, the focus and the highlight are on one node. The options are not elements.
- Reads, writes and events of a controller have no counterpart: the application has the state, and sends the same events as the user.
- Attributes, ids, icons, labels, groups, separators, form fields, reset, autofill and hidden inputs have no counterpart. The application draws, and `ui` has no forms.
- The sheet of a phone and the focus of a screen reader in an option have no counterpart. For a phone, use `sheet.blood`.
- The arrows go over an entry that is off (`RovingRule.skip_off`). In some of the original lists they stop at it, and it cannot be selected.

## listbox

| Original | behave |
| --- | --- |
| `listbox/listbox-root.ts`, `listbox/listbox-root-api.ts` | `listbox.blood`: `Listbox`, `ListboxRule`, `ListboxEvent`. |
| `listbox/listbox-root-keyboard.ts` | `listbox.blood`: `on_listbox`, with `list_key` of `list_nav.blood`. |
| `listbox/listbox-root-parts.ts`, `listbox/listbox-root-generic.ts` | No counterpart: parts of the page and types of TypeScript. |

## select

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

## combobox

| Original | behave |
| --- | --- |
| `combobox/combobox.ts`, `combobox/combobox-api.ts` | `combobox.blood`: `Combobox`, `ComboboxRule`, `ComboboxEvent`, `ComboboxDone`, `ComboboxView`. |
| `combobox/combobox-api.ts`: creation of a value | `ComboboxCreate`, `ComboboxDone.create` and `ComboboxDone.custom`. The application adds the entry and selects it. |
| `combobox/combobox-keyboard.ts` | `combobox.blood`: `on_combobox_field`. |
| `combobox/combobox-chips.ts` | `combobox.blood`: `ComboboxChip`, `chips_that_fit`. The field keeps the focus, and the active chip is a part of the state. A chip is not a stop of `Tab`. |
| `combobox/combobox-parts.ts` | `on_combobox_list`, `on_combobox_button`. The other parts are drawings. |
| `combobox/combobox-parts.ts`: a press on the field that has the focus opens the list | The application sends `ComboboxEvent.Press`. In `ui` a node cannot hear a press and also let the text field have it. |
| `combobox/combobox-generic.ts` | No counterpart: types of TypeScript. |

## autocomplete

| Original | behave |
| --- | --- |
| `autocomplete/autocomplete.ts`, `autocomplete/autocomplete-api.ts` | `autocomplete.blood`: `Autocomplete`, `AutocompleteRule`, `AutocompleteEvent`, `AutocompleteDone`. |
| `autocomplete/autocomplete-api.ts`: text that an entry fills in | `AutocompleteText`, `autocomplete_edit`. |
| `autocomplete/autocomplete-api.ts`: the arrow down after a text from outside | It gives the highlight to the first entry. The original opens the list without a highlight. |
| `autocomplete/autocomplete-parts.ts` | `on_autocomplete_field`, `on_autocomplete_list`. |
| `autocomplete/autocomplete.ts`: a filter that is a function | The application filters, and gives `AutocompleteRule.filter` as nothing. This is also for the other components. |

## command

| Original | behave |
| --- | --- |
| `command/command.ts`, `command/command-api.ts` | `command.blood`: `Command`, `CommandRule`, `CommandEvent`, `CommandDone`, `CommandPage`. |
| `command/command-data.ts` | `command.blood`: `CommandData`. A command of a page inside another one also shows in a search. |
| `command/command-parts.ts` | `on_command_field`, `on_command_list`. |
| `command/command-api.ts`: a promise of a command | `CommandEvent.Waits` and `CommandEvent.Ended`. |
| `command/command-api.ts`: shortcuts of the commands | `shortcuts.blood` finds the command, and the application sends `CommandEvent.Run`. |
| `command/command.ts`: commands that are links | No counterpart: the application opens the link. |

## token-input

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

## trigger-menu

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

## foundation

| Original | behave |
| --- | --- |
| `lists/listbox-control.ts`, `lists/listbox-popup.ts` | `list_search.blood`: `ListSource`, `ListAuto`, `ListStart`, and the parts that open the window and give the highlight. |
| `lists/listbox-control.ts`: form, name and restore of the value | No counterpart: `ui` has no forms of a page. |
| `lists/listbox-select-all.ts` | `ListSource.all_line`, with `selection_all` of `selection.blood`. |
| `lists/autocomplete-core.ts` | `autocomplete.blood`. The parts that the combobox also needs are in `list_search.blood`. |
