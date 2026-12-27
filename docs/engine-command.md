# How does another program use the engine?

Through `build/vein transcribe`, which `make` builds. It needs the model that the app has downloaded and `build/vein.metallib` beside it, but not
the app itself: it leaves the app, its library and its socket alone. `build/vein transcribe --help` has all options.

```sh
build/vein transcribe --format json talk.m4a          # or --timing, the same
build/vein transcribe --format srt talk.m4a > talk.srt
printf 'auto\tclean\t/path/talk.m4a\n' | build/vein transcribe --format json
```

## Answers

- `text` (the default) and `json` print one line per file, in the order of the files. `srt` and `vtt` take one file and print its subtitles.
- `words` in the JSON has each word with its `start` and `end` in seconds, as a player counts them. A word has the space before it and the
  punctuation after it. The first word of a part has no space, so take the whole text from `text`.
- `cut` lists the parts, counted from 0, whose text the decoder had no room for. `sure` has a number for each part: how likely the
  model finds its text.
- `unknown_language` is true when at least one part in ten was cut. Then the model may not know the language: don't trust the text, use another tool.
  **False does not mean that it knows the language.** Finnish, Danish and Swedish recordings stayed under that limit
  ([measured](evidence.md#languages-that-the-model-does-not-know-2026-12-24)). With `text`, `srt` and `vtt` standard error says it.
- Output changes only add fields.

## One process for many files

Without files the command stays loaded and reads a line for each: `LANGUAGE<tab>MODE<tab>FILE`. The language is a code such as `es`, or
`auto`. The mode is `clean` or `verbatim`. Every line gets one line back, in the same order, with the same fields as for a named file. The
command ends when its input does, and exits 0 also where files failed.

## Errors

A file that fails gets a line `{"path": ..., "kind": ..., "message": ...}` in place of its answer, and the next one goes on. With `srt` and
`vtt` it goes to standard error. Named files of which one failed exit 1, and a wrong command exits 2.

| `kind` | Cause |
|---|---|
| `no_such_file`, `not_allowed`, `system` | macOS does not open the file |
| `unknown_kind` | macOS knows no such kind of file |
| `unreadable_sound` | the sound is damaged |
| `no_sound` | there is no sound in it |
| `incomplete_sound` | it breaks off. The app transcribes such a file as far as it goes, the engine does not |
| `no_such_language` | the model has no such code |
| `bad_request` | the line is not `LANGUAGE<tab>MODE<tab>FILE`. `path` is empty where the line has none |
| `engine_failed` | the GPU or the Neural Engine failed |

What concerns no single file, such as a missing model, ends the command with a sentence on standard error and exit status 1.

## Subtitles

`engine/cues.blood` makes them from the times of the words. A cue has at most 2 lines of 42 characters and 7 s. A new one begins after a
sentence, and after a pause of more than 0.6 s. It stays for 1 s at least, unless the next one begins. None overlaps the next. Sentences that begin at
the same moment share a cue.

## Beside other apps

`--background` gives the process macOS's lowest priority (`PRIO_DARWIN_BG`). Every thread then has the class `QOS_CLASS_BACKGROUND`,
whatever it asks for ([XNU](https://github.com/apple-oss-distributions/xnu/blob/main/osfmk/kern/thread_policy.c)), and files are read more slowly. How much slower
Vein gets, and whether macOS also puts its work on the GPU behind that of others, is not measured.

Run the command from one fixed path. With `--layers` it can open the Neural Engine's encoder, of which macOS keeps
[a hidden copy](metal-kernels.md#the-neural-engine) for every path. Without `--layers` it uses the GPU alone and makes none.
