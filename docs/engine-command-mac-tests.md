# Does the engine's command work on a real Mac?

These are the steps that could not run on Linux, where [the command's](engine-command.md) formats, errors, subtitles and `--background` were
written. They need an Apple Silicon Mac with Vein installed and its model downloaded, and Xcode for `make`.

**Run `build/vein` from one fixed path only, and don't copy it.** macOS keeps [a hidden copy](metal-kernels.md#the-neural-engine) of 1.6 GB for every
new path of a program that opens the Neural Engine's encoder. The commands below use the GPU alone and make none. Only `--layers` above 0 can.

Keep the recordings and their transcripts out of the repository.

## 1. Build, and run the tests

All should pass.

```sh
cd ~/Vein   # the one fixed clone
git fetch origin claude/pensive-hamilton-8ctxaj && git checkout claude/pensive-hamilton-8ctxaj
export PATH="$HOME/.blood/bin:$PATH"
make && make quick && blood test engine
ES=/full/path/spanish.m4a; EN=/full/path/english.m4a; FI=/full/path/finnish.m4a
```

## 2. Word times

Pick five words, early, in the middle and late, and jump to their `start` in a player. Each should begin there. `unknown_language` should be
`false` for both files.

```sh
build/vein transcribe --format json --language es "$ES" | tee /tmp/es.json | jq '{unknown_language, cut, words: .words[:20]}'
build/vein transcribe --format json --language en "$EN" | tee /tmp/en.json | jq '{unknown_language, cut, words: .words[-20:]}'
```

## 3. Subtitles

Load each file in VLC or IINA. The text should follow the speech to the end, with at most 2 lines and no overlapping cues. `ñ`, `¿` and accents
should look right.

```sh
build/vein transcribe --format srt --language es "$ES" > /tmp/es.srt
build/vein transcribe --format vtt --language en "$EN" > /tmp/en.vtt
```

## 4. An unknown language

Write down the flag and how many parts were cut. For Finnish, `false` with wrong text is
[the known limit](evidence.md#languages-that-the-model-does-not-know-2026-12-24), not a bug. The second command should print
`"kind":"no_such_language"` and exit 1. To see `true`, try a longer Russian or Czech file.

```sh
build/vein transcribe --format json "$FI" | jq '{unknown_language, cut: (.cut|length), parts: (.sure|length), text: .text[:300]}'
build/vein transcribe --format json --language fi "$FI"; echo "exit $?"
```

## 5. Bad files on standard input

Six lines should come, in this order: the Spanish answer, `no_such_file`, an error for the text file (`unknown_kind` or `unreadable_sound`),
`bad_request`, the English answer, the Finnish answer. The exit status should be 0, and the three answers should have `words` and `unknown_language`.

```sh
echo "not sound" > /tmp/bad.txt
printf 'es\tclean\t%s\nauto\tclean\t/tmp/missing.m4a\nauto\tclean\t/tmp/bad.txt\nnonsense\nen\tclean\t%s\nauto\tclean\t%s\n' "$ES" "$EN" "$FI" \
  | build/vein transcribe --format json > /tmp/all.jsonl; echo "exit $?"
jq -c '{file, path, kind, unknown_language, words: (.words|length)}' /tmp/all.jsonl
```

## 6. Background

Use a file of 30 minutes or more. While the second command runs, `PRI` should be very low (about 4), and scrolling and video in other apps should
stay smooth. Compare the two times. The texts should be the same.

```sh
LONG=/full/path/long.m4a
time build/vein transcribe "$LONG" > /tmp/normal.txt
time build/vein transcribe --background "$LONG" > /tmp/background.txt
ps -M -p "$(pgrep -f 'build/vein transcribe --background')"   # in a second terminal, while it runs
diff /tmp/normal.txt /tmp/background.txt && echo same
```
