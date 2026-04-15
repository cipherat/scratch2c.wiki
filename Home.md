# scratch2c Wiki

scratch2c transpiles MIT Scratch 3 projects (`.sb3` files) into compilable C code targeting userspace programs or Linux kernel modules.

## Pages

- [[01 Getting Started]] — Install, run, compile your first project
- [[02 Architecture]] — How the pipeline works, stage by stage
- [[03 sb3 File Format]] — How Scratch encodes programs in `project.json`
- [[04 Intermediate Representation]] — The IR dataclasses that connect parsing to codegen
- [[05 Type System]] — How dynamic Scratch types become static C types
- [[06 Code Generation]] — How the IR becomes C, and how backends work
- [[07 Runtime Library]] — `scratch_runtime.h` function reference and design
- [[08 Adding Opcodes]] — How to support a new Scratch block
- [[09 Adding Backends]] — How to add a new compilation target
- [[10 Troubleshooting]] — Debugging the pipeline when output is wrong
- [[11 Known Limitations]] — What doesn't work and why
