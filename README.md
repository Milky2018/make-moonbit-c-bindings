# make-moonbit-c-bindings

Codex skill for building complete, maintainable MoonBit bindings for C/C++
libraries.

The skill covers the full workflow:

- upstream C/C++ source survey
- vendoring C sources into MoonBit `native-stub`
- C wrapper design
- private MoonBit FFI declarations
- safe public MoonBit API design
- lifecycle and ownership rules
- ASan validation
- tested `README.mbt.md` documentation

Install this repository as a Codex skill, then invoke it for tasks involving
MoonBit native FFI binding projects.
