# JASSCO — Development Backlog

Baseline: published release **26.27 (30 June 2026)**.

This is the single source of truth for future work, including preservation and
validation tasks. Keep ticket identifiers stable. Historical release notes record
what was implemented at the time; they are not a second backlog.

Priorities: **P1** = preservation or validation needed before further compiler
changes; **P2** = functional or structural development; **P3** = incremental
improvement. Statuses below are based on the source and recorded release
validation, not on a new test run.

## P1 — Preservation and validation

### JAS-015 — Recover the automated validation suite

**Status:** Open — preservation.

The eight JS/ASM reference pairs are in `examples/outputs/`, but the original
golden runner and focused validation scripts are not present in the repository.
The 26.23–26.27 release notes document earlier automated and emulator tests.

- Recover the original golden runner, focused compiler/Pasmo tests, in-process
  repeat-compilation test, symbol/routine checks, and any reproducible runtime
  fixtures and results.
- Use the published 26.27 compiler and its matching references as the baseline.
  Verify release ZIP/source parity and reconcile example inputs that differ
  from their reference pairs before regenerating goldens.
- Document one portable way to run the suite (including Python dependencies and
  optional Pasmo/emulator paths); do not rely on a developer's absolute paths.
- If an original tool cannot be recovered, identify any replacement as newly
  implemented, rather than as an original recovered file.

**Done when:** the test tooling and instructions are versioned, the eight
reference cases can be checked reproducibly, the ASM assembles with Pasmo, and
any missing runtime fixtures or known failures are explicitly recorded.

## P2 — Language and compiler development

### JAS-002 — Make complex function arguments reliable

**Status:** Open.

The 26.27 translator still warns for regular call arguments other than
identifiers and literals. An intermediate variable is the documented workaround.

**Done when:** literals, identifiers, calculated/member access, nested calls
and supported expressions have a defined argument evaluation and stack
contract; unsafe or unsupported shapes produce precise errors. Include
multi-argument and side-effect-order regression cases.

### JAS-003 — Introduce real function frames and parameter types

**Status:** Partial.

26.24 preserves integer-compatible parameter slots for sibling recursive calls;
26.26 gives parameters function-scoped symbols; 26.27 preserves regular-call
parameter slots and infers simple integer-compatible/string parameter types.
Function-local variables still have shared storage, block scope is not
implemented, and full reentrancy is not established.

**Done when:** parameter types and lifetime, local storage, return values,
stack cleanup and recursion are explicitly defined and validated, including
nested and sibling recursion, local variables and supported string arguments.
Review the duplicated return-address restoration paths. Implement proper
function/block scope where required by the supported language contract; do not
assume full ECMAScript scope semantics are already available.

### JAS-011 — Expand string support

**Status:** Partial.

Assignment, comparison, `charAt()`, `charCodeAt()`, `String.fromCharCode()` and
the JASSCO-specific mutable buffer constructor are supported in the published
baseline. String concatenation with `+` is explicitly rejected.

**Done when:** define the next useful string operations, including whether
concatenation should be supported, their storage/length and temporary-buffer
contracts, overflow behavior and stack balance; implement and test the agreed
subset. Do not promise unrestricted dynamic allocation.

### JAS-013 — Refactor compiler architecture

**Status:** Open.

Split `translator.py` by AST area, make imports explicit, centralize built-in
dispatch, extract common stack sequences, consolidate return handling and reduce
shared mutable state with a compiler context.

**Done when:** the agreed refactoring preserves supported language behavior,
diagnostics and the release workflow, with regression evidence. Any intentional
ASM changes must be reviewed rather than silently updating references.

### JAS-014 — Improve project and test layout

**Status:** Open.

After JAS-015, review a stable Python source/package layout, separation of
generated artifacts, dependency setup and the policy for committed golden ASM.
Preserve the self-contained ZIP distribution and the requirement that its
compiler files match `compiler/`.

**Done when:** the selected layout and standard test/release commands are
documented and reproducible without machine-specific configuration.

### JAS-016 — Define the boolean type contract

**Status:** Open — design decision.

Booleans are currently integer-compatible in relevant paths. Decide whether
this remains the intended contract or a first-class boolean type adds value
within the constrained Z80 target. Document truthiness and conversion rules.

**Done when:** the decision is recorded and focused tests cover the chosen
semantics; implement a new type only if justified.

### JAS-017 — Optimize generated Z80 assembly

**Status:** Open — improvement.

Identify redundant stack transfers, common instruction sequences, calls and
other code-generation inefficiencies using representative programs. Measure
occupied code/data size and, where useful, execution cost. Preserve semantics,
register/flag contracts and stack balance.

**Done when:** a baseline and repeatable measurements exist, and accepted
optimizations pass the recovered validation suite.

### JAS-018 — Review portability to other Z80 targets

**Status:** Open — exploratory.

The compiler is ZX Spectrum-oriented, but startup and support libraries
provide a starting point for separation. Identify the target-specific
configuration, memory map, ROM dependencies and runtime library interfaces
before attempting another machine.

**Done when:** a target boundary is documented and an agreed small second-target
prototype can be assessed, without regressing ZX Spectrum output.

### JAS-019 — Preserve neural-network training and export tooling

**Status:** Open — preservation; independent project.

The ZX inference example `examples/neural-digit-reco.js` and its generated ASM
are already versioned. Recover the Python training, data preparation (including
synthetic digits), quantization and weight-export code that produced the model.
Preserve reproducible configuration, dependencies and accuracy results where
available.

**Done when:** training/export source and provenance are preserved in an
appropriate repository or archive, and the inference example points to the
matching model/version. Track the work here without requiring all training
files to be placed inside JASSCO.

## P3 — Diagnostics and focused coverage

### JAS-007 — Complete negative compiler tests

**Status:** Partial; depends on JAS-015 for original tooling.

Earlier releases record focused failures for invalid `read()` use, array and
matrix dimensions, type errors, unsupported string concatenation and declaration
rules. Complete or recover coverage for missing includes, unsupported methods,
malformed calls, invalid dictionary keys, unsupported switch discriminants,
break/continue outside valid contexts and empty arrays.

**Done when:** each supported negative case checks the expected exit status,
diagnostic and absence of usable new ASM. Follow the 26.26 const-array contract
rather than the superseded immutable-elements rule from 26.25.

### JAS-008 — Add source locations to diagnostics

**Status:** Open.

Warnings and errors are already distinguished. Add filename, original line
and column, JavaScript snippet and AST node type where available, including
mapping through inline assembly/include preprocessing.

**Done when:** representative warnings and errors identify the correct original
source location without changing the existing fatal/compatibility distinction.

### JAS-010 — Review calculated and nested structure access

**Status:** Open — validation and semantic review.

Exercise arrays, matrices and dictionaries with calculated indexes, nested
member access and non-literal initialization. Review 2D matrix literal
declarations: an earlier attempted change altered golden ASM and was not
adopted without semantic validation. Include the 26.27 16-bit 1D array length
format and its interaction with length/index calculations; do not assume that
larger 1D arrays imply larger supported matrix dimensions.

**Done when:** supported forms have clear runtime behavior and tested bounds;
unsupported forms fail explicitly. Review any intended change to golden ASM.

## Closed or superseded tickets

| ID | Resolution | Evidence |
| --- | --- | --- |
| JAS-005 | Closed — `read(destination)` statement semantics, zero-argument pause, invalid expression rejection | 26.25 release notes: focused compiler/Pasmo tests and manual emulator validation |
| JAS-006 | Closed — case selection, default placement, fall-through and break | 26.25 release notes: focused tests and emulator validation |
| JAS-012 | Closed by adopted const binding semantics, not immutable array elements | 26.25 introduced const arrays; 26.26 allows element writes while prohibiting rebinding; 26.27 changes 1D length format |

Other resolved items formerly in IMPROVEMENTS.md: sibling recursive parameter
preservation (26.24); `memory.copy()` / `Memory.move()` alias (26.24);
compatible repeated `var` declarations and rejection of `let`/`const`
redeclarations (26.24); signed integer comparisons (26.25); distinct
warning/error reporting (25.44 cleanup). Reopen only on new evidence of a
regression. Full function frames remain JAS-003.

## Deliberate scope limits

- No full browser JavaScript runtime or general-purpose object model.
- No floating-point numbers; the core numeric model is 16-bit integer.
- The current production target is ZX Spectrum; portability is exploratory.
- Code size and constrained-memory behavior matter; preserve the practical
  self-contained compiler workflow.

See [RESTRICTIONS.md](RESTRICTIONS.md) for the current supported subset and
limitations, and the release notes for historical verification.
