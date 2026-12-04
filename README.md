# Zena Koans

Learn [Zena](https://zena-lang.dev) one small step at a time. Each koan is a tiny test with a blank in it. You fill in the blank, save, and the next koan appears. You don't need to have programmed before.

## Get started

1. Install Zena by following https://zena-lang.dev/guide/install. Check it worked:

   ```sh
   zena --version
   ```

2. Download the koans and run them:

   ```sh
   git clone https://tangled.org/markbennett.ca/zena-koans
   cd zena-koans
   zena test --watch
   ```

   `--watch` keeps it running: each time you save a file, it checks your answers again. Press Ctrl+C to stop.

## Solving a koan

`zena test` shows the next koan to solve:

```
The next koan, about_asserts.zena > isTrue passes when given true
  fill in the blank
Meditate on it. 0 of 42 koans done.
```

Open the file it names, `koans/about_asserts.zena`, and find the koan by its name. You'll see a blank:

```zena
isTrue(__<boolean>());
```

`__<boolean>()` is the blank. The word inside `<…>` is the kind of value that goes there: `boolean` is `true` or `false`, `i32` is a whole number, `String` is text in quotes. Replace the whole blank with your answer and save:

```zena
isTrue(true);
```

If you're stuck, the top of each koan file links to the page of the Zena docs that explains it. Wrong answers are fine: they're how koans teach.

The koans in `about_numbers.zena` onwards ask about the code in `src/fuel.zena`. Read it as you go.

## An editor that knows Zena

Any text editor works. One that runs Zena's language server shows mistakes as you type and suggests what comes next: see https://zena-lang.dev/reference/language-server/.

## Thanks

The idea comes from [Ruby Koans](https://github.com/edgecase/ruby_koans) by Jim Weirich and Joe O'Brien. The fuel puzzle comes from [Advent of Code 2019, day 1](https://adventofcode.com/2019/day/1).
