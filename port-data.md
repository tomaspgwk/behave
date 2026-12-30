# Port of the data models

Paths are from `packages/core/src` of the original. "No counterpart" gives the reason.

## foundation/number

| Original | behave |
| --- | --- |
| `number.ts`, `index.ts` | No counterpart: they only export the other files. |
| `steps.ts` | `number.blood`: `NumberRange`, `NumberMove`, `NumberScrub`, `decimals_of`, `round_to`, `wrap_number`. The snap points are parameters and not a part of the range, so that the range is `Copy`. |
| `steps.ts`: `roundTo` | `round_to` rounds the decimal digits that a person reads, thus 1.005 gives 1.01. `toFixed` rounds the binary value and gives 1.00. |
| `scale.ts` | `number.blood`: `fraction_of`, `value_at`, `NumberScale`. A scale of the application has no variant: give `fraction_of` the three numbers after its function, with `.Linear`. |
| `keys.ts` | `number.blood`: `number_key`. It answers nothing with Ctrl or Command, a check that the original leaves to each caller. A key of an input method does not come as a key in `ui`. |
| `format.ts` | `number_text.blood`: `NumberStyle`, `format_number`, `number_parts`, `format_number_range`, `NumberStyle.for_step`. There is no `Intl`: `Locale` has the marks, and the style has the text of the unit. |
| `format.ts`: format function, compact and scientific notation, names of units and currencies, words for a number | No counterpart: they need the data of `Intl`. The application formats these. |
| `format.ts`: `numberFormatter` and its cache | No counterpart: there is no formatter object to make. |
| `parse.ts`: `parseNumber`, `isPartialNumber` | `number_text.blood`: `parse_number`, `is_partial_number`. |
| `parse.ts`: `parseRange` | No counterpart: it reads the text that a range sends in an HTML form. |

## foundation/date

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

## foundation/color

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

## foundation/text and foundation/kernel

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

## foundation/forms

| Original | behave |
| --- | --- |
| `form.ts`: order of the first invalid control, reset, component validity | `form.blood`: `Form`, `FormCheck`, `FormProblem`. |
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

## foundation/image

| Original | behave |
| --- | --- |
| `crop.ts`: size, turn, mirrors and name | `crop.blood`: `Crop.size`, `Crop.map`, `crop_name`. |
| `crop.ts`: load, draw and encode, the circle | No counterpart: it is work with pixels, and the state has no input or output. The application draws with `CropMap`, and a circle is the ellipse of the result. |
| `image.ts`, `index.ts` | No counterpart: they only export the other files. |

## Models of components

| Original | behave |
| --- | --- |
| `components/calendar/calendar-model.ts` | `calendar_model.blood`: `DateMatch`, `DateSpan`, `DateRangeRules`, `DateRangePick`, `calendar_key`, `month_to_show`, `CalendarGrid`, `months_span`, `toggle_date`. |
| `calendar-model.ts`: `normalizeValue`, `selectedDates`, `isISOMonth` | No counterpart: the types do not permit a value with a wrong form. A month is the date of its first day. |
| `components/date-input/date-input-model.ts` | `date_segments.blood`: `SegmentShape`, `DateValue`, `DateFields`, `DateSegment`, `DateSegments.parts`. |
| `components/date-input/date-input-api.ts`: text, Backspace, paste, focus from part to part | `date_segments.blood`: `DateSegments.hear`, `date_segment_key`. |
| `date-input-api.ts`: `problemOf` | `DateValue.problem` and `DateSegments.is_partial`. The days that nobody can select are `is_date_in`. |
| `components/otp-input/otp-input-model.ts` | `otp_model.blood`: `OtpPattern`, `otp_code`, `otp_insert`, `otp_erase`, `otp_focus`, `otp_press`, `otp_key`, `otp_slots`. |
| `otp-input-model.ts`: regular expression as a pattern | `OtpPattern.Only` with the characters. There are no regular expressions in the standard library. |
| `otp-input-model.ts`: `slotSelection` | No counterpart: it corrects the caret of a native input. Here `otp_key` and `otp_press` make each selection. |
| `otp-input-model.ts`: `patternAttribute`, `inputModeFor` | No counterpart: attributes of an HTML input. |
| `components/pagination/pagination-range.ts` | `pagination.blood`: `page_range`, `clamp_page`, `page_count`. |
