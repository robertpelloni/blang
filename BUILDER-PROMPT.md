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
