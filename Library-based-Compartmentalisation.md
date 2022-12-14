The library-based compartmentalisation (`c18n`) prototype is included in CheriBSD since release 22.12. The manual can be accessed with `man compartmentalization` or `man c18n`. This page only includes some additional information not mentioned in the manual.

# Limitations

## `setjmp/longjmp`

1. The generation counter-based safety mechanism is currently unused because it relies on Top-Byte Ignore (TBI), a feature unsupported by CheriBSD yet.
2. Proper error handling for malformed `longjmp` calls have not been implemented yet.