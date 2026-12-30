# Port of the inputs, the calendars and the fields

Paths are from `packages/core/src/components` of the original. "No counterpart" gives the reason. The value of each component belongs to the application, thus the controllers, the reasons of a change, `details.cancel()`, `defaultValue`, the reset of a form, the hidden inputs and the attributes have no counterpart in any of them. To refuse a change, the application does not take it.

## calendar

| Original | behave |
| --- | --- |
| `calendar/calendar.ts` | `calendar.blood`: `CalendarRules`, `CalendarEvent`, `CalendarDone`, `on_calendar`. |
| `calendar/calendar-model.ts` | `calendar_model.blood`: see `port-data.md`. |
| `calendar/calendar-api.ts`: selection, range in progress, months, limits | `calendar.blood`: `Calendar.hear`, `Calendar.stop`, `Calendar.turn`, `Calendar.show`, `CalendarRules.takes`. |
| `calendar-api.ts`: state of a day, weeks, heading | `Calendar.day`, `Calendar.weeks`, `Calendar.heading`. The names of the days of the week are `weekday_names`. |
| `calendar-api.ts`: selects of the month and of the year | `Calendar.month_entries`, `Calendar.years`, and the events `Month` and `Year`. The list is a select of the application. |
| `calendar-api.ts`: focus of each cell, focus recovery, a focus that the application refuses | No counterpart: the calendar is one node, and a function says which cell is at a place. |
| `calendar-api.ts`: a press on a day out of the limits keeps the focus where it was | The day with the focus does not change, but the calendar gets the focus. In `ui` a press always moves the focus to its node. |
| `calendar-api.ts`: caches, today read on the client | No counterpart: there is no server, and today is a parameter. |

## date-input

| Original | behave |
| --- | --- |
| `date-input/date-input.ts` | `date_input.blood`: `DateInput`, `DateInputRules`, `date_field`. |
| `date-input/time-input.ts` | `date_input.blood`: `TIME_INPUT`, the shape of an input without a date. |
| `date-input/date-input-model.ts` | `date_segments.blood`: see `port-data.md`. |
| `date-input/date-input-api.ts` | `date_segments.blood` for the edits; `date_input.blood`: `DateInput.problem`, `date_part_at` (the part nearest to a press). |
| `date-input-api.ts`: text that an input method writes in a part | `text_catcher.blood`: the field of `ui` gives only the complete text. |
| `date-input/date-input-parts.ts` | `date_field`. The control is one node with one name, and `Tab` goes from part to part in it. The original has one input for each part, thus a screen reader here says the full date and not the name of a part. |

## date-picker

| Original | behave |
| --- | --- |
| `date-picker/date-picker.ts` | `date_picker.blood`: `DatePicker`, `DatePickerRules`, `DatePickerEvent`, `DatePickerDone`. |
| `date-picker/date-picker-api.ts` | `date_picker.blood`: `DatePicker.hear`, `DatePicker.text`, `DatePicker.is_bad`, `DatePicker.problem`, `DatePicker.follow`. |
| `date-picker-api.ts`: a text that is not a day, and then a press on the selected day or on the start of a new range | The text goes away. In the original it stays over the value. |
| `date-picker/date-picker-parts.ts`: inputs, clear, presets | `date_picker_field`, and the events `Clear` and `Preset`. `CalendarRules.takes` says if a preset is on. |
| `date-picker-parts.ts`: trigger, content, sheet | `popup.blood`: `on_popup`, `PopupKind.Popover`; `position.blood`; `sheet.blood`. The application draws the window. |
| `date-picker-parts.ts`: hint | `Locale.placeholder`. |

## number-input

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

## otp-input

| Original | behave |
| --- | --- |
| `otp-input/otp-input.ts` | `otp_input.blood`: `OtpInputRules`, `OtpInput.slots`, `otp_field`. |
| `otp-input/otp-input-model.ts` | `otp_model.blood`: see `port-data.md`. |
| `otp-input/otp-input-api.ts` | `otp_input.blood`: `OtpInput.hear`, `OtpInputRules.clean`, `OtpInputRules.problem`. The real field over the slots is `text_catcher.blood`. |
| `otp-input-api.ts`: undo of the browser | `Undo`, because the text field of a control that draws its own text has no history. |
| `otp-input-api.ts`: badges of password managers, automatic fill | No counterpart: they are of a browser. |
| `otp-input/otp-input-style.ts` | No counterpart: styles that hide an HTML input. |

## password-input and input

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

## field and label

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

## Limits

- A label is a stop of `Tab`, because in `ui` each node that hears a press is one. For a control that takes the focus, `Tab` goes past its label, but Shift with `Tab` stops on it.
- `ui` does not tell when the caret moves with a key or a press. After the button of a password, the caret is where the last edit was.
- While an input method composes, a hidden password shows the text of the input method.
