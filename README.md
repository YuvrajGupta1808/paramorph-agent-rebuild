# paramorph-agent-rebuild

An AI agent that will turn a STEP file into a part with editable steps. It is part of [Paramorph Studio](https://github.com/YuvrajGupta1808/paramorph-studio), an open-source CAD app (a program for designing parts) for single 3D parts, and a personal project by Yuvraj Gupta.

STEP is a file format that most CAD programs can read and write. A STEP file holds the finished shape, but not the steps that made it, such as "draw a circle, then cut a hole".

## Why it is a separate repo

It has one job: a finished shape in, editable steps out. Making a new part from text is a different job with its own repo, [agent-create](https://github.com/YuvrajGupta1808/paramorph-agent-create). Code that both agents need goes into [core](https://github.com/YuvrajGupta1808/paramorph-core).

## Status

### Works today

No code yet. Apart from this README, the repo holds only shared setup files, such as the CI workflows (automatic checks on GitHub), the coding rules in `CLAUDE.md` and the template for plans.

### Planned

The goal is an agent that finds steps which lead to the same shape, so that a person can edit them. It is [out of scope for now](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#out-of-scope-for-now), so it belongs to no version yet. Paramorph will first change the shape of an imported part without giving it editable steps.

## Run and test

There is nothing to run or test yet. The first code brings its build and test commands in the same pull request. Until then, CI checks only [the pull request itself](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/standards/README.md#the-pipeline).

## How it fits with the other repos

None of these connections exists yet. This is the goal:

- [app](https://github.com/YuvrajGupta1808/paramorph-app): where people open the file and edit the steps.
- [core](https://github.com/YuvrajGupta1808/paramorph-core): the connection to the app, the AI client and the retry loop.

The full list of repos is in [paramorph-studio](https://github.com/YuvrajGupta1808/paramorph-studio/tree/develop#repositories).

## License

MIT, as [chosen for every Paramorph repo except `app`](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/docs/product-requirements.md#limits-to-work-within). The text is in [paramorph-studio's LICENSE](https://github.com/YuvrajGupta1808/paramorph-studio/blob/develop/LICENSE).
