# behave

Behavior of controls for the `ui` package of Blood, without a look: lists, menus, windows, inputs, dates, drag and drop. The application owns the state and draws the parts. It is for desktop applications, and [Vercel UI SDK](https://github.com/vercel-labs/ui) is the source of most of it. Blood is pre-alpha, thus each version of `behave` is for one version of Blood.

| behave | Blood |
|---|---|
| 0.2.0 | 0.0.27 |

## Install

```sh
blood pkg add ui --allow-ffi --allow-callback blood_ui_live_relayout_cb
blood pkg add github:tomaspgwk/behave@v0.2.0
```

`behave` uses the `ui` of your package, and has no other permission.

## Contents

Most of it is a port of UI SDK. [PORT.md](PORT.md) has each part of the original, with the reason when it is not here.

### Lists and choices

| File | Behavior |
|---|---|
| `listbox` | A list with one or several selected entries |
| `select`, `combobox`, `autocomplete`, `command` | A choice from a list that opens, with or without a query, and a palette of commands |
| `token_input`, `token_text` | A text with pieces that are one letter, such as a person or a tag |
| `trigger_menu`, `trigger_match` | The menu that `/` or `@` opens in a text |
| `tree`, `tree_data` | A tree with its levels, selection and check marks |
| `virtual`, `scroll`, `stick` | Long lists that draw only the visible lines, and a log that stays at its end |
| `list_nav`, `list_search`, `list_count`, `roving`, `grid_nav`, `spatial`, `selection`, `cell_range`, `lasso`, `typeahead`, `text_match`, `async_options`, `inline_edit`, `scroll_picker`, `entry` | The parts of these: keys, selection, search, options that load |

### Menus and navigation

| File | Behavior |
|---|---|
| `menu`, `menubar`, `navigation_menu` | Menus with submenus, a bar of menus, and the panels of a site |
| `tabs`, `segments`, `toggle`, `toolbar`, `stepper`, `timeline`, `pager`, `pagination` | Tabs, segments, groups of toggles, tools, steps, events and pages |

### Windows and panels

| File | Behavior |
|---|---|
| `popover`, `hover_card`, `tooltip`, `tip`, `dialog`, `confirm`, `drawer`, `toast` | What opens above the page |
| `accordion`, `collapsible`, `disclosure` | Panels that open in their place |
| `panes`, `panes_layout`, `split` | Panes that the user resizes: a group, or one edge |
| `scroll_area`, `carousel`, `carousel_layout`, `carousel_view` | Scroll with its bars, and slides |
| `floating`, `popup`, `position`, `layers`, `layer`, `safe_area`, `focus_return`, `presence`, `sheet`, `throw`, `countdown` | The parts of these: when it opens, its place, which one gets the Escape, where the focus goes |

### Inputs and forms

| File | Behavior |
|---|---|
| `input`, `textarea`, `password_input`, `otp_input`, `number_input` | Text, passwords, codes and numbers |
| `calendar`, `date_input`, `date_picker` | Days, ranges and the time of the day |
| `form`, `field`, `label`, `files`, `file_input` | Validity, names and errors, and the choice of files |
| `text_edit`, `text_catcher`, `undo`, `draft` | The parts of these: caret, history and a value before it applies |

### Controls

| File | Behavior |
|---|---|
| `button`, `checkbox`, `radio`, `switch`, `rating`, `slider`, `slide`, `progress`, `gauge`, `avatar` | Simple controls |
| `color_picker`, `color_axis`, `image_cropper`, `crop_rule`, `crop`, `waterfall`, `waterfall_time` | A color, the part of an image, and spans of time |

### Direct manipulation

| File | Behavior |
|---|---|
| `sort`, `sort_keys`, `arrange`, `transfer`, `tree_sort`, `auto_scroll` | Order with the hand or the keyboard: long lists, lines, grids, groups, between lists and in a tree |
| `move`, `resize`, `spans`, `pad`, `swipe_actions`, `hold`, `repeat`, `preview` | A thing, a box, a range, a value in two dimensions, and presses that last |
| `canvas_view`, `connect` | A surface with zoom, and lines between its ports |
| `velocity`, `snap`, `sector`, `spot`, `area` | The speed of a hand, places of rest, directions, points and areas |

### Data

| File | Behavior |
|---|---|
| `number`, `number_text`, `date`, `date_text`, `date_segments`, `calendar_model`, `otp_model`, `locale`, `plain_text` | Numbers, dates and codes, with English and Spanish |
| `color_model`, `color_text`, `color_mix` | Colors in the spaces of CSS |
| `shortcuts`, `color_scheme` | Keyboard shortcuts and sequences, and light or dark |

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
- When the entries of a list change, call `relist` with the new place of each one. For thousands of entries, also call `ListSource.fold` after each change, and send the heights of a frame together with `VirtualEvent.Sizes`.
- `Sort` has no `follow`: when its list changes during a drag, call `Sort.stop`, or `Sort.give_up` while the button is down.
- `Connect.follow` gets the new places of the ports when they change while the user has a line.
- `Floating.follow` gets the new place of the control when the page scrolls or the layout changes.
- `Popup.follow` gets the new place of the control of a select, a combobox or an autocomplete (`Select.popup`) at the same moments, also while its list is closed.
- `ui` does not say that a node went away. When a button goes away during its press, send the `Cancel` of its behavior (`Repeat`, `Hold`, `NumberInputEvent.Button`). If not, a number goes on without a hand.
- A menu button or a select keeps the only `on_input` of its node. Put `on_tooltip` on a node around it, which is one more stop of `Tab`.
- After `SortDone.Land`, send `Settle` after `LAND_MS`. Without it, the row stays above the list.

## Test

```sh
blood test --release --timeout=300
```

The tests with `model:` in their name examine each order of the events of a behavior, with `verify`.

## License

The parts that come from UI SDK are under the Apache License 2.0 (`LICENSE-APACHE`), and the others under the MIT License (`LICENSE`). `NOTICE` has the details.
