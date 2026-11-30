# Introduction

To facilitate the creation of [[compartments in ELF shared objects|ELF-Compartments]], a policy file format is needed.  This file must both describe the composition of compartments (which compartment contains each global symbol) as well as the access control rules governing how (and if) symbols can be accessed by other compartments.

To permit the use of various tools for examining and parsing policy files, the policy is encoded as a JSON object.

Note: While the text below generally refers to compartments in dynamic libraries, compartments may also be created in executables (including static executables).  Static libraries do not encode compartments.  Instead, the policy files for static libraries would need to be passed as additional policy inputs to the static linker when linking any output (both shared libraries and executables) that links against a static library.  Standalone object files provided by the toolchain and/or OS such as the C runtime (e.g. crt.o) are similar to static libraries in this regard.

# Compartment Composition

The first property in a policy object is the `compartments` object.  The object is a map of compartment definitions.  For each compartment definition, the property name is the name of the compartment.  The value of a compartment property is an object containing one or more of the following named arrays.  The compartment contains the union of all of the symbols described by these arrays.  Each array lists a collection of things that have the same type, and individual entries in each array are evaluated as regular shell globs.  The `symbols` array contains a list of ELF symbol names.  The `files` array contains a list of static linkage input files (object files).  An entry in the `files` array is matched against the basename of input files if the entry does not contain any path separator characters; otherwise it is matched against whatever path is provided on the linker command line.  An entry in the `compartments` array lists the names of other compartments.  This last array permits the grouping of multiple compartments together into equivalence classes.

> TBD: What about qualified (SO_NAME:<compart>) vs unqualified (<compart>) names for the compartment names in an equivalence class?

Sample syntax:

```json
"compartments": {
  "crc32": { "symbols": ["calculate_crc32c"] },
  "one": { "files": ["one.*o", "oneb*.o"] },
  "two": { "symbols": ["counter_str"] }
}
```

Note: The static linker assigns input sections from object files to compartments.  It is a link time error to assign symbols from the same input section to different named compartments.  However, if a symbol is defined in an input section but not explicitly assigned to a compartment, it will be assigned to whatever compartment contains that input section.  If no symbols in an input section are assigned to a compartment, the input section is assigned to the "default" compartment.  Since the static linker can only work at the granularity of input sections, symbols that the policy wishes to place in different compartments must reside in different input sections.  This can be accomplished either by refactoring source code or using compiler flags such as `-ffunction-sections` and `-fdata-sections`.

The static linker may implicitly assign input sections to object files based on dependencies expressed via ELF relocations.  Some input sections must be implicitly assigned (e.g. for CHERI architectures, data accessed using PC-relative accesses rather than via GOT indirection must be contained in the same compartment performing the access).  Other input sections can be opportunistically assigned (e.g. if the only accesses to a given input section all originate from a single compartment).  This last type of assignment can be disabled by setting the `inference` boolean property of a compartment to `false`.

> TBD: Should it be possible to set this property to `true` to force inference if it is globally disabled on lld's command line?

# Access Control Rules

The access control rules in a policy constrain inter-compartment access within a shared library.  Symbols within a given compartment are always allowed to access other symbols within the same compartment.  In fact, this assumption is encoded in code generation by the compiler in that the compiler may elide indirection for accesses to symbols within the same input section.

## Rule Syntax

An ACL rule encodes a subject (a compartment that wishes to perform an access), an object (the target symbol being accessed, though to permit compression the target can be given as a compartment name in which case it applies to all symbols belonging to the named compartment), and a mask of permissions.  The current mask of permissions are `r`, `w`, and `x`.  Execute permission is required to access function symbols.  For data symbols, at least one permission is required, and the mask of permissions is ANDed with the permissions derived from the symbol type and section to determine the effective permissions for a GOT entry.

The ACL is encoded as an array of rules in a top-level `acls` property.  The subject of a rule is specified in a `subject` property whose value is a compartment name.  The `permissions` object is a string containing the set of `rwx` permissions granted.  Objects of a rule are specified in a pair of properties each of which holds an array: `compartments` is an array of compartment names, and `symbols` is an array of symbol names.  At least one object must be specified for each rule.  Compartment and symbol names in rule subjects and objects are evaluated as regular shell globs and thus can apply to multiple compartments.

> What about qualified vs unqualified compartment names here?

## Rule Evaluation

Note that the ACL only constrains access from compartments defined in the shared library to other symbols (including both symbols in the same shared library and undefined symbols resolved at runtime).  The ACL does not impose restrictions on how other shared libraries or executables might access symbols exported by this shared library.

To facilitate incremental adoption of ACL rules, if a compartment does not match the subject of any rules in the ACL, all accesses from that compartment are permitted.  If at least one rule does match the compartment, then the ACL rules will constrain all accesses from that compartment.  To permit restricting a compartment to no external access, a single ACL rule with an empty permissions string and an object with a symbol glob of `*` may be used.  

When evaluating the ACL for a specific access, the union of all explicit ACLs is used to determine the effective permissions.  If no ACL describes the access and the compartment matches at least one ACL rule, the access is denied.

## Sample Syntax

```json
"acls": [
  { "subject": "two", "permissions": "r", "symbols": ["counter"] },
  { "subject": "*", "permissions": "x", "compartments": ["crc32", "one", "two"] }
]
```

Here, the first rule permits functions in the `two` compartment to read the value of the `counter` symbol defined in the `one` compartment.  The second rule permits other compartments in the same library to call functions in the `crc32`, `one`, and `two` compartments.  Since no other rules are given for other compartments, those other compartments may not directly read or write symbols defined in any other compartments.

# The "default" Compartment

Symbols that are not assigned to an explicit compartment as well as certain output sections generated by the static linker for use by the runtime loader (such as `.dynamic`) belong to the "default" compartment.  Shared objects or executables linked without an explicit policy place all symbols in the default compartment.  The policy used for the "default" compartment is not yet clearly defined.  It is an error to use the default compartment's name (which is the empty string) in the `compartments` object.  ACL rules can match the default compartment either by the wildcard glob of `*` or the explicit name of an empty string.

# Policy for collections of DSOs

In some cases you may want to collect policies for a number of libraries in one policy file.  The format might look like:
```json
{ "dsos": [
    {
      "foo.so.7": {
        "compartments": {
          "crc32": { "symbols": ["calculate_crc32c"] },
          "one": { "files": ["one.*o", "oneb*.o"] },
          "two": { "symbols": ["counter_str"] }
        },
        "acls": [
          { "subject": "two", "permissions": "r", "symbols": ["counter"] },
          { "subject": "*", "permissions": "x", "compartments": ["crc32", "one", "two"] }
        ]
      }
    }
  ]
}
```
You could then use a command like the following extract each DSOs config to pass to the linker.
```
jq '.dsos[] | ."foo.so.7"' < dsos.policy
```

# Legacy ACL Syntax

An earlier version of the ACL syntax used a more verbose encoding.  In this encoding, the `subject` object contained `name` and `type` members.  The `type` member was optional and defaulted to `compartment`.  The `symbols` and `compartments` arrays were replaced with an `object` property that contained `name` and `type` members.  The `type` member was mandatory and could either be `symbol` or `compartment`.  The `name` member was a single shell glob.  Note that this syntax only permitted a single object for each ACL rule.

```json
"acls": [
  { "subject": { "name": "two" }, "permissions": "r", "object": { "name": "counter", "type": "symbol" } },
  { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "crc32","type": "compartment" } },
  { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "one", "type": "compartment" } },
  { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "two", "type": "compartment" } }
]
```

# Future Work

- It may be desirable to add a "sections" list when composing compartments to permit assigning entire output sections to a compartment.  An example of this might be the `.init`, `.fini`, `.ctor`, `.dtor`, `.init_array`, and `.fini_array` sections which should probably be assigned to the compartment in static binaries that uses those.