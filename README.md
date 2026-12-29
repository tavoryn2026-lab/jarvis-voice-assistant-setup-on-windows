# JARVIS voice assistant setup on Windows

Setup guide and safety patch for running [Thorkungs/jarvis](https://github.com/Thorkungs/jarvis)
on Windows 10 with a Claude subscription through Claude Code.

| File | What it is |
|---|---|
| [INSTALL.md](INSTALL.md) | Install, test, start, pause, stop and uninstall |
| [jarvis-safety.patch](jarvis-safety.patch) | Changes to apply to commit `1f8560e` of the original project |
| [PLAN.md](PLAN.md) | What the patch does and why |

The patch adds a spoken "yes" before risky actions, a Pause control that closes the microphone,
isolation from personal Claude Code settings, and turns phone access off by default.

## Status

Tested on Linux only: the patch applies, its 10 tests pass, and the confirmation flow was run
with the real Claude Code program against a stand-in server. It has **not** been run on Windows,
with a microphone, or against the real Claude service, and memory use on a 4 GB PC is unmeasured.

## Credit and licence

JARVIS is by Thor Armstrong, under the MIT License, Copyright (c) 2026 Thor Armstrong.
The patch contains lines from that project; its
[licence](https://github.com/Thorkungs/jarvis/blob/1f8560e/LICENSE) applies to them.
