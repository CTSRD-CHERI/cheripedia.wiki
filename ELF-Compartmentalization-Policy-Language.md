# Introduction

To facilitate the creation of [[compartments in ELF shared objects|ELF-Compartments]], a policy file format is needed.  This file must both describe the composition of compartments (which compartment contains each global symbol) as well as the access control rules governing how (and if) symbols can be accessed by other compartments.

To permit the use of various tools for examining and parsing policy files, the policy is encoded as a JSON object.

# Compartment Composition

The first property in a policy file is the `compartments` object.  The object is a map of compartment definitions.  For each compartment definition, the property name is the name of the compartment.  The value of a compartment property is a tuple containing one or more of the following named arrays.  The compartment contains the union of all of the symbols described by these arrays.  Each array lists a collection of things that have the same type, and individual entries in each array are evaluated as regular shell globs.  The `symbols` array contains a list of ELF symbol names.  The `files` array contains a list of static linkage input files (object files).  An entry in the `files` array is matched against the basename of input files if the entry does not contain any path separator characters; otherwise it is matched against whatever path is provided on the linker command line.  An entry in the `compartments` array lists the names of other compartments.  This last array permits the grouping of multiple compartments together into equivalence classes.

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

# Access Control Rules

The access control rules in a policy constrain the types of access granted between compartments.  An implicit rule is that compartments are always allowed to access any symbols within the same compartment.  In fact, this assumption is encoded in code generation by the compiler in that the compiler may elide indirection for accesses to symbols within the same input section.

An ACL rule encodes a subject (a compartment that wishes to perform an access), an object (the target symbol being accessed, though to permit compression the target can be given as a compartment name in which case it applies to all symbols belonging to the named compartment), and a mask of permissions.  The current mask of permissions are `r`, `w`, and `x`.  Execute permission is required to access function symbols.  For data symbols, at least one permission is required, and the mask of permissions is ANDed with the permissions derived from the symbol type and section to determine the effective permissions for a GOT entry.

ACLs are encoded as an array of rules in a top-level `acls` property.  Each rule contains three objects.  The `subject` object is a dictionary containing `name` and `type` members.  The `type` member is optional and if omitted defaults to `compartment`.  The `permissions` object is a string containing the set of `rwx` permissions granted.  The `object` object is a dictionary containing `name` and `type` members.  For `object` the `type` member is mandatory and may either be `symbol` or `compartment`.  The `name` members of `subject` and `object` objects are evaluated as regular shell globs.

The union of all explicit ACLs is used to determine the effective permissions for any given access.  If no ACL describes an access, it is denied.

> What about qualified vs unqualified compartment names here?

Sample syntax:

```json
"acls": [
  { "subject": { "name": "two" }, "permissions": "r", "object": { "name": "counter", "type": "symbol" } },
  { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "crc32","type": "compartment" } },
  { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "one", "type": "compartment" } },
  { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "two", "type": "compartment" } }
]
```

Here, the first rule permits functions in the `two` compartment to read the value of the `counter` symbol defined in the `one` compartment.  The last three rules permit other compartments to call functions in the `crc32`, `one`, and `two` compartments.

# The "default" Compartment

Symbols that are not assigned to an explicit compartment as well as certain output sections generated by the static linker for use by the runtime loader (such as `.dynamic`) belong to the "default" compartment.  Shared objects or executables linked without an explicit policy place all symbols in the default compartment.  The policy used for the "default" compartment is not yet clearly defined.  It is an error to use the default compartment's name (which is the empty string) in any explicit policy statements.  This might need to change in the future (e.g. we may wish to define ACLs for default compartments).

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
          { "subject": { "name": "two" }, "permissions": "r", "object": { "name": "counter", "type": "symbol" } },
          { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "crc32", "type": "compartment" } },
          { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "one", "type": "compartment" } },
          { "subject": { "name": "*" }, "permissions": "x", "object": {"name": "two", "type": "compartment" } }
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

# Alternate ACL Syntax

A sketch for a simpler syntax for ACLs.  It assumes subjects are always compartments (so the value of `subject` is the compartment name, not an object) and permits multiple objects per rule.  The `object` member is replaced with `symbols` and `compartments` keys which contain arrays of symbol and/or compartment globs, respectively.

```json
"acls": [
  { "subject": "two", "permissions": "r", "symbols": ["counter"] },
  { "subject": "*", "permissions": "x", "compartments": ["crc32", "one", "two"] }
]
```
