# dunagef

dunagef is a small command-line program. It helps with a chore that people put off for years: getting something you have collected out of the place where it grew, and into a shape that you can keep, read and pass on. You start it from a terminal, tell it where to look, and it gives you plain output. It only reads the original, so a mistake costs you nothing more than another try.

The guide below is arranged by what you want to get done. First you put the program on your machine. Then you produce a first result, adjust the handful of choices that matter, and learn how a script can tell whether all went well. Towards the end there is a frank list of the things it will not do, which is worth a minute before you rely on it for something important, such as wiping an old computer or closing an account that you no longer intend to use again.

## What it handles

dunagef is a browser bookmark exporter written in Go. It turns the links saved in a profile into CSV, JSON or Markdown, and one handy feature serves a preview on a local port so you can inspect the tree first.

## Install

Setup amounts to one item called `dunagef`. Move it to a folder that your shell already searches and grant it the right to run. Compiling your own copy is fine too.

## Make a spreadsheet

```bash
dunagef --profile ./old-laptop-profile --format csv --out saved.csv
```

## Share one folder

```bash
dunagef --profile ./old-laptop-profile --folder "Trip planning" --out trip.md
```

## Settings

Put repeat values in `.dunagef.toml`.

- `--format` chooses `csv`, `json` or `markdown`.
- `--serve` shows the preview instead of writing.
- `--batch-size` handles entries in groups of at most 250 items.
- `--timeout` waits 20 seconds for a busy profile.
- `--port` sets the preview address, 26807 by default.

## Exit codes

```
0  ok
1  problems found
4  bad input
```

A `1` usually points at duplicates or blank addresses. The output is still written, so you can decide whether it matters.

## Example

```
title,folder,added
Ferry timetable,Trip planning,2026-05
Packing list,Trip planning,2026-05
Ferry timetable,Trip planning,2026-06
3 rows, 1 duplicate
```

## Limitations

Nothing is imported anywhere. You get a document, and loading it into another application is up to that application. The saved pages themselves are not downloaded, so a link that has gone dead stays dead in your copy.

A running application may hold its data open. Close it, or copy the profile folder and point the program at the copy. Links that exist only in an online account and were never synchronised to this disk cannot be seen.

Look over the output before sharing it. Internal wiki addresses, private documents and search queries have a way of ending up among saved links, and a friend asking for restaurant tips has no need for any of them. Check the row count against what you expected as well; a much smaller number usually means the wrong profile folder was chosen.

Think about who will read the result. For yourself, the full tree is fine. For a newcomer joining your team, a short folder of the pages you actually open each week is far more useful than a thousand lines of history. Make that folder first, tidy its titles so that they say what each page is for, and only then produce the document. Five minutes of pruning saves the reader an hour of guessing, and you may find that half of what you saved long ago has nothing to say any more. Repeat the exercise whenever the team's tools change, so the list does not quietly turn into a museum.

One last check costs a few seconds: open the finished document and follow three links from different folders.
