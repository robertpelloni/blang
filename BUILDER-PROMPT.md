# blang Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that this
> program's builder prompts follow the **bob prompt #1** pattern, same as
> btk's. That canonical text was searched for on Dec 18, 2026 — workspace
> files, saved memory and past conversations, and GitHub code search across
> robertpelloni's repositories — and **was not located**. It is NOT
> reproduced, paraphrased, or substituted here. The slot below stays reserved
> for it, exactly as in the btk builder prompt.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **blang** — one safe language made by combining languages
and their standard libs/commons.

1. **One memory model underneath.** The seed is the C++/Java union: a single
   memory and object model that both the unmanaged and managed worlds map
   onto honestly — no fake unification where the semantics actually differ;
   differences are recorded and bridged explicitly, never papered over.
2. **Per-language front ends.** Each language under `langs/` (LLVM/clang and
   GCC for C/C++, the JDK for Java, rustc, Go, .NET runtime + Roslyn for C#,
   TypeScript, CPython) is a front end onto the shared model, not a separate
   language implementation. Front ends arrive in the same pass, none
   second-class — the same parity discipline as btk's cross-port matrix.
3. **The merged commons is the standard library.** The standard libs and
   commons of the combined languages (Boost as the C++ commons
   representative, the JDK class libraries, .NET BCL, Go std, Rust std,
   Python stdlib) are unified into one standard library with one documented
   surface; per-language idioms bind to it, they don't fork it.
4. **Safety is the point.** The language is safe by construction: the memory
   model, not programmer discipline, is what rules out the classic
   memory-safety failure classes. Any unsafe escape hatch is explicit,
   greppable, and audited — never ambient.
5. **It serves the stack.** blang is btk's language counterpart (the toolkit
   is written in / cross-ported through it) and bobos's systems language.
   Its design constraints come from those consumers' real needs, recorded in
   the registry — not from speculative generality.
6. **Honesty of state; licences; working rhythm** — the same rules as the
   btk builder prompt: verified facts distinct from claims, tests asserting
   real behaviour, upstream licences load-bearing, commit and push when
   automated checks pass, stop and report on any failure.

---

## Build instructions — added Dec 18, 2026 (documentation only; no build run)
## Toolchain
CMake + Ninja throughout; a host C++ compiler for the LLVM bootstrap;
Rust (cargo), Go, .NET SDK, JDK, and CPython build prerequisites for the
front-end references. Expect the LLVM build to be the long pole — build it
once, cache it, and treat it as infrastructure.

## Build order (against the pinned references)
1. `langs/llvm-project` first — the IR/opt/codegen backbone everything
   targets. Build the standard `clang;lld` project set, run its lit tests.
2. Front-end references, each built standalone at its pin for behavioural
   comparison: `langs/rust`, `langs/go`, `langs/dotnet-runtime` +
   `langs/roslyn`, `langs/jdk`, `langs/typescript`, `langs/cpython`,
   `langs/gcc` (as the C/C++ semantics reference), `langs/boost` (commons
   seed for the merged standard library).
3. The blang work itself: front ends onto the common memory model, then
   the merged commons (the future bobstd) — stdlib pieces only enter once
   their source library's own tests pass through the blang pipeline.

## Entry points
LLVM: `cmake -S llvm -B build -G Ninja -DLLVM_ENABLE_PROJECTS="clang;lld"`.
Each front end keeps its documented in-tree entry (`./src/make.bash` for
Go, `x.py` for Rust, `build.sh` for the .NET runtime) — used for reference
builds, not modified.

## Verification a builder runs first
1. Pin audit against .gitmodules and registry §6.
2. LLVM lit suite green on the host before any front-end work is judged.
3. A hello-world per source language compiled through the common IR and
   diffed against the reference compiler's output — behavioural parity is
   the bar, not "it compiled".

**Standing constraints on any future build:** the pinned references are
read-only inputs — never edit inside a submodule; all combined code lands in
this repo's own tree. Licences are load-bearing: record provenance per
component before absorbing anything. Any failure stops and is reported;
nothing is claimed built on the strength of a command merely having run —
verification output is the evidence.
