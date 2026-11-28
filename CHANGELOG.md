# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[SemVer](https://semver.org/).

## [Unreleased]

### Changed
- README in the house order (Getting Started, Status, Screenshots,
  Documentation, License), with the Windows installer, macOS listed as not yet
  built, and pcrecomp's `temple` branch as published.
- `LICENSE` is the plain MIT text with sp00nz as the copyright holder; what it
  covers moved to `NOTICE.md`.

### Added
- `CHANGELOG.md`, `ROADMAP.md`, `CONTRIBUTING.md`, `NOTICE.md`.

## [0.1.0] - 2026-11-20

### Added
- The TempleOS V5.03 recomp: a survey of the system, ISO tools (RedSea and
  TempleOS compression), and the kernel lifted with pcrecomp's `lift64_sys`,
  booting to its first screen.
- Code made at run time captured and lifted: the HolyC compiler, then its
  output as StartOS boots. A Linux build (gcc), the architecture doc and the
  setup scripts.
- Function discovery that checks HolyC switch arms instead of trusting them;
  host keyboard input; batch capture.
- Compiler output keyed by its bytes with the run-time fields masked, and its
  RIP-relative and tail-jump fields read from the block.
- A lift cache keyed by the bytes, the functions and the lifter's source; the
  PC speaker behind `--sound`.
- The setup scripts clone pcrecomp's `temple` branch when it is missing;
  `gen.py` honors `PCRECOMP`.
- `capture.py --keys`, so commands typed at the shell are captured too.
- Scripted mouse input (`mouse:` events) and frame capture (`--frames`); the
  desktop and Squirt screenshots and the hero recording.
- `launcher/launcher.json` and an installer workflow for recomp-launcher;
  `Setup.cmd -Iso` takes a folder holding the `.iso`.

### Fixed
- VGA: the selected plane is swapped into A0000 when the map mask changes.
- Data the compiler puts in the code heap is no longer lifted as a block.
- A block's key ignores the bytes outside its lifted instructions (unreached
  code held heap addresses that differ between Windows and Linux).
