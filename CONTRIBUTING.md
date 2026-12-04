# Adding koans

`koans/path_to_enlightenment.zena` runs the suites in its `path` list in order and stops at the first koan with a failure. A koan is a `test` with a blank, `__<T>()` from `koans/blank.zena`, where the answer goes.

1. Write `koans/about_<topic>.zena`, or `koans/project_<name>.zena` for a function the learner writes in `src/` (a stub that throws, with a doc comment saying what it does; check results with `gives` so a wrong answer shows its value): one idea per koan, a name that says what it checks, and a first line linking the zena-lang.dev page that covers it.
2. Add its suite to `path`, after the koans it builds on.
3. Copy the repo outside it, replace every blank with its answer and every stub with a solution, and run `zena run koans/path_to_enlightenment.zena` there until it prints "Enlightenment". The answers stay out of this repo.
4. Run `zena fmt -w` on each changed file, then `zena lint koans/*.zena src/*.zena`.

## Gotchas

- A blank names its type, `__<i32>()`: a bare `__()` crashes the compiler (`zir unsupported: method argument type @closure_impl…`).
- `__LOCATION__` is `null` in the CLI, so a failure has no file and line; the koan's name is how the learner finds it.
- `equal` on two arrays compares identity; ask about `contentEquals` or an element instead.
- The compiler rejects a field that a later spread replaces: `{x: 99, ...start}`.
- The runner runs only the files up to the first failure: a stub or a learner's half-written function can loop forever.
- `main`'s return value isn't the exit status; the runner calls `exit` from `zena:cli`.

## Still to come

- Tuples, case classes with `match`, null and `Option`.
- Functions, including recursion and `tail return`.
- Imports: relative (`./`), standard library (`zena:`) and package (`package/library`) specifiers, and the `zena-package.json` name a package imports itself by. Until then, koans import `src/` with relative paths (`../src/fuel.zena`), and this lesson comes late, once learners write code across files.
