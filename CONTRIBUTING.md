# Contributing

Issues and pull requests are welcome.

## The one rule

**Nothing from TempleOS goes in the repository.** No ISO and no files from it,
no lifted C (`src/gen/`), no captured code or lift cache (`work/`), no
disassembly listings, nothing generated from the disc. This repository holds
only the translation and the machine model; each person builds from their own
ISO. `.gitignore` covers the usual paths; check `git status` before you commit
anyway. Screenshots of TempleOS running are fine.

## Where your code comes from

Write it yourself, from TempleOS's own behavior and its HolyC source on the
disc, hardware documentation for the devices the machine model covers, and
pcrecomp. Don't bring in code from GPL or LGPL projects (QEMU, Bochs,
VirtualBox, DOSBox, Wine, ReactOS), and don't write code with them open.
Permissively licensed code is fine with its notice kept: add a row to
[NOTICE.md](NOTICE.md) and its license text under `LICENSES/`.

## Before a pull request

1. Lift and build from your ISO: `python tools/gen.py TempleOS.ISO`, then the
   CMake build (README, "By hand").
2. Run the capture loop, `python tools/capture.py TempleOS.ISO`, and check
   that the system still reaches the Adam desktop and runs a command typed at
   the shell (`--keys`, README "Command line").
3. A change that lets more of TempleOS run comes with the `--keys` run that
   shows it.
4. A wall you got past goes in the handoff log in `docs/survey.md`: what it
   looked like, what it was, what moved it.

## Where a fix belongs

- A bug in the lifter (`lift64_sys`, `cpu64.h`) belongs in
  [pcrecomp](https://github.com/sp00nznet/pcrecomp)'s `temple` branch, not
  here.
- A device or CPU behavior TempleOS expects belongs in the machine model
  (`runtime/`), with a comment that says what it models and why.
- TempleOS itself is not changed: it runs as shipped.
