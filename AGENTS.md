# Vein

A macOS app and engine, written in Blood, that transcribes speech with one model, Cohere Transcribe 2, on Apple Silicon.

## Where to look

- [docs/why.md](docs/why.md): what is decided, and why
- [docs/evidence.md](docs/evidence.md): every number we rely on, with its source
- [docs/metal-kernels.md](docs/metal-kernels.md): how to be fast on the GPU
- [docs/macs.md](docs/macs.md): how fast Vein is on other Macs
- [docs/blood.md](docs/blood.md): what Blood can and cannot do here
- [docs/macos-audio.md](docs/macos-audio.md): recording and permissions
- [docs/agent-interface.md](docs/agent-interface.md): the `vein` command
- [docs/engine-command.md](docs/engine-command.md): `build/vein`, the engine for other programs
- [CONTRIBUTING.md](CONTRIBUTING.md): building, checking, measuring, releasing
- [tools/pack/model-page.md](tools/pack/model-page.md): how the model is made

Each fact lives in one of these files.

## Commands

```sh
export PATH="$HOME/.blood/bin:$PATH"
make                 # build/vein, the engine
make app             # build/Vein.app, and its command as build/bin/vein
make person          # build/bin/person, a pretended Mac to use the app in
make quick           # 10 s: check, lint and the quick tests
blood test record    # all tests of one part: app, record or engine
make full            # 2 min: all tests, error rates and speed
```

## Rules

- Blood is not in your training data. Read `blood guide`, `blood guide list` and the
  [language skill](https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md) before you write any.
- `workspace.blood` pins the version of Blood. New versions break old code.
- Check with `make quick` while you work, with all tests of the part you changed when you are done, and with `make full` only before a release.
- Try an idea on a few minutes of sound, not on a whole speech set.
- Start the app and its command only inside `person`. Outside, they reach the Vein in use on this Mac, with its real recordings.
- After changing the window, use it in `person` as a person would ([how](CONTRIBUTING.md#changing-the-window)).
- Put as little text in the interface as possible. A sentence that explains something is a defect.
- Ask the person before you record on their Mac or trigger a permission prompt.
- Keep recordings and transcripts of real people out of the repository.
- Open the Neural Engine's encoder only from paths that did so before. macOS keeps a hidden copy of 1.6 GB for every new one
  ([how to delete it](docs/metal-kernels.md#the-neural-engine)).
- Compare speeds in alternating turns within one command, on the same Mac with the same sound. The Mac does not have to be quiet.
- After a kernel change, look for NaN, overflow and garbage, and judge by the error rate: rounding may change words. Large errors that differ
  between runs are a bug.

## Blood traps that corrupt silently

- Memory that only C or Metal still holds is freed after its last use in Blood, not at the end of the scope. Keep the owner alive with a
  `defer` that uses it.
- `x += f(mut x)` loses what `f` wrote to `x`.
- A struct parameter `s: S` of an `extern` function or a `@c_fn` is a pointer. `MTLSize`, `CGPoint` and similar need `move s: S`.
