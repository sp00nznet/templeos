# Roadmap

## Next
- **More programs from the disc**: `Apps/` and the other `Demo/Games`, each
  captured with a `capture.py --keys` run; the editor (`Ed`) and the help
  system.
- **Setup from a clean clone**: an end-to-end test of `Setup.cmd` and
  `setup.sh`, now that pcrecomp's `temple` branch is published.

## Later
- **macOS**: the same CMake with Homebrew SDL2. `cpu64.h` is portable,
  `tasks.c` uses SDL threads, and the runtime has no inline assembly.
- **Upstream the lifter**: `lift64_sys` and `cpu64.h` from pcrecomp's `temple`
  branch to `main`.

## Out of scope
- Shipping TempleOS's ISO or its files, or anything generated from them (the
  lifted C, captured code, the lift cache, disassembly): you supply the ISO and
  build from it.
- Changing TempleOS: it runs as Terry A. Davis shipped it in V5.03.
- An interpreter or emulator fallback: code that was never captured stops the
  run with a message, and nothing is executed from guest memory.
