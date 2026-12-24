# Hermes Desktop read-status patches

Ares syncs read status fully only when Hermes Desktop has these changes too.
They apply to Hermes Agent v1.0.8, and a Hermes update removes them.

1. In `~/.hermes/hermes-agent`, apply `*.patch` from this folder with `git am`.
2. Run `hermes desktop --build-only`, then quit and reopen Hermes.
3. One patch also touches `persistence/`, so restart the Hermes gateway too.
