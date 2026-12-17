# JASSCO — Where we are

Updated: 2026-12-17. Read this first when resuming work; update it at meaningful
milestones, and keep the detailed backlog in [TICKETS.md](docs/TICKETS.md).

## Current baseline

Published release: 26.27 (2026-06-30). The Python compiler and Z80 support
libraries are in compiler/; historical self-contained release ZIPs are in
software/. The target is ZX Spectrum, using a deliberately constrained
JavaScript subset and a 16-bit integer model. Dependencies are specified in
compiler/requirements.txt (esprima 4.0.1).

26.25 fixed signed comparisons, switch/default semantics and read() behavior.
26.26 adopted const binding semantics (array elements remain writable), and
improved parameter names, graphics, startup and timers. 26.27 introduced
16-bit length headers for 1D arrays, improved regular-call parameter
preservation/type inference, and standardized assembly formatting.

The December audit consolidated the backlog: 13 open tickets, three closed.
No compiler source was changed or newly tested. The eight reference JS/ASM
pairs remain in examples/outputs/; the original automated runner and focused
validation scripts were not located. Release ZIP/source parity was not
independently rechecked.

## Decisions and constraints

- Preserve the small Z80-oriented subset, not a full JavaScript runtime.
- Treat compiler/ and the latest self-contained release ZIP as matching
  distribution sources. Keep generated reference ASM unless an intentional
  behavioral/code-generation change is reviewed.
- Complex regular-call arguments still warn; use intermediate variables.
  Full local frames and reentrancy remain unfinished. See current restrictions.
- Graphics 3D research is excluded from the active backlog; existing libraries
  are not deleted.
- The ZX neural digit inference example is preserved here. Training,
  quantization and weight export belong to a separate recovery effort.

## Resume here

1. Read [TICKETS.md](docs/TICKETS.md) and [RESTRICTIONS.md](docs/RESTRICTIONS.md).
   [IMPROVEMENTS.md](docs/IMPROVEMENTS.md) redirects to the canonical backlog.
2. First priority before significant compiler changes: JAS-015, recover the
   original golden/Pasmo runner and focused validation suite, verify the release
   baseline and establish reproducible tests. Distinguish recovered tools from
   newly written replacements.
3. Choose the next language/architecture ticket only after the baseline is
   established: complex calls, local frames, strings, diagnostics or code
   generation optimization. Avoid unnecessary refactoring during preservation.

For technical details read [Technical Description](Technical%20Description.md),
[User Manual](User%20Manual.md), [26.27 release notes](docs/RELEASE_NOTES_26.27.md)
and [FIXES.md](docs/FIXES.md). Preservation is accepted; the compiler's runtime
behavior is not claimed to have been newly verified in this audit.
