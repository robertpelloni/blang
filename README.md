# blang

**blang — the safe language.** (Working name, Robert-vetoable.)

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No language merging has been
done; merging starts only after this staging is reported.

Layer 2 of the BTK full-stack program (registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §6.1). blang combines
languages and their standard libs/commons into one safe language: one memory
model underneath, per-language front ends, the merged commons as its standard
library. It is btk's language counterpart — the toolkit is written in and
cross-ported through it.

## Reference submodules (`langs/`)

Pins verified live 2026-12-18:

| Path | Source | Pin |
|---|---|---|
| langs/llvm-project | llvm/llvm-project | b673c791fd28b1dac53545bea0037e7c51cef35f |
| langs/gcc | gcc-mirror/gcc | 45922c0122ac6ca1e94ea7ce06ce18c28d040a15 |
| langs/jdk | openjdk/jdk | b6ed510087ed840d4915b85e0d6c2e160f3a863c |
| langs/rust | rust-lang/rust | 32bf6ed200b82106e00727181e10b573f83b31ca |
| langs/go | golang/go | e787277d0b3c52395648c3565b36e8f6f3d97d3a |
| langs/dotnet-runtime | dotnet/runtime | 1b57f6049f559c7ab319ddeed7099d85cf3275be |
| langs/roslyn | dotnet/roslyn | 1e7cb632085072e38ac6843eb901a0761fab1377 |
| langs/typescript | microsoft/TypeScript | 936387e23bdb49cda89ab1bd81b8e04b2a7eb077 |
| langs/cpython | python/cpython | 147eda6b0f629b755394b1377ce9bce192f772ba |
| langs/boost | boostorg/boost | 76342cfd02a2f4004acc4f7b13a8c4d7ca8b2cbe |

## Stack order

1. **btk/bobui** — toolkit. 2. **blang** — this repo. 3. **bobwm** — window
manager. 4. **bobos** — secure OS (bobwm shell, btk toolkit, blang systems
language).
