# Menus, tabs, toolbars and trees

The paths start at `packages/core/src/components`. "None" gives the reason. These are the same for all of them, thus the table does not repeat them: elements, attributes, controllers, values without an owner, `cancel()`, the names of the elements, the actions for an agent, and the parts for an icon.

A composite is one node here, and its entries have no node with a click. Thus a function of the application says which entry is at a place.

## menu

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

## menubar

| Original | behave |
| --- | --- |
| `menubar/menubar.ts` | `menubar.blood`: `Menubar`, `MenubarMenu`, `on_menubar`, `on_menubar_menu` |
| `menubar/menubar.ts`: `modal` | None. The open menu is above the bar, and it gives the pointer on a button to the bar. A screen reader does not see the bar while a menu is open. |
| `menubar/menubar.ts`: a menu that refuses to close | None. No menu refuses the next one. |

## navigation-menu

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

## toolbar

| Original | behave |
| --- | --- |
| `toolbar/toolbar.ts` | `toolbar.blood`: `Toolbar`, `ToolbarItem`, `ToolbarRule`, `on_toolbar`. The toggles and the segments in it are more entries, and `ToolbarDone.Press` changes their value. |
| `toolbar/toolbar.ts`: groups | A group that is off sets `off` in each of its entries. |
| `toolbar/toolbar.ts`: `focusableWhenDisabled` of one item | `ToolbarRule.skip_off`, for all of them |
| `toolbar/toolbar.ts`: an item hidden by the page | The application does not give it. |
| `toolbar/toolbar-fields.ts` | `toolbar_field_key`, `on_toolbar_field`, `ToolbarDone.Field`. In `ui` a field is also a stop of `Tab` of its own, and the application knows its caret only after an edit. After an arrow or a click that moves only the caret, an arrow can leave the field too early or too late. |

## tabs, segmented-control and toggle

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

## stepper, timeline and pagination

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
| `pagination/pagination-range.ts` | `pagination.blood`: see `port-data.md` |

## tree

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
