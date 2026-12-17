---
name: windbg-symbol-builder
description: >-
  Use the WinDbg SymBuilder extension to debug binaries without private symbols
  or assist reverse engineering. Turn evidence from disassembly, registers, and
  memory into synthetic types, fields, globals, function names, parameters, and
  local-variable live ranges through Debugger.Utility.SymbolBuilder.
---

# Debugging with synthetic symbols

Use the SymbolBuilderComposition extension to make an inferred description of
a binary usable throughout WinDbg. These are in-memory
symbols consumed by the debugger, not merely display annotations or a generated
PDB. They can improve `dt`, `dx`, `ln`, stack displays, and `dv`; compatible
NatVis visualizers can consume the reconstructed types.

The debugger MCP server supplies this skill only when the extension is
available. Assume it is already loaded or will load on demand when its data
model APIs are accessed. Use the APIs directly; no installation or manual
extension loading is needed.

## Work from evidence

1. Establish the target, process, architecture, module identity, and relevant
   thread/frame. Record the module's loaded base and exact binary build before
   assigning offsets. Work while the target is stopped, or against a dump.
2. Inspect disassembly, callers, raw memory, registers, existing exports/public
   symbols, and any trustworthy declarations. Infer only what the evidence
   supports: access widths, offsets, pointer relationships, code boundaries,
   argument ordering, and locations at particular instruction addresses.
3. Add the smallest useful reconstruction, then inspect the target through it.
   Start with an address label when the prototype or code extent is unknown;
   start with a partial structure when only some fields are understood.
4. Compare the typed interpretation with independent evidence. A plausible
   typed display is not proof: it reflects the layout you just supplied.
   Revise inconsistent hypotheses rather than changing the evidence to fit.

Preserve existing names from PDBs, exports, and other trustworthy symbol sources.
For example, `WaitForSingleObject` must remain `WaitForSingleObject` when adding
signature or parameter information. Reuse or enrich existing symbols; do not
rename, delete, or duplicate them merely to impose a naming convention.
For unnamed entities, choose useful descriptive names without a mandatory prefix
or namespace. Keep uncertain semantics explicit (`Unknown_1c`, `Field_08`,
`Helper_1400`) without claiming to have recovered original source names.
Record inferred status, evidence, and confidence in notes rather than encoding
provenance in symbol names.

The examples below describe a **hypothetical Windows x64 `target.dll`**.
Replace its names, offsets, sizes, and register assumptions with observations
from the actual target. Do not execute the example addresses blindly.
Execute `dbgcmd` blocks through the debugger MCP server as WinDbg commands,
not PowerShell. JavaScript blocks run in the debugger's JavaScript provider,
not Node.js.

## Acquire a symbol set

Extension availability does not create a symbol set for a module. Inspect the
module and check for an existing set first:

```dbgcmd
lmv m target
dx @$m = @$curprocess.Modules["target.dll"]
dx @$m.BaseAddress
dx @$m.SymbolBuilderSymbols
```

If `SymbolBuilderSymbols` has a value, reuse it:

```dbgcmd
dx @$s = @$m.SymbolBuilderSymbols
```

Otherwise, create it **once** for this module:

```dbgcmd
dx @$s = Debugger.Utility.SymbolBuilder.CreateSymbols(@$m, new { AutoImportSymbols = true })
.reload /f target.dll
lm m target
```

`CreateSymbols` accepts a module object or module name; prefer the module object
to retain its context. Repeating creation for an existing set throws; it is not
a reset operation. The returned object exposes `Types`, `Data`, `Functions`,
and `Publics`, also available through the module's `SymbolBuilderSymbols`.

**Choose the import policy before creating the set.** Once selected by the
debugger, this provider supplies the module's symbols in place of its ordinary
PDB/export provider. `AutoImportSymbols = true` requests on-demand copying of
available PDB/export information through DbgHelp, allowing reconstruction on top
of existing information. Set it to `false` for a deliberately independent set;
omitting the option also means `false`. This is not an automatic merge with all
other providers, and successful creation does not prove that importing worked.
Check a known symbol if existing information matters. Configure the symbol path
before creation; there is no exposed option setter to reconnect the importer.

Reloading the module's symbols makes the debugger reconsider its symbol provider.
Look for `Symbol Builder Symbols` in module information. Subsequent edits
normally invalidate caches automatically; if results remain stale, reload the
specific module and reacquire typed views.

## Keep address coordinate systems separate

| API/value | Meaning |
|---|---|
| `Data.CreateGlobal(..., offset)` | Storage address minus the loaded module base, in bytes |
| `Publics.Create(..., offset)` | Label address minus the loaded module base |
| `Functions.Create(..., codeOffset, codeSize)` | Entry RVA and byte length, not an absolute end address |
| `function.AddressRanges` entries | Read-only `Start` (module-relative) and `Size`; the first range contains the entry |
| `Fields.Add(..., offset)` / `BaseClasses.Add(..., offset)` | Byte offset within the containing type |
| `variable.LiveRanges.Add(offset, size, location)` | Code offset relative to the function entry, and byte length |
| Numeric address in a location string | Absolute target virtual address, not an RVA |
| `CreateArray(type, count)` | Element count, not byte size |

Use loaded-image RVAs, not PE file offsets or an image's preferred base.
For example, derive an entry RVA from an **observed** VA in `dx`:

```dbgcmd
dx @$entryVa = 0x00007ff600001200
dx @$entryRva = @$entryVa - @$m.BaseAddress
```

Check that the result lies within the intended module. Keep addresses as
64-bit values. In debugger JavaScript, use `host.parseInt64` and the debugger
integer object's `.subtract()` / `.add()` methods; do not coerce arbitrary
addresses to JavaScript `Number` or use JavaScript's 32-bit bitwise operators.

## Reconstruct data layouts

New sets already contain basic Windows C types: `void`, `bool`, `char`,
`unsigned char`, `wchar_t`, `short`, `unsigned short`, `int`, `unsigned int`,
`long`, `unsigned long`, `__int64`, `unsigned __int64`, `float`, `double`, and
`size_t`. Here `long` is 4 bytes, `wchar_t` is 2, and pointers/`size_t` follow
the target architecture. Check sizes rather than assuming the debugger host's
pointer width. `Types.AddBasicCTypes()` is for sets lacking those defaults;
do not call it redundantly.

Acceptable type arguments are a builder type object from **this same symbol
set**, or a name resolvable in it. Do not pass a `host.getModuleType` result
as a builder type object or reuse builder objects from another module's set.
Common pointer/array strings such as `"NODE *"`, `"void **"`, and
`"unsigned char[16]"` can create those types on demand. Array dimensions in
type-name strings are decimal. This is not a general C/C++ declaration parser.

Check for an existing definition with `@$s.Types.FindByName("NODE", false)`
before creating one. Missing types return no value. With the default
`allowCreation = true`, lookup can also import or synthesize supported types.

Suppose observed x64 accesses establish a next pointer at `+0`, a 32-bit kind
at `+8`, flags at `+0xc`, a payload pointer at `+0x10`, a 32-bit length at
`+0x18`, and a total stride of `0x20`:

```dbgcmd
dx @$kind = @$s.Types.CreateEnum("KIND", "unsigned int")
dx @$kind.Enumerants.Add("Kind_0", 0)
dx @$kind.Enumerants.Add("Kind_2", 2)
dx @$node = @$s.Types.Create("NODE")
dx @$node.Fields.Add("Next", "NODE *", 0x0)
dx @$node.Fields.Add("Kind", @$kind, 0x8)
dx @$node.Fields.Add("Flags", "unsigned int", 0xc)
dx @$node.Fields.Add("Payload", "void *", 0x10)
dx @$node.Fields.Add("Length", "unsigned int", 0x18)
dx @$node.Fields.Add("Unknown_1c", "unsigned char[4]", 0x1c)
dx @$node.Size
dx @$node.Alignment
dt target!NODE
```

For this layout, expect size `0x20` and alignment `8`. Verify every field offset
and access width. Unknown bytes are not evidence of padding; keep them unnamed
semantically until their purpose is known.

Additional type operations:

| Need | Builder API |
|---|---|
| Pointer | `s.Types.CreatePointer(node)` |
| Array | `s.Types.CreateArray(node, 4)` |
| Typedef/alias | `s.Types.CreateTypedef("PNODE", "NODE *")` |
| Base subobject | `derived.BaseClasses.Add(baseType, byteOffset)` |
| Enum with default underlying `int` | `s.Types.CreateEnum("STATE")` |
| Sequential enumerant | `enumType.Enumerants.Add("NextValue")` |
| Qualified type name | `s.Types.Create("Node", "Example::Node")` |
| Anonymous UDT | `s.Types.Create()`; retain the returned object |

In this table, `s`, `node`, etc. denote builder objects, not literal debugger
variables. Enum creation and typedef creation also accept a trailing optional
qualified name.

### Layout, overlap, and bitfields

Omitting a field/base offset requests automatic C-like layout. Prefer explicit
offsets for reverse engineering; automatic layout is appropriate only when the
ABI and declaration order are established. Changing a field type or ordering
can relayout automatic fields and dependent types.

`Size` and `Alignment` are computed and read-only. Explicit offsets permit
overlapping or unaligned fields, but the final UDT size is still rounded to its
maximum member alignment. Overlap can model union-like views; there is no
`CreateUnion` or packing setter. If a packed object's true stride differs from
the computed size, do not trust typed arrays/pointer increments: use explicit
addresses or a byte-oriented representation instead. Add an unknown-byte tail
only when an independent object size/stride justifies it.

To expose bit 3 of the flags while retaining the raw flags field:

```dbgcmd
dx @$node.Fields.Add("Flag3", "unsigned int", 0xc, new { BitFieldPosition = 3, BitFieldLength = 1 })
```

**The option keys are `BitFieldPosition` and `BitFieldLength`, with this exact
capitalization.** Positions are zero-based from the least significant bit.
Automatic bitfields can use a type string such as
`"unsigned int:3"` or a details object without an offset. Do not supply
conflicting lengths in the type string and details object.

Create a UDT before adding a pointer back to itself. Self-referential pointers
are useful; by-value self-containment or cyclic inheritance is invalid.
Do not rely on the API to reject invalid cycles.

## Bind globals and inspect real objects

If a module-relative slot at RVA `0x5000` holds a pointer to a reconstructed
node, model the **slot** as a pointer, not as the pointed-to object:

```dbgcmd
dx @$head = @$s.Data.CreateGlobal("gHead", "NODE *", 0x5000)
dx target!gHead
ln target+0x5000
```

After confirming that the pointer is non-null and its memory is readable:

```dbgcmd
dx -n -r2 *(target!gHead)
```

For an inline module-resident node, instead use `NODE` as the global's type.
`CreateGlobal(name, type, offset, [qualifiedName])` describes existing storage;
it does not allocate or initialize it. For heap or stack objects, define the
type and cast an observed VA rather than pretending that VA is a global RVA:

```dbgcmd
dt target!NODE 0x0000012345600000
dx -n -r2 *((target!NODE *)0x0000012345600000)
db 0x0000012345600000 L0x20
```

Compare these views byte-for-byte, check pointer targets and bounds, and try
more than one instance where possible. `-n` avoids NatVis hiding the raw
layout. A missing dump page is missing evidence, not a reason to invent data.
For a confirmed vtable or pointer table, an array such as `"void *[6]"` can
describe six observed slots without inventing unsupported member-function types.

## Reconstruct functions and frame variables

### Labels before prototypes

Reuse an existing public name when one is available. If only an unnamed address
is known, create a label:

```dbgcmd
dx @$label = @$s.Publics.Create("Helper_1400", 0x1400)
ln target+0x1400
```

A public supplies a name/address, not a typed function scope. Once the extent
and return type are established, promote it and keep the returned function:

```dbgcmd
dx @$helper = @$label.PromoteToFunction(0x30, "int")
```

Promotion preserves the public's name and entry offset while replacing the
public object with a function; the original public object is deleted. It accepts
optional parameter objects `{ Name, Type }` after the return type. With omitted/zero `codeSize`,
`PromoteToFunction` uses `Debugger.Utility.Code.CreateDisassembler()` to infer
the primary contiguous extent. This requires the debugger's disassembler data
model and is only a starting hypothesis: it can omit discontiguous code.
An omitted return type defaults to `void`, which is not evidence that the
actual function returns nothing.

### Explicit function scope

Prefer updating an existing function or promoting its public. Create a new
function only when there is no suitable existing symbol. For an independently
established function at RVA `0x1200`, length `0x80`:

```dbgcmd
dx @$f = @$s.Functions.Create("ProcessNode", "unsigned int", 0x1200, 0x80)
dx @$pNode = @$f.Parameters.Add("node", "NODE *")
dx @$pCount = @$f.Parameters.Add("count", "unsigned int")
dx @$status = @$f.LocalVariables.Add("status", "unsigned int")
dx @$f.AddressRanges
ln target+0x1200
k
```

The full creation signature is
`Functions.Create(name, returnType, codeOffset, codeSize, [qualifiedName], [parameter]...)`.
Each optional parameter is an object with `Name` and `Type`. In `dx`, use
`new { Name = "node", Type = "NODE *" }`; in JavaScript, use
`{ Name: "node", Type: "NODE *" }`. The optional qualified name can be
omitted without a placeholder when passing parameter objects.

`Functions.Create` requires an explicit size; zero does **not** request
disassembly as it does for promotion. Use a justified, positive byte length,
not the distance to the next guessed label. Parameter order must match the
observed ABI, including any independently identified hidden arguments.
Creating parameters or locals alone does not assign their runtime locations.

### Manual live ranges

Suppose disassembly proves that `node` is in RCX through entry offset `0xf`,
in RBX from `+0x10` to before `+0x70`, that `count` survives in EDX through
`+0x7`, and that `status` occupies `[rsp+0x30]` from `+0x20` to before `+0x60`:

```dbgcmd
dx @$pNode.LiveRanges.Add(0x0, 0x10, "@rcx")
dx @$pNode.LiveRanges.Add(0x10, 0x60, "@rbx")
dx @$pCount.LiveRanges.Add(0x0, 0x8, "@edx")
dx @$status.LiveRanges.Add(0x20, 0x40, "[@rsp + 30]")
dx -r2 @$pNode.LiveRanges
```

Ranges are half-open `[offset, offset + size)`, relative to the function entry.
Use positive sizes, stay inside the declared function extent, and keep ranges
for the same variable nonoverlapping. Add them in ascending code-offset order.
Validate these constraints yourself; API validation does not catch every bad model.

| Location string | Interpretation |
|---|---|
| `"@rcx"` | The variable's value is in RCX |
| `"[@rsp + 30]"` | The variable occupies memory at the current frame's RSP plus hex `30` |
| `"[@rbp - 20]"` | Memory relative to the frame's RBP |
| `"[@rsp + 20] + 8"` | Dereference the pointer-sized slot at RSP plus hex `20`, then locate the variable at that pointer plus hex `8` |
| `"7ff600005000"` | Variable storage at this absolute virtual address |

This is a restricted location grammar, not a general debugger expression.
Use lowercase register names and plain hexadecimal displacements inside these
strings. Do not put module names, `poi(...)`, C++ casts, or debugger backticks
in them. A register-resident pointer and a structure stored at that pointer
are different: `@rcx` describes the pointer value; `[@rcx]` describes memory.

Split ranges after stack adjustment, register spills/moves, clobbers, or changes
of meaning. The new location applies after the instruction establishing it.
Do not extend an entry calling-convention register or an RSP-relative stack
slot over the entire function without checking the prologue, body, epilogue,
and relevant control-flow paths. Leave genuine gaps unavailable.

Select the actual frame whose instruction address lies in this function
using `k` and `.frame N` (substitute its frame number), then inspect:

```dbgcmd
dv /v
dx node
dx -n -r2 *node
```

Compare against that frame's registers and raw stack memory. Out-of-range
variables, clobbered volatile registers in older frames, or missing memory can
legitimately be unavailable. Synthetic names do not repair missing unwind
information or reconstruct register values that the debugger cannot recover.

### Automatic parameter propagation

As an alternative to manually describing parameter locations:

```dbgcmd
dx @$f.Parameters.PropagateLiveRangesFromCallingConvention()
dx -r3 @$f.Parameters
```

Automatic propagation currently supports the **standard Windows AMD64 calling
convention**, using disassembly to trace parameter locations. It does not infer
the prototype, discover local variables, or support every ABI/optimization.
Supply the correct ordered parameter types first.

**This operation clears existing live ranges of every parameter before
propagating**, and failure can leave them cleared. Preserve any manual recipe
before using it; do not run it after manual corrections unless replacement is
intended. Check the resulting ranges against disassembly, especially joins,
loops, custom conventions, hidden parameters, and split code. Use manual ranges
when propagation is unsupported or untrustworthy.

## Revise, reuse, and replay

Builder collections are iterable; do not assume they are dictionaries keyed by
name. Keep returned objects, use `Types.FindByName`, or filter an iterable:

```dbgcmd
dx @$node = @$s.Types.FindByName("NODE", false)
dx @$length = @$node.Fields.First(f => f.Name == "Length")
dx @$length.IsAutomaticLayout = false
dx @$length.Offset = 0x18
dx @$length.Type = "unsigned int"
```

Turning off automatic layout freezes a field's current computed offset before
you change it. Setting an automatic field's `Offset` directly throws.

| Object | Supported edits relevant to reconstruction |
|---|---|
| Field | `Type`, `IsAutomaticLayout`, manual `Offset`, `BitFieldLength`, manual `BitFieldPosition`; `MoveBefore`, `Delete` |
| Enumerant | `Value`, `IsAutomaticLayout`; `MoveBefore`, `Delete`; use explicit values for known constants |
| Base class | `Type`, `IsAutomaticLayout`, manual `Offset`; `MoveBefore`, `Delete` |
| Global data | `Type`, `Offset`, `Delete` |
| Function | `ReturnType`, parameter/local creation, `Delete`; address ranges are read-only |
| Parameter/local | `Name`, `Type`, live-range edits, `Delete`; parameters also have `MoveBefore` |
| Live range | `Offset`, `Size`, `Location`, `Delete`, subject to range constraints |

Most symbol `Name`/`QualifiedName` properties are read-only; parameter/local
`Name` is the exception above. There is no general rename operation. To correct
a function extent, retain its existing name, qualified name, and reconstruction
recipe, delete that function, and recreate its scope and ranges under those same
names. Avoid duplicate names: repeated creation is not an upsert and can produce
ambiguous/inconsistent lookup.

When deleting items from a collection in JavaScript, snapshot it first
(`Array.from(variable.LiveRanges)`, for example), then call `Delete()` on the
snapshot's elements; deleting while walking the live collection can skip items.
Deleting a type can orphan dependent fields, pointers, globals, and typed views.
Prefer editing the existing type and reacquiring views over deleting shared
types. There is no exposed symbol-set `Reset`, `Delete`, `Save`, or PDB export API.

For repeatable work, keep a debugger command/JavaScript recipe with the module
build identity, RVAs, layouts, evidence, and confidence. Reapply only after
checking the binary identity and current module base. Do not persist transient
heap addresses as if they were stable across runs. Reuse an existing symbol set,
verify definitions before appending, and stop on mismatches rather than silently
overwriting another reconstruction. These symbols live in the debugger; do not
promise they survive reopening a target or restarting the debugger.

In a debugger JavaScript function, the equivalent access pattern is:

```javascript
function getSymbols(moduleName, autoImport) {
    const module = host.currentProcess.Modules.getValueAt(moduleName);
    let symbols = module.SymbolBuilderSymbols;
    if (symbols === undefined || symbols === null) {
        symbols = host.namespace.Debugger.Utility.SymbolBuilder.CreateSymbols(
            module, { AutoImportSymbols: autoImport });
    }
    return symbols;
}

function initializeScript() {
    return [new host.apiVersionSupport(1, 7)];
}
```

Load the recipe with `.scriptload C:\path\to\reconstruct.js` and call its
functions via `dx @$scriptContents.functionName(...)`. Keep target operations
inside explicitly invoked functions, not `initializeScript`. Reload the module
after first creating its set. Use `host.namespace` for the builder; native
`host.evaluateExpression` is not a substitute for the debugger data model.

## Diagnose failures without fabricating success

| Symptom | Check/action |
|---|---|
| `CreateSymbols` rejects the module | Verify process/module selection and reuse an existing `SymbolBuilderSymbols` set |
| Type cannot be found | Define dependencies in this set; check exact names and import availability; do not assume Windows typedefs or full C headers are built in |
| `dt`/`dx` still shows old symbols | Reload that module, verify the selected provider, and reacquire typed objects |
| Wrong fields or array elements | Recheck field offsets, widths, total stride, alignment, packing, and target bitness |
| `dv` is empty/unavailable | Verify function extent, selected frame/IP, live ranges, location grammar, and captured memory/registers |
| A range is rejected | Check function-relative offsets, byte lengths, ordering, and overlap with existing ranges |
| Automatic promotion/propagation fails | Check disassembler availability, readable code, supported ABI, and function boundaries; use explicit extents/manual ranges |

For additional API help, inspect live data model objects with `dx -v`, for
example `dx -v Debugger.Utility.SymbolBuilder` or `dx -v @$s.Types`.
Do not invent APIs for header parsing, member functions, arbitrary function
types, writable function address ranges, packing, or symbol serialization.

Finish by reporting what was actually added/changed, which observations it
explains, how it was checked, and what remains uncertain. Distinguish inferred
metadata from original compiler symbols and a proposed recipe from one executed
successfully in a debugger.
