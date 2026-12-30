# Rules of behave

`behave` is the behavior of controls for the `ui` package of Blood, without a look. Much of it is a port of [Vercel UI SDK](https://github.com/vercel-labs/ui) (`packages/core`). `PORT.md` says where each part of the original is, or why it has no counterpart.

## Shape of a behavior

- One package and one flat namespace, `behave`. One file for each behavior, at most approximately 500 lines, in `snake_case`. The tests are in `<file>_tests.blood`.
- The public types start with the name of the behavior (`Select`, `SelectEvent`, `SelectDone`), because the namespace is flat.
- The state is a plain `struct` that the application owns: `@derive(Eq, std.Show)`, and `Copy` when it can. `X.hear(mut s, event, ...) -> XDone` applies one event. `XDone` says what the application must do: a new value, a message after a delay, the focus.
- A state has no input, no output and no clock. The time is a parameter `now_ms: u64`. A state that waits says when with `X.wakes_at(s) -> Option<u64>`.
- A function `on_x(mut v, s, ..., send: |XEvent| -> Msg)` puts the pointer, the keyboard and the description for a screen reader on a node, and sends the events. It says in its doc comment if it uses the open container or the node just closed.
- No colour, no font, no text, no size that is a look. The application draws. A text that a screen reader says is a parameter.
- The value belongs to the application. A behavior does not keep a copy of it: it gets it as a parameter and answers with the new one.
- A composite (list, menu, tabs, tree, grid) is one stop of `Tab`. Its state has the active entry, and the node with the focus gets the keys.
- The entries of a list are `[Entry]` (`entry.blood`). Do not write a second type for the same thing.
- A composite is one node with `on_x`. A function of the application, `at: |x, y| -> Option<u64>`, says which entry is at a place of it. The entries have no `on_click`. `ui` keeps only the first `on_input` of a node: to join two behaviors on one node, call their key functions (`list_key`, `roving_key`) from one handler.
- `priv` is private to the namespace, not to the file. The name of a private helper starts with the name of its file. A helper for the scenes of the tests is in `lists_stage_tests.blood`.
- A field of a public struct is never `priv`: with one, another package cannot create the struct, also not with `{}`. A field that is not for the application has no `pub`. A new state goes in `outside_tests.blood`.
- A function takes `rtl: bool` when left and right change with the direction of the text.

## Components

- A component (select, dialog, calendar) joins the parts of the base and adds only its own rules. It does not repeat what the base does. When a part of the base has a defect, correct it there, with a test.
- The state of a component contains the states of its parts, and one event wraps theirs. The application sends one message type for each component.
- The drawing function of a component, when there is one, takes the look as styles or as closures (`@inline`), and gives only the structure: nodes, order, layers, description.

## Port

- Port the behavior and its edge cases, not the code. The web has things that `ui` does not need: elements, attributes, events of the document, hydration, hidden inputs, controlled and uncontrolled, adapters. Leave them out, and write the reason in `PORT.md`.
- Read the source, its tests (`packages/core/test`) and its page in `apps/docs/content/docs`. The tests are the list of the edge cases. A case that applies here gets a test here.
- Do not invent a feature that the original does not have. Do not leave a stub or a TODO: a part that is not possible goes to `PORT.md` with its reason.
- Use the parts of `behave` before you write one: search for them first.

## Code

- Identifiers in English. Comments and docs in Simplified Technical English. The default is zero comments. A doc comment has one line, or two for a rule that the types do not show. No history, no reference to the session or to the original code.
- Never use an em dash or an en dash, in any file.
- Public members first, private ones at the end.
- `blood guide`, `blood guide std` and `blood show SYM` are the reference of the language. Known traps: a closure is second-class, thus a function that takes a body closure and calls it inside another needs `@inline`. `Vec.remove` and `Vec.pop` fail with `NotFound` (use `??`). A literal in a tuple needs its suffix (`1.0f32`). `assert` has no message. A borrow of a field during a `mut` call is refused: clone first. A closure of `on_input` starts with `{ move e => ... }`.
- A constant of the behavior (a delay, a distance) is a `const` with its unit in the name, and `pub` only when the application needs it.

## Tests

- Arrange, Act, Assert, with those three comments. The name of a test says a rule in English.
- Each state has unit tests, and each `on_x` has a test with `ui.Scene` and `ui.FakeShell` that uses the real pointer and the real keys.
- Each state with more than one mode has a model with `verify`: every order of its events, with invariants that say what must always or never be true. Each model has a second test with a broken rule (a flag in the model that turns off one line) that the check MUST catch. A model that passes without this proves nothing. `sort` and `split` in `behave_tests.blood` are the example.
- A model stays small: values in few steps, and less than approximately 200 000 states.

```sh
blood check .
nice blood test --release --timeout=120 -k <part of the name>
nice blood test --release --timeout=120
```

`--release` is necessary for the models. Run one `blood` at a time: the machine has other work. Do not set `BLOOD_CC`.
