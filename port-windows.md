# Popover, dialog, drawer, toast, accordion, scroll area, panes and carousel

The paths start at `packages/core/src/components`. A row without a file of `behave` gives the reason.

The popover, the hover card, the tooltip, the dialog and the drawer are one thing with different rules: a `Floating`, which has a `Popup`, a `Presence` and a layer in the `Layers` of the window. The application has one `Layers` for all of them, and makes the rules of each one again in each event and in each view, from the size of the window.

## Popover, hover card and tooltip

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

## Dialog and alert dialog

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

## Drawer

| Original | behave |
|---|---|
| `drawer/drawer.ts` | `drawer.blood`: `DrawerRules`, `drawer_window`, `on_drawer_handle`, `drawer_key`, `Drawer.can` |
| `drawer/drawer.ts`: outlet, backdrop | `SheetBox.expand` and `Drawer.dim`. The application draws the page behind |
| `drawer/drawer-api.ts` | `drawer.blood`: `Drawer.hear`, `Drawer.follow` |
| `drawer/drawer-api.ts`: the driver of the browser, `themeColor`, `preventEdgeSwipe`, the "back" of Android, the code that comes later | None. There is one way to move a sheet, and no phone |

## Toast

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

## Accordion and collapsible

| Original | behave |
|---|---|
| `accordion/accordion.ts` | `accordion.blood` |
| `accordion/accordion-generic.ts` | None. It gives a type to the values |
| `collapsible/collapsible.ts` | `collapsible.blood`: `collapsible_panel`. `disclosure.blood` and `presence.blood` for the button and the state |
| Both: `hiddenUntilFound`, a link to a closed panel, `keepMounted` | None. A window has no search of a browser and no links to a place |
| Both: a button that is off and has the focus | None. A node of `ui` without a message is not a stop of `Tab` |

## Scroll area

| Original | behave |
|---|---|
| `scroll-area/scroll-area.ts` | `scroll_area.blood`: `ScrollRules`, `scroll_view`, `on_scroll_area`, `on_scroll_lane` |
| `scroll-area/scroll-area-model.ts` | `scroll_area.blood`: `ScrollArea.thumb`, `edges`, `shows`. `stick.blood`: `Stick`, which has its own distance to the end |
| `scroll-area/scroll-area-model.ts`: `wheelPixels` | None. `ui` gives the wheel in points |
| `scroll-area/scroll-area-pointer.ts` | `scroll_area.blood`: `ScrollEvent.Down`, `Move`, `Undo`. `repeat.blood` for the pages of a press |
| `scroll-area/scroll-area-view.ts` | `scroll_area.blood`: `ScrollArea.hear` with `Fit` and `Tick` |
| `scroll-area/scroll-area-view.ts`: the smooth way to an end, observers, frames, the corner | The scroll is a number of the application: a motion is `v.spring` on it. The application gives each lane its size, thus also the corner |
| A press on a bar that does not move the focus | None. In `ui` a press moves the focus |

## Resizable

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

## Carousel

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

## Limits

- `ui` gives a press on a button of the page only to that button. A window without a shade hears `on_page_press` on the empty parts of the page. The application closes the window in the message of a button.
- `ui` does not say when the focus goes in or out of a group of nodes. The application sends `PopupEvent.Hold`, and the focus on a button in a toast or in a slide does not stop the time.
- A node with a hand gets its click only from the keyboard. For this reason, `on_drawer_handle` makes the press from the movement of the hand.

## Differences

- `popover.ts` closes with a press on each part of the page. See the first limit.
- After a wheel, or a change of the page or of the sizes, a press without a movement also takes the slides of a carousel to their page.
- A wheel that goes back over the first page of a carousel that goes round takes the short way.
