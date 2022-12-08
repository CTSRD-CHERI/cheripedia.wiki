# Limitations

## `setjmp/longjmp`

1. The generation counter-based safety mechanism is currently unused because it relies on Top-Byte Ignore (TBI), a feature unsupported by CheriBSD yet.
2. Proper error handling for malformed `longjmp` calls have not been implemented yet.