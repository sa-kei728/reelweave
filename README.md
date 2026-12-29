# reelweave

[日本語](README.ja.md)

A set of tools for making videos that people want to watch out of recordings. Each feature has its own repository, so that they can be used alone or together.

> We are roughly settling the requirements. There is no code yet.

This repository has the overall architecture, the record of decisions, and the combinations of versions to use. The part that calls the features in order and makes one video is built here too.

- [Overall architecture](docs/architecture.md) (Japanese only)
- [Roadmap](docs/roadmap.md) (Japanese only)
- [Record of decisions](docs/decisions/0001-repositories.md) (Japanese only)

## Repositories

| Repository | Role | How it is built |
|---|---|---|
| reelweave | overall architecture, structure, and the part that connects | our own |
| [reelweave-core](https://github.com/sa-kei728/reelweave-core) | shared foundation | partly a wrapper of FFmpeg |
| [reelweave-signals](https://github.com/sa-kei728/reelweave-signals) | analysis of signals | our own. Transcription is a wrapper of an existing tool |
| [reelweave-cut](https://github.com/sa-kei728/reelweave-cut) | cuts | our own |
| [reelweave-script](https://github.com/sa-kei728/reelweave-script) | scripts | a wrapper of Claude Code |
| [reelweave-voice](https://github.com/sa-kei728/reelweave-voice) | tuning of the voice | a wrapper of VOICEVOX |
| [reelweave-screen](https://github.com/sa-kei728/reelweave-screen) | layout and compositing | layout and effects are our own. Compositing is a wrapper of FFmpeg |
| [reelweave-encode](https://github.com/sa-kei728/reelweave-encode) | encoding | a wrapper of FFmpeg |
| [reelweave-ddr](https://github.com/sa-kei728/reelweave-ddr) | the part for DDR | our own |
| [reelweave-pokemon](https://github.com/sa-kei728/reelweave-pokemon) | the part for Pokémon | our own |
| [reelweave-research](https://github.com/sa-kei728/reelweave-research) | research, know-how, and plans | mostly documents |

## Data passed on

The structure is made in this repository.

- **Takes:** signals, the plan, and the results of the checks
- **Gives:** the structure (the order of the scenes, their roles, what to tell, and the grounds)

The data between all features is in the [form of the data](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md) of reelweave-core.

## Required in this repository (rough draft)

1. Decide the order and the role of the scenes to show (the structure), in a form that a person can correct.
2. Call the features in order, and keep the data in between.
3. Record the combinations of versions of the features that were confirmed to work.

How to decide the structure is left open. We decide after seeing the plan and a sample made by hand. If the same way works for DDR and Pokémon, it becomes a feature of its own.

## Development

```sh
python3 scripts/check_docs.py
```

Instructions for coding agents are in [AGENTS.md](AGENTS.md).

## Documentation

- [Development tools](docs/tools.md)
- [Agent harness](docs/harness.md)
- [Rules of development and maintenance](docs/rules.md)
- [Security policy](SECURITY.md)

## License and rights

The license is not decided yet. You may read the contents, but reuse is not permitted.

The rights to the names DanceDanceRevolution and BEMANI, and to their games, music, and images, belong to their respective owners, such as Konami Digital Entertainment. The rights to the name Pokémon, and to its games, music, and images, belong to their respective owners. Recordings, music, and images of games are not put into this repository.

The names of other products and services written here, and the rights to them, belong to their respective owners. This project is unofficial, and has no connection with any of them.
