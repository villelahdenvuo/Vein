# Helping Vein

Vein was built and measured on one Mac, an M4 Pro. We do not know how fast it runs on others yet.

## Everybody: how fast is your Mac?

[Install Vein](README.md#install) and run

```sh
/Applications/Vein.app/Contents/Helpers/vein tune
```

It waits for the model, runs a short benchmark (20 seconds on an M4 Pro), and prints a line:

```
| Apple M4 Pro | 16 GPU cores | 48 GB | macOS 27.4 | Vein 0.1.0 | 107x on the GPU alone | 293x with 36 layers on the Neural Engine |
```

Paste it into the [discussion](https://github.com/AidenGeunGeun/Vein/discussions) so it can go into [the table](docs/macs.md). A line that
says `wrong text` is the most useful: it has found a bug.

## Better settings for your chip

Vein begins on every chip with settings from [`engine/chips.blood`](engine/chips.blood), most of them only arithmetic
([how](docs/macs.md#what-vein-begins-with)). A coding agent on such a Mac can find better ones without building anything: `vein tune --help` says
how to race settings against those in use (`try`) and how to put better ones to use (`keep`). `keep` writes the row for the table to a file and
names it as `entry`. Put it in the place of your chip's row and open a pull request with the output of `keep`. The Mac need not be at rest,
because the two take turns. Only when the turns of one side differ by more than a tenth, race again later.

## Reporting a fault

Open an [issue](https://github.com/AidenGeunGeun/Vein/issues) with your version of Vein, your Mac and its macOS, what you did, what happened,
and the error as Vein words it. Never attach the recording or its transcript.

## Building

Open Xcode once, then follow [Build it](README.md#build-it) in the README. If `xcodebuild` asks for Xcode, run
`sudo xcode-select -s /Applications/Xcode.app`. `make` finds Blood by itself; to call `blood` yourself, put it on your PATH:

```sh
export PATH="$HOME/.blood/bin:$PATH"
```

Blood moves fast and breaks compatibility, so `workspace.blood` pins its version. `blood` fetches that one automatically.

| Command | Purpose |
|---|---|
| `make app` | `build/Vein.app`, and its command at `build/bin/vein` |
| `make` | `build/vein`, the standalone engine, with all kernels in `build/vein.metallib` |
| `make quick` | **the quick checks, for every edit**: 10 s |
| `make full` | **the long checks, only before a release**: 2 min |
| `make app UPDATES=app/Updates.plist` | the app as it is released, with Sparkle: only that one updates itself, and it needs a Developer ID |
| `make person` | `build/bin/person`, which uses [the window](#changing-the-window) as a person does |

### Two kinds of checks

**`make quick`** checks, lints and runs the quick tests. They need the GPU, not the model. Before you send a change, also run all tests of the part you
changed: `blood test app`, `blood test record` or `blood test engine`, at most 25 s. A test that takes longer than about 2 s gets `@tag("slow")` and
stays out of `make quick`.

**`make full`** runs every test, then a hundred clips each of four speech sets and the test clip, and prints the error rates and the speed beside those of
the release before (`bench/releases.jsonl`). It needs the model and the sets, fetched once into `speech/`, which git ignores:

```sh
PYTHONPATH=tools uv run --project tools python -m eval.speech speech fleurs-ko-test fleurs-en-test hike lecture-test
```

### Trying it

The standalone engine uses the model downloaded by the app. `build/bin/vein status` starts the app without a window (with a note until the
model is ready), and `build/bin/vein quit` stops it. The model comes with a nine-minute Korean and English test clip:

```sh
make
build/vein transcribe ~/Library/Application\ Support/Vein/model/clip.flac
build/vein transcribe ~/Library/Application\ Support/Vein/model/clip.flac --timing
```

`--timing` answers in JSON, with how long it took ([all formats](docs/engine-command.md)). `--layers 36` also encodes on the Neural Engine. For a single file under
70 s it skips opening the installed encoder ([why](docs/metal-kernels.md#the-neural-engine)). Name its folder with `--neural` to open it anyway.

Without a certificate, `make app` signs ad hoc, and macOS asks for recording permission again after every build
([details](docs/macos-audio.md#signing)).

## Making it faster

| Location | Purpose |
|---|---|
| `engine/encoder/*.metal`, `engine/decoder/*.metal` | Metal kernels (most time goes into `engine/encoder/multiply.metal`) |
| `engine/encoder/encoder.blood`, `engine/decoder/decoder.blood` | kernel dispatch order |
| `engine/schedule/schedule.blood` | how long recordings split over the GPU and Neural Engine |
| `engine/chips.blood` | settings to begin with on every chip |
| `tools/coreml` | Neural Engine layers |

Read [docs/metal-kernels.md](docs/metal-kernels.md) first. It covers the chip's limits, what was tried and what did not help. Two small programs show
where the time goes: `blood build vein_measure.main -o build/vein-measure` unit by unit, and `blood build decoder_measure.main -o build/decoder-measure`
in the decoder.

**Most wanted: numbers from M5 and M6 GPUs, and int8 inputs there.** Vein has
[a kernel for their matrix hardware](docs/metal-kernels.md#the-second-kernel-for-m5-and-m6), written without one. Time it on yours:

```sh
for kernel in simdgroups tensor32 tensor64 simdgroups tensor32 tensor64; do
  build/vein transcribe --timing --multiply $kernel ~/Library/Application\ Support/Vein/model/clip.flac >> $kernel.json
done
```

The kernel multiplies fp16 inputs by int8 weights. Int8 by int8 is about twice as fast there
([numbers](docs/evidence.md#matrix-hardware-in-the-gpus-of-m5-and-m6)), so the missing piece is a form with int8 inputs too. Half of
the matrices on the Neural Engine already have them, through Core ML, at
[nearly the same error rate](docs/evidence.md#five-sections-and-the-form-for-m1-to-m3-2026-12-25). `matmul2d` still runs on older
chips without the speedup, so any Mac can check the text.

### Is it faster?

A busy Mac never measures the same twice, so the old and new builds take turns. Keep the old build before you change a kernel:

```sh
make && mkdir -p ../before && cp build/vein build/vein.metallib ../before/
```

After the change:

```sh
make && bench/compare.py ../before build
```

This transcribes the clip eight times per build on the GPU alone, printing each turn's delta and then the median, min and max. The encoder
and decoder overlap, so their times add up to more than the total. On our Mac, a build against itself stayed within 1% in one
run and came out 6% faster in another, whose single turns differed by −33 to +24%. When single turns differ that much, run it again before you
believe a small change. Paste the output into your pull request.

### Is it still right?

Sums in a different order round differently, so a few words may change. That is fine. What counts is the error rate on known speech, here
382 Korean clips ([uv](https://docs.astral.sh/uv/) runs the Python):

```sh
export PYTHONPATH=tools
uv run --project tools python -m eval.speech speech fleurs-ko-test
for build in ../before build; do
  $build/vein transcribe speech/fleurs-ko-test/*.wav \
    --language ko --mode verbatim --timing > $build/korean.jsonl
done
uv run --project tools python -m eval.score speech/fleurs-ko-test \
  ../before/korean.jsonl build/korean.jsonl
```

These are bugs, however small they look:

- **The same build gives different text for the same audio.** Two threads write to one address, like an edge tile added by two simdgroups.
- **A clip's text depends on the rest of the batch.** State leaks from one clip into another.
- **NaN, repeating loops or empty output.** fp16 tops out at 65,504, and one encoder channel hits 32,400
  ([more traps](docs/metal-kernels.md#accuracy-traps)).

## Changing the window

Tests don't tell you what it is like to use Vein. With `person` you, or a coding agent, sit in front of a Mac that has never seen it:

```sh
make person
build/bin/person start --new --network 100   # `--help` has all that a person can do
build/bin/person watch 10                    # each answer has the path of a picture
build/bin/person release 0.2.0               # a newer Vein comes out
build/bin/person stop
PERSON=2 build/bin/person start              # a second one beside it
```

Microphones come and go with `plug` and `unplug`, `lid` closes the Mac beside another screen, and `deafen` lets the capture of its sound die.

It is the app of `make app`, unchanged, and time passes as it does for people. The Mac around it is pretended: its home, the download, the
microphone, what the Mac plays, the clipboard, the other apps and the questions of macOS. The window lies below your desktop picture, and a
sandbox keeps Vein from your sound, your permissions, the network and your own home. It needs the model of the installed Vein. Without
`--new`, Vein has been used before and has three recordings.

What it doesn't show as it is: the menus and the questions of macOS are drawn after the real ones, there is no Dock and no full screen, and
with `--chip` Vein names another chip but stays as fast as on yours. A newer Vein is the same one with another number. If your change makes
Vein call something new of macOS, such as another way to play a sound, pretend that in [`tools/person/mac.m`](tools/person/mac.m) too. Until
then the sandbox lets it fail.

## Releasing

Raise `CFBundleShortVersionString` in `app/Info.plist` and run `make full`. If its numbers are as good as those of the release before, keep them
(`python -m eval.full speech --keep`, as in the `Makefile`), push main, and run `tools/release.sh draft`. It builds, signs, notarizes and checks the
image and the signed feed `appcast.xml`, and makes a draft of the release with both. Without `draft` it uploads nothing, so you can try the image
first. **Publish** is what sends it to people: every Vein looks into the latest release once a day, so no release may be without its `appcast.xml`.

The private key for updates exists once and must have a copy elsewhere: without it, no installed Vein takes another update.

## Sending code

- One change per pull request, checked with the commands above. Open an issue first for large changes.
- `blood guide` and `blood guide list` are Blood's manual, and [docs/blood.md](docs/blood.md) lists what surprised us.
- The window has almost no words, on purpose. If a button needs an explaining sentence, the button is wrong.
- Python: in `tools`, `uv run ruff format . ../bench`, `uv run ruff check . ../bench` and `uv run basedpyright`. `tools/coreml` has its own
  environment, so run the last one there too.
- No recordings or transcripts of real people.

[Issues](https://github.com/AidenGeunGeun/Vein/issues) have what is open, [docs/why.md](docs/why.md) why Vein is built this way, and
[tools/pack/model-page.md](tools/pack/model-page.md) how the model is made.
