# Restrictions

Baseline: JASSCO 26.27.

## Current restrictions

- Regular function calls with complex argument expressions may produce warnings
  and can be unsafe in some cases. Use an intermediate variable when needed.

```js
// Not recommended
receive_bit(input_bits[input_bits_pointer])

// Supported pattern
send_bit = input_bits[input_bits_pointer]
receive_bit(send_bit)
```

- Regular function calls support simple inferred integer-compatible and string
  parameter slots. Multiple sibling recursive calls preserve parameter slots;
  function-local variables still use shared storage, so complete reentrancy is
  not implemented.
- Block scope is not implemented. Repeated `var` declarations are compatibility
  warnings; `let` and `const` redeclarations are compiler errors.
- A `const` binding cannot be reassigned, incremented or decremented. Array
  elements remain writable, including arrays declared with `const` (the
  intentional contract since 26.26). `const String(n)` is rejected; use a
  literal constant string or a mutable `var` buffer.
- Numeric and string 1D arrays use a 16-bit length header since 26.27, permitting
  more than 255 entries subject to supported sizes and available memory. Do not
  extrapolate this to all matrix/structure dimensions.
- Some 2D matrix literal and calculated/nested access behavior still needs
  focused semantic review. Use the documented supported patterns.
- Strings have constrained storage; concatenation with `+` is not supported.
  String-table entries must fit the configured maximum text length.
- `read(destination)` is a statement writing to the destination; `read()` is
  a keyboard pause. Using `read()` as a value-returning expression is rejected.
- This is a deliberately constrained integer-oriented JavaScript subset, not a
  complete browser JavaScript runtime.

## Diagnostics

Fatal unsupported cases are compiler errors; tolerated compatibility cases
are warnings. Source locations are not yet systematically attached to
diagnostics.

Development tasks are tracked in [TICKETS.md](TICKETS.md).
