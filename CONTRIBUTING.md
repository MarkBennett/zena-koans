# Adding koans

`koans/path_to_enlightenment.zena` runs the suites in its `path` list in order and stops at the first koan with a failure. A koan is a `test` with a blank, `__<T>()` from `koans/blank.zena`, where the answer goes.

1. Write `koans/about_<topic>.zena`: one idea per koan, a name that says what it checks, and a first line linking the zena-lang.dev page that covers it.
2. Add its suite to `path`, after the koans it builds on.
3. Copy the repo outside it, replace every blank with its answer, and run `zena run koans/path_to_enlightenment.zena` there until it prints "Enlightenment". The answers stay out of this repo.
4. Run `zena fmt -w` on each changed file, then `zena lint koans/*.zena src/*.zena`.

## Gotchas

- A blank names its type, `__<i32>()`: a bare `__()` crashes the compiler (`zir unsupported: method argument type @closure_impl…`).
- `__LOCATION__` is `null` in the CLI, so a failure has no file and line; the koan's name is how the learner finds it.
- `equal` on two arrays compares identity; ask about `contentEquals` or an element instead.
- The compiler rejects a field that a later spread replaces: `{x: 99, ...start}`.
- `main`'s return value isn't the exit status; the runner calls `exit` from `zena:cli`.
