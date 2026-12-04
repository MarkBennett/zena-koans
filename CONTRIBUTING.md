# Adding koans

`koans/path_to_enlightenment.zena` runs the suites in its `path` list in order. It stops running files at the first failing koan, so a later quest can't hang the run, and only counts the koans after it.

## The path

One folder per stage, numbered, with numbered files inside: `koans/01_values/04_numbers.zena`. Zena is a wandering guest, true to *xenia*, who meets well-known legends on the way. Keep to stories most developers know. Each file's first comment sets the scene and gives one brief, true fun fact about its myth or history.

Each stage has a guide, the character Zena meets there, drawn in ASCII art in `koans/NN_stage/guide.zena`: Athena's owl for stage 1. Each koan file exports `says`, the guide's line while the learner works on it, and the runner shows it in a speech balloon, with praise once a koan is done. The guide's `farewell` ends the stage. Keep the art under about 10 columns and the lines plain, so the screen fits a phone. `koans/guide.zena` draws it all.

| Stage | Covers | Where Zena is |
| :-- | :-- | :-- |
| 1 values | asserts, `let` / `var`, booleans, numbers, `i64`, strings | Athens, with Athena's owl |
| 2 control flow | `if` as an expression, `while`, `for … in`, ranges, `break`, blocks as values | Sisyphus, Hercules |
| 3 functions | declarations, arrow functions, closures, functions as values, recursion and `tail return` | Hermes, Pandora's box |
| 4 collections | arrays, `GrowableArray`, `map` / `filter` / `fold`, maps and sets | Odysseus's ships |
| 5 your own data | records, tuples, destructuring, value equality | Atlas's map |
| 6 choices | enums, `match` instead of `switch`, `null`, `??`, `if let` | the Sphinx, the Oracle |
| 7 classes | fields, methods, interfaces, inheritance, extensions | Asgard: Thor, Loki, Odin's ravens |
| 8 sealed classes | variants that `match` must cover | the three Fates: `Spin`, `Measure`, `Cut` |
| 9 errors | `throw`, `try` / `catch`, contracts | Icarus |
| 10 parsing text | lines and blocks, `parseI32`, characters, `zena:regex` | Thoth, the Rosetta Stone |
| 11 grids and search | grids, neighbours, BFS, memoisation | the Labyrinth, Ariadne's thread |
| 12 programs | `main`, reading `input.txt` with `zena:fs` | home to Ithaca |
| 13 send-off | where to go next, and writing your own koans | Maui waves her on |

Stage 1 is written. Later, on demand: generics in depth; imports and packages (relative, `zena:` and `package/library` imports, and the `zena-package.json` name a package imports itself by); mixins and decorators; async; and resources and the host.

## Writing a lesson

1. Write `koans/NN_stage/NN_topic.zena`: 4–7 koans that take 15–20 minutes, a first comment that sets the scene, and links to the zena-lang.dev pages it covers.
2. Name each koan for what it shows. Leave arithmetic easy: the koan is about Zena, not sums.
3. Give each blank the type it needs, from `koans/blank.zena`: `__i32()`, `__i64()`, `__f32()`, `__f64()`, `__bool()`, `__str()`, or `__<T>()` for anything else.
4. Where Zena differs from JavaScript, TypeScript, Python or C#, give the difference its own koan with a `// Why:` comment: the designer's reason, and the comparison.
5. Export `says`, the guide's line for the file, and add the file to its stage's `lessons` in `koans/path_to_enlightenment.zena`. A new stage needs a `guide.zena` and an entry in `path`.

A stage ends with a two-part quest, `NN_quest_name.zena` and `NN_quest_name_2.zena`: an Advent of Code-style puzzle with its input inline. The koans come first; the functions to write sit below them as stubs that throw, each with a doc comment. Check results with `gives` from `koans/gives.zena`, so a wrong answer shows its value. Koans import with relative paths.

## Checking it

The koans target the latest Zena release, named in the README. Check everything with that release, never a build of Zena's `main`. When a new release ships, rerun the solved copy on it, fix what changed, and update the version in the README.

1. Probe each fact with the release's compiler before writing a koan about it.
2. Copy the repo outside it, replace every blank (outside comments) and every stub with an answer, and run `zena run koans/path_to_enlightenment.zena` there until the guide's farewell shows every koan done. The answers stay out of this repo.
3. Run `zena fmt -w` on each changed file, then `zena lint` on them.

The course stays editor-agnostic: no editor-specific tips.

## Gotchas

- A generic blank names its type: a bare `__()` crashes the compiler (`zir unsupported: method argument type @closure_impl…`).
- `equal` is generic, so a big literal answer for an `i64` blank is read as an `i32` and doesn't compile: write `equal<i64>(…)`.
- `true || false`, or `||` on `let` literals, types as `true | false`, which a `boolean` blank can't match: annotate the operands `: boolean`.
- `/` on two `i32`s gives `f32` in 0.0.2-preview.1, though the docs say `f64`: give the result a type, `let half: f64 = 7 / 2`.
- `__LOCATION__` is `null` in the CLI, so a failure has no file and line; the koan's name is how the learner finds it.
- `equal` on two arrays compares identity; ask about `contentEquals` or an element instead.
- The compiler rejects a record field that a later spread replaces: `{x: 99, ...start}`.
- Strings have no `\x1b` or `\u{…}` escapes, so `koans/guide.zena` holds a raw escape character for its colours.
- The formatter breaks a long `if` expression mid-condition; keep `if` expressions short, or name the parts first.
- Without `--verbose`, `zena test` hides a passing run's output, so the stage's farewell needs it.
- `main`'s return value isn't the exit status; the runner calls `exit` from `zena:cli`.
