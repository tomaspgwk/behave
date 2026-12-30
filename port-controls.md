# Port of the controls

Paths are from `packages/core/src/components` of the original. "No counterpart" gives the reason.

For all of them: the value, the reset, the first value and the cancel of a change are of the application, which gets the new value and takes it or not. The parts, the attributes, the controllers, the hidden inputs, the names of a form, the restore of a browser, the disabled `fieldset` and the generic types are of the DOM and have no counterpart. `ControlUse` in `form.blood` is `disabled` and `readOnly`.

## button

| Original | behave |
| --- | --- |
| `button/button.ts` | `button.blood`: `Button`, `ButtonOff`, `on_button`. |
| `button.ts`: the promise of a press | The events `Wait` and `Settle`. The application runs the action. |
| `button.ts`: text of a long action | `ButtonDone.Say`, one second after the start. The application says it with `Window.a11y_announce`. |
| `button.ts`: `type` submit and reset | No counterpart: the application sends the event to its `Form`. |
| `button.ts`: `aria-disabled` and `aria-busy` | `ui` takes the focus from a node with `ui.DISABLED`, and has no flag for a busy node. The text `said` says why the button does nothing. |

## checkbox and switch

| Original | behave |
| --- | --- |
| `checkbox/checkbox.ts` | `checkbox.blood`: `on_checkbox`. The three states are `Checked` of `form.blood`. |
| `checkbox/checkbox-group.ts` | `checkbox.blood`: `checkbox_group`, `checkbox_group_press`, `checkbox_group_press_all`, `checkbox_group_problem`. |
| `checkbox-group.ts`: checkboxes that join the group, their order in the page, the focus of the group | No counterpart: the application gives the entries, and each box is a node with its name. |
| A group in a group | `TreeData.check` of `tree_data.blood`. |
| `switch/switch.ts` | `switch.blood`: `on_switch`. |
| The role of a checkbox | `ui` has no such role. A box is a switch for a screen reader, as in the kit of `ui`, and `Part` is a text. |

## radio and rating

| Original | behave |
| --- | --- |
| `radio/radio.ts`, `radio/radio-api.ts` | `radio.blood`: `Radio`, `RadioRule`, `on_radio`. |
| `radio-api.ts`: radios in a toolbar | No counterpart here: the application gives the toolbar and its entries one `Roving`. |
| `radio-api.ts`, `radio-parts.ts`: indicator that goes away with a motion | `presence.blood`. |
| `radio/radio-parts.ts`, `radio/radio-generic.ts` | No counterpart: the parts, the attributes and the types. |
| `rating/rating.ts` | `rating.blood`: `Rating`, `RatingRule`, `rating_fill`, `on_rating`. `RatingRule.parts` is the number of scores of a star, thus 2 for a step of 0.5. |

## slider

| Original | behave |
| --- | --- |
| `slider/slider-values.ts` | `slider.blood`: `SliderRule.ends`, `moved`, `fit`, `part`, and private functions for the press. |
| `slider/slider-api.ts` | `slider.blood`: `Slider.hear`, `on_slider`. |
| `slider-api.ts`: adjustment of a screen reader through the native input | No counterpart: `ui` has no such input. The node has the range for a screen reader. |
| `slider/slider.ts`: format of the value | `format_number` and `format_number_range` of `number_text.blood`, with `NumberStyle.for_step`. |
| `slider/slider.ts`: place of a thumb and of the filled part | `SliderRule.part`, `SliderRule.filled` and `slide_at` of `slide.blood`. A mark has its place with `SliderRule.part`: the original has no part for marks. |
| `slider/slider-edge.ts`, `slider/slider-style.ts`, `slider/slider-generic.ts` | No counterpart: rules of CSS and types. |
| Each thumb as a stop of `Tab` | The slider is one node. `Tab` goes from thumb to thumb and then out, but it comes in at the thumb that moved last. |
| Escape in a drag | It also takes back the keys that were down at the press. |

## progress, meter, separator, label and avatar

| Original | behave |
| --- | --- |
| `progress/progress.ts` | `progress.blood`: `progress_status`. The bar is `gauge_part` and `on_gauge` of `gauge.blood`. |
| `meter/meter.ts` | `gauge.blood`: `gauge_part`, `on_gauge`. |
| `separator/separator.ts` | No counterpart: it is only a role. `ui` has no separator for a screen reader, thus the line is a `rect` with `View.decorative`. |
| `label/label.ts` | No counterpart: it finds the control of a text in the page. The name is a parameter of each `on_x`. A text that must press its control goes in the node of the control. |
| `avatar/avatar.ts` | `avatar.blood`: `Avatar`. The pictures have numbers, thus a late result of an old one does nothing. |
| `avatar/image-status.ts` | No counterpart: it reads an `<img>`. The application loads the picture. |
| Initials of a name | The original takes them as a text of the application, and so does this one. |

## color-picker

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

## file-input

| Original | behave |
| --- | --- |
| `file-input/file-input.ts`, `file-input/file-input-api.ts` | `file_input.blood`: `FileInput`, `FileInputRule.add`, `on_file_list`. The button that opens the dialog is `on_button`. |
| `file-input-api.ts`: `describeChange` | No counterpart: it is a text. `FileInputAdd` has the numbers for it. |
| `file-input-api.ts`: keys of files, files of the hidden input, `capture`, `directory` | No counterpart: they are of the browser. A file has its place, and the dialog is of the application. |
| `file-input/file-input-dropzone.ts` | `FileInputEvent.Over` and `Out`, and `FileInputRule.add` for a drop or a paste. `ui` 0.0.27 does not deliver a drag of files, thus the events come from the host of the application. |
| `file-input/file-drop.ts` | No counterpart: it reads the drag, the folders and the clipboard of a browser. `ui` gives only the text of a clipboard. |

## image-cropper

| Original | behave |
| --- | --- |
| `image-cropper/image-cropper.ts`, `image-cropper/image-cropper-api.ts` | `image_cropper.blood`: `ImageCropper`, `on_crop`. |
| `image-cropper-api.ts`: load of the image, and its error | The application loads the image, and then takes `CropRule.start`. |
| `image-cropper-api.ts`: two fingers | No counterpart: `ui` has one pointer on the desktop. |
| `image-cropper/image-cropper-geometry.ts` | `crop_rule.blood`: `CropRule`, `CropLayout`. The region never goes out of the image when it goes to whole pixels. |
| `image-cropper/image-cropper-parts.ts` | `on_crop` for the region, its handles and the frame. The line of the zoom is `on_slider` with `CropEvent.ZoomTo` and `Rest`. The grid, the shape of a circle and the attributes are a look. |

## waterfall

| Original | behave |
| --- | --- |
| `waterfall/waterfall.ts`, `waterfall/waterfall-api.ts` | `waterfall.blood`: `Waterfall`, `on_waterfall`, on `TreeData`. |
| `waterfall-api.ts`: `visibleWaterfallRows` | `TreeData.visible` and `TreeData.level`. |
| `waterfall-api.ts`: a row that is not in the page yet | No counterpart: the focus is on the time line. `WaterfallDone.show` is the row to put in view. |
| `waterfall-api.ts`: all the rows open or closed | The application writes the list of the open spans. |
| `waterfall/waterfall-time.ts` | `waterfall_time.blood`: `WaterfallRange`, `WaterfallUnit`. The name of the unit is a text of the application. |
| The buttons of the zoom, in the example of the page | `WaterfallRange.zoomed`. |
