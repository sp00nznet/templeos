# Notice

The MIT license in [LICENSE](LICENSE) covers what is ours in this repository:
the host runtime, the tools, the setup scripts and the documentation. It does
not cover TempleOS.

*TempleOS* was written by Terry A. Davis (1969–2018), who placed it in the
public domain. It is not included here: you supply your own copy of the ISO,
and `.gitignore` excludes it.

- What the pipeline writes into `work/` and `src/gen/` is generated from your
  ISO and stays on your machine.
- The lift uses [pcrecomp](https://github.com/sp00nznet/pcrecomp)'s `temple`
  branch (MIT), fetched beside this repository, not copied in. SDL2 (zlib
  license) is installed or downloaded by the setup scripts, not copied in.
