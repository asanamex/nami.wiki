# Wave Guide: Patching Game Methods

Wave changes what a game method does when it runs.
You do not need Unity modding experience for this page.
Read each part in order. Each action has numbered steps and an expected output.

Sources for every rule on this page (read before writing it):

- `src/Nami.Wave/Wave.Patch.cs`
- `src/Nami.Wave/Wave.cs`
- `src/Nami.Wave/Wave.Il2Cpp.cs`
- `src/Nami.Wave/Wave.Transpile.cs`
- `src/Nami.Wave/Wave.Fast.cs`
- `src/Nami.Wave/Internal/PatchedBodyBuilder.cs`
- `src/Nami.Tide/TideValue.cs`
- `docs/wave.md`
- `docs/tide.md` section 9 and Typed hook arguments
- `samples/TideProbeIl2CppPatch/TideProbeIl2CppPatchPlugin.cs` stages A to J

Terms used on this page:

| Term | Meaning |
|---|---|
| Target | The game method you want to change |
| Prefix | Your code that runs before the target |
| Postfix | Your code that runs after the target |
| Skip | Do not run the original target body |
| Owner | Your mod id string, for example `"my.mod"` |
| Hook | A patch entry owned by one mod on one method |
| Tide | The call API: you call into the game, you do not change it |

## 1. When to hook, and when to call Tide instead

Use this table first. Pick one row.

| Goal | Tool | Why |
|---|---|---|
| Read a value or call a game method once per frame | Tide `GameClass` or `GameObject` | No patch needed, less risk |
| Run many Tide calls at once | Tide `TideBatch` | One round trip for many ops |
| Change what a C# (CoreCLR, Mono lane excluded) game method does | `Wave.Patch` | This is the managed patch engine |
| Change what an IL2CPP game method does (native code in `GameAssembly.dll`) | `WaveIl2Cpp.Hook`, `HookFull`, or `HookTyped` | `Wave.Patch` cannot patch native IL2CPP code (`src/Nami.Wave/Wave.Il2Cpp.cs`, `docs/tide.md` section 9) |
| Change the game's IL instructions themselves | `Wave.Transpile` or the `transpiler` argument of `Wave.Patch` | Cursor based IL rewrite (`src/Nami.Wave/Wave.Transpile.cs`) |

Rule 1: if you only need to read or call, use Tide and stop here.
Rule 2: if the game is an IL2CPP title, use only `WaveIl2Cpp` for patching.
Rule 3: if the game is a CoreCLR title, use `Wave.Patch`.

How to tell which game you have:

1. Check `Tide.ActiveBackend` in your plugin startup code.
2. If it equals `Tide.Backend.Il2Cpp`, follow Parts 4 to 6 of this page.
3. If not, follow Parts 2 and 3.

Expected output: you know which of `Wave.Patch` or `WaveIl2Cpp` your mod needs.

## 2. Patch a CoreCLR method with prefix and postfix

`Wave.Patch` copies the target IL into a generated method and injects your prefix and postfix calls (`src/Nami.Wave/Internal/PatchedBodyBuilder.cs`, `docs/wave.md` M2 section).
You write normal C# delegates. Parameter NAMES decide what you get.

### 2.1 Minimal prefix (watch only)

Follow these steps:

1. Get the target `MethodInfo` with reflection.
2. Call `Wave.Patch` with a `prefix` delegate.
3. Use your mod id as `owner`.
4. Run the game and trigger the target.

```csharp
using Nami.Wave;

// Example: watch Player.TakeDamage(int amount).
Wave.Patch(takeDamage, owner: "my.mod",
    prefix: (int amount) => { Log($"hit for {amount}"); });
```

Expected output: the game behaves as before, and your log line prints on every hit.
The parameter name `amount` must match the target parameter name exactly (`src/Nami.Wave/Internal/PatchedBodyBuilder.cs` method `FindParamIndex`).

### 2.2 Convention table (names matter)

| Your hook parameter | Meaning | Allowed on |
|---|---|---|
| `Player __instance` | The receiver (`this`) on instance targets | Prefix and postfix |
| `int amount` (any target parameter name) | That argument, by value only | Prefix and postfix |
| `ref int __result` or `int __result` | The return value; `ref` lets a postfix rewrite it | Postfix only, and only on value returning methods |
| `out object __state` (prefix) and `ref object __state` (postfix) | Per call state threaded from prefix to postfix; must be `object` by ref | Prefix plus postfix pair |
| `object[] __args` | All arguments including `this` as an array | Prefix and postfix |

Rules verified in `src/Nami.Wave/Internal/PatchedBodyBuilder.cs`:

1. Target parameters match by name, and are by value only. A `ref` hook parameter on a target parameter throws `NotSupportedException`.
2. `__result` on a prefix, or on a void method, throws `InvalidOperationException`.
3. `__result` with the wrong type throws `InvalidOperationException`. A `ref` `__result` of type `object` is allowed when the return type is a value type (boxing read and write).
4. `__state` must be `out object` (prefix) or `ref object` (postfix). Any other type throws.
5. `__args` must be exactly `object[]`. Any other type throws.
6. Unknown parameter names throw `InvalidOperationException`.
7. `__instance` on a static target throws `InvalidOperationException`.
8. `__instance` with the wrong class type throws. `object` is accepted for class receivers.
9. A postfix must return `void`. A prefix must return `void` or `bool`. Anything else throws.

Cost warning (from `docs/wave.md`): declaring `__args`, or writing `__state`, allocates per call. All other shapes allocate nothing on the call path.

### 2.3 Skip the original with `false`

A prefix that returns `bool` votes on skipping:

1. Return `false` from the prefix to skip the original body.
2. Return `true` to let the original run.
3. Postfixes still run even when the original was skipped.

```csharp
// Skip damage while a shield flag is on.
Wave.Patch(takeDamage, owner: "my.mod",
    prefix: (int amount) => { return !shieldOn; });
```

Expected output when `shieldOn` is true: no damage happens, postfixes still run.
When `shieldOn` is false: the game behaves normally.

Implementation note (`src/Nami.Wave/Internal/PatchedBodyBuilder.cs` method `EmitDelegateCall`): the emitted code computes `skip |= !result`. Any prefix returning `false` sets the skip flag.

### 2.4 Rewrite the result with `ref __result`

1. Add a `postfix` with a `ref` `__result` parameter typed as the return type.
2. Assign the new value inside the postfix.
3. Trigger the target.

```csharp
Wave.Patch(takeDamage, owner: "my.mod",
    prefix: (int amount) => { Log($"hit for {amount}"); },
    postfix: (ref int __result) => { __result = Math.Min(__result, 1); });
```

Expected output: the caller sees at most 1 damage, no matter what the original computed.

### 2.5 Pass data from prefix to postfix with `__state`

1. Declare `out object __state` on the prefix and assign it.
2. Declare `ref object __state` on the postfix and read it.
3. Use the same `Wave.Patch` call for both.

```csharp
Wave.Patch(takeDamage, owner: "my.mod",
    prefix: (int amount, out object __state) => { __state = Stopwatch.StartNew(); },
    postfix: (ref object __state, ref int __result) =>
    {
        var sw = (Stopwatch)__state;
        Log($"damage took {sw.ElapsedMilliseconds} ms");
    });
```

Expected output: each call logs its own timing. State never leaks between calls (one `__state` local per call, `src/Nami.Wave/Internal/PatchedBodyBuilder.cs` method `Build`).

### 2.6 Multi owner order and Unpatch

Several mods can patch the same method. Order is fixed:

| Phase | Order |
|---|---|
| Prefixes | Oldest first (registration order) |
| Postfixes | Newest first (reverse, unwinds like a stack) |
| Transpilers | Registration order, each sees the previous output |

Verified in `src/Nami.Wave/Internal/PatchedBodyBuilder.cs` (prefix loop runs `0` to `Count`, postfix loop runs `Count - 1` down to `0`) and `docs/wave.md` M2 section.

Remove your patch:

1. Call `Wave.Unpatch(target, "my.mod")` to remove one owner. The body is rebuilt for the rest.
2. When the last owner is removed, the original bytes are restored exactly (`docs/wave.md` M2 section).
3. Call `Wave.UnpatchAll("my.mod")` to remove all your patches at once.
4. Call `Wave.IsPatched(target, "my.mod")` to test if your patch is present.
5. Call `Wave.GetPatchEngine(target)` to see the live strategy: `None`, `Fast`, or `ILCopy` (`src/Nami.Wave/Wave.Fast.cs`, `src/Nami.Wave/Wave.Patch.cs`).

```csharp
Wave.Unpatch(takeDamage, "my.mod");
```

Expected output: the game behaves as if your mod never patched that method.

Error rules (`src/Nami.Wave/Wave.Patch.cs`):

| Call | Result |
|---|---|
| No prefix, postfix, or transpiler given | `ArgumentException` |
| Same owner patches the same target twice | `InvalidOperationException` |
| Open generic definition patched directly | Actionable error naming the closing overload below |

### 2.7 Open generics

Open generic definitions have no machine code and cannot be patched directly:

1. Call the closing overload: `Wave.Patch(definition, typeArguments, owner, prefix, postfix)`.
2. It returns the closed `MethodInfo`.
3. Hand that closed method to `Wave.Unpatch` to remove the patch.

```csharp
var closed = Wave.Patch(genericDefinition, new[] { typeof(int) }, "my.mod",
    prefix: (int x) => { Log($"x={x}"); });
Wave.Unpatch(closed, "my.mod");
```

Expected output: the closed instantiation is patched; other instantiations are untouched.

## 3. Legacy `Wave.Hook` scope (old entry point)

`Wave.Hook` is frozen and kept for old code. New code should use `Wave.Patch` (`src/Nami.Wave/Wave.cs`, `docs/wave.md` M1 section).

| Fact | Value |
|---|---|
| Allowed targets | Parameterless `void` methods only |
| Gate | `Func<bool>`: runs before the original; `true` skips the original |
| Observer | `Action`: runs before the original (or before a skip), right after its own owner gate; never skips |
| Order | LIFO: newest owner runs first; each owner runs gate then observer |
| Skip rule | All gates run; any `true` wins and the original is skipped |
| Throwing callback | Swallowed (best effort); the game keeps running |
| Duplicate | Same owner twice on the same target throws |
| Shares chain | `Hook` and `Patch` entries on one method compose (one unified site) |

Example (`docs/wave.md` M1 section):

```csharp
using Nami.Wave;

Wave.Hook(method, owner: "my.mod.id", observer: () => Log("pinged"));
Wave.Hook(method, owner: "my.mod.id", gate: () => !enabled);
Wave.Unhook(method, "my.mod.id");
Wave.UnhookAll("my.mod.id");
```

Expected output: `observer` logs on every call; `gate` returning `true` skips the original; `Unhook` restores exact bytes when the last entry leaves.

## 4. IL2CPP raw hook: `WaveIl2Cpp.Hook`

Use this on IL2CPP titles only. It installs a dispatch stub detour over native game code (`docs/tide.md` section 9, `src/Nami.Wave/Wave.Il2Cpp.cs` method `Hook`).

Limits:

| Fact | Value |
|---|---|
| Exposed args | Up to 4 register args (`argCount` 0 to 4; more throws `ArgumentOutOfRangeException`) |
| `args[0]` on instance methods | `this` (an `Il2CppObject*`) |
| `args[0]` on static methods | The first parameter |
| Stack args (5th and later) | Not exposed here; use `HookFull` |
| Skip return value | 0 (the fast path returns 0 when you skip) |
| Callback thread | Game main thread (window proc executor); do not block |
| Install requirement | Game window must exist; call `Tide.EnsureReady()` first |
| Failure | Throws `Il2CppHookException`, never corrupts |

Steps (mirrors sample stages A to D in `samples/TideProbeIl2CppPatch/TideProbeIl2CppPatchPlugin.cs`):

1. Call `Tide.EnsureReady()` and wait until it returns true.
2. Install the hook with assembly, namespace, class, method, arity, callback, owner.
3. Return `false` from the callback for pass through, `true` to skip.
4. Dispose the hook to restore the exact original bytes.

```csharp
using Nami.Wave;

Tide.EnsureReady();
var hook = WaveIl2Cpp.Hook(
    "mscorlib", "System", "Environment", "get_TickCount",
    0, OnTick, "my.mod");

unsafe bool OnTick(nint instance, nint* args, int argCount)
{
    Log("tick called");
    return false; // false runs the original; true skips it (caller gets 0)
}
```

Expected output per stage (from the sample):

| Stage | Action | Expected output |
|---|---|---|
| A | Call `get_TickCount` with no hook | Real nonzero values |
| B | Hook, return `false`, call 5 times | 5 real values, callback fired 5 times |
| C | Return `true` once | Caller gets 0 |
| D | `hook.Dispose()`, call again | Real values, callback never fires |

The callback signature is `bool Il2CppHookCallback(nint instance, nint* args, int argCount)` (`src/Nami.Wave/Wave.Il2Cpp.cs`). Throwing inside the callback is contained and treated as "do not skip".

## 5. IL2CPP full hook: `WaveIl2Cpp.HookFull`

Use this when you need stack args (5th and later) or you need to see or change the result.
It exposes up to 12 args and a 2 slot result pointer (`src/Nami.Wave/Wave.Il2Cpp.cs` method `HookFull`, `docs/tide.md` section 9).

| Fact | Value |
|---|---|
| `argCount` range | 0 to 12 (registers first, then caller stack args); else `ArgumentOutOfRangeException` |
| `result` pointer | 2 slots: slot 0 holds rax bits, slot 1 holds xmm0 bits |
| `returnKind` values | `Void`, `I32`, `I64`, `F32`, `F64` (`Il2CppReturnKind`) |
| Which slot to read or write | rax slot (slot 0) for `Void`, `I32`, `I64`; xmm0 slot (slot 1) for `F32`, `F64` |
| Prefix | Runs first; return `true` to skip (optionally write the result slot first for a replacement value) |
| Postfix | Runs after the original with the observed result; rewrite the slot to change what the caller gets |
| At least one of prefix or postfix | Required, else `ArgumentException` |
| Callback thread and install | Same as `Hook`: game main thread, needs `Tide.EnsureReady()` |

Steps (mirrors sample stage F on `System.Math.Max`):

1. Call `Tide.EnsureReady()`.
2. Call `HookFull` with `argCount`, `returnKind`, prefix or postfix, owner.
3. In the postfix, read `result[0]` for integer kinds.
4. To rewrite, assign the slot before returning.
5. Dispose to restore exactly.

```csharp
using Nami.Wave;

Tide.EnsureReady();
var hook = WaveIl2Cpp.HookFull(
    "mscorlib", "System", "Math", "Max", 2,
    WaveIl2Cpp.Il2CppReturnKind.I32,
    prefix: null, postfix: OnMaxPostfix, "my.mod");

unsafe void OnMaxPostfix(nint instance, nint* args, int argCount,
    nint* result, WaveIl2Cpp.Il2CppReturnKind kind)
{
    int observed = (int)result[0]; // the REAL result, e.g. 7 for Max(3,7)
    Log($"max was {observed}");
    // result[0] = 42; // uncomment to make the caller receive 42
}
```

Expected output (from the sample): `Max(3,7)` returns 7 and the postfix observes 7; with the rewrite line on, the caller receives the rewritten value while the postfix still saw the original 7 first. Note from the sample: the resolved `Max` overload returns a byte, so only the low byte of a rewritten integer reaches the caller through that overload.

## 6. IL2CPP typed hook: `WaveIl2Cpp.HookTyped`

This is the recommended IL2CPP path for most mods. You work with `TideType` and `TideValue` (the same vocabulary as `GameClass` and `GameObject`) instead of raw pointers (`src/Nami.Wave/Wave.Il2Cpp.cs` method `HookTyped`, `docs/tide.md` Typed hook arguments).

### 6.1 The explicit shape (including zero parameters)

You must pass the exact user parameter shape. There is no guessing:

| Fact | Value |
|---|---|
| `parameterTypes` | Exact user parameter `TideType` list; empty array means a zero parameter method |
| `returnType` | `TideType` or null; null infers from metadata (native `expectedReturn` is -1) |
| Max user args | 12; more throws `ArgumentOutOfRangeException` |
| `this` receiver | Not in the user indices; use `This` (section 6.3) |
| At least one callback | Prefix or postfix required, else `ArgumentException` |

```csharp
using Nami;
using Nami.Wave;

// TakeDamage(int) returning void.
using var hook = WaveIl2Cpp.HookTyped(
    "Assembly-CSharp", "Game", "Player", "TakeDamage",
    new[] { TideType.I32 }, TideType.Void,
    prefix: context =>
    {
        int damage = context.GetArgument(0).Int32;
        context.SetArgument(0, TideValue.FromInt(Math.Min(damage, 1)));
        return false; // false runs the original; true skips it
    },
    postfix: null,
    owner: "my.mod");
```

Expected output: every `TakeDamage` call is clamped to at most 1 before the original runs.

The `TideType` vocabulary (`src/Nami.Tide/TideValue.cs`):

| Tag | Meaning |
|---|---|
| `Void` | No value |
| `I32` | 32 bit int (also 8 and 16 bit ints, normalized) |
| `I64` | 64 bit int |
| `R4` | Float |
| `R8` | Double |
| `Bool` | Boolean |
| `String` | UTF-8 string |
| `Object` | Object reference (class, array, generic instance, `System.Object` slot) |

### 6.2 Read and write args and results (generic helpers)

| Method | Purpose |
|---|---|
| `GetArgument(i)` and `SetArgument(i, TideValue)` | Raw typed access by user index |
| `GetArgument<T>(i)` and `SetArgument<T>(i, value)` | Generic access: `int`, `long`, `float`, `double`, `bool`, `string`, `GameObject`, enums |
| `GetResult()` and `SetResult(TideValue)` | Raw typed result access |
| `GetResult<T>()` and `SetResult<T>(value)` | Generic result access (same type set) |
| `GetArgumentType(i)`, `ResultType`, `ArgumentCount`, `IsInstanceMethod` | Shape queries |
| `GetString(i)` and `GetResultString()` | Copy a native UTF-8 string and free the native buffer before the callback returns |
| `GetObject(i)` and `GetResultObject()` | Borrowed object read (section 6.3 rules apply) |

Verified in `src/Nami.Wave/Wave.Il2Cpp.cs` class `Il2CppHookContext`. Enum mapping: enums convert through their underlying `int` or `long`. Passing `null` to a generic setter writes the null shape for that slot (string null for `String` slots, handle 0 otherwise).

Steps (mirrors sample stage H on `Math.Max`):

1. Install `HookTyped` with the exact shape plus prefix and postfix.
2. In the prefix, read args with `GetArgument<int>(0)` and `GetArgument<int>(1)`.
3. To change the live call, call `SetArgument(1, 10)` and return `false`.
4. In the postfix, read the real result with `GetResult<int>()`.
5. To change what the caller gets, call `SetResult(value)`.

Expected output (from the sample): prefix sees `(3,7)` and postfix sees `7`; with the arg rewrite the call becomes `Max(3,10)` and returns 10; with the result rewrite the caller receives the rewritten value while the postfix first saw the original 7 (same low byte note as section 5 for that overload).

### 6.3 Borrowed `This` (do not Dispose)

For instance methods, the receiver is exposed as `This`:

1. Read `context.This` for the receiver. It is null on static methods.
2. Use it only inside the callback. It dangles after the callback returns.
3. Do NOT `Dispose` it. The native frame frees its temporaries after dispatch with `nami_il2cpp_hook_frame_cleanup`. `Dispose` on a borrowed wrapper is a no op guard, but the handle still dangles after the callback (`src/Nami.Wave/Wave.Il2Cpp.cs` class `Il2CppHookContext`).
4. The same rule covers `GetObject`, `GetResultObject`, and `GetArgument<GameObject>`: borrowed reads, valid during the callback only.

Sample proof (stage I): `HookTyped` on `GameObject.GetInstanceID` with `Array.Empty<TideType>()` as the exact zero argument shape. The prefix reads `This`, calls `Dispose` as a guard test (must not throw or double free), and the postfix result equals the Tide driven `GetInstanceID` value.

Expected output: nonzero id, `This` seen at least once, dispose guard never throws, postfix result equals the id.

### 6.4 Object slot boxing (including the string path)

Writes to `Object` slots accept more than objects (`docs/tide.md` Typed hook arguments, `src/Nami.Wave/Wave.Il2Cpp.cs` methods `ToHookValue` and `SetArgument`):

| Write | How the native side materializes it |
|---|---|
| `string` | `string_new` (there is also a `SetArgument(index, string)` overload that pins and frees the UTF-8 buffer for you) |
| `int`, `long`, `float`, `double`, `bool` | Boxed through the shared boxing table (same rule as Tide object param calls) |
| `GameObject` | Its handle |
| Anything else | Refused |

Sample proof (stage J): `HookTyped` on `Debug.Log(object)` with shape `new[] { TideType.Object }`. The prefix checks `GetArgumentType(0) == TideType.Object`, then calls `SetArgument(0, TideValue.FromInt(42))` to replace the string arg with a boxed int. The game stays alive and keeps logging.

Expected output: prefix fires at least once, sees an `Object` slot, the boxed int is written, the game keeps running.

### 6.5 Refusal list (verbatim)

The native installer refuses these before any detour is installed (`docs/tide.md` Typed hook arguments):

> `ref`/`out`, arbitrary structs, generic or inflated methods, hidden structure returns, virtual methods, and ambiguous or unsupported overloads are refused before patch installation.

What this means in practice:

| Case | What happens |
|---|---|
| `ref` or `out` parameter | Refused (needs a pointer to value ABI) |
| Arbitrary struct (non enum value type) | Refused; enums are the only supported value types and normalize to their underlying integer |
| Generic or inflated method | Refused (hidden context ABI cannot be proven; the trailing `MethodInfo*` metadata slot is accounted for) |
| Hidden struct return | Refused |
| Virtual method | Refused |
| Two overloads with the same Tide visible signature | Refused as ambiguous; supply exact `TideType` arguments |
| No overload matches your shape | Refused as no matched overload |

Also refused: more than 12 user args, and (UNVERIFIED: exact native error codes surface in `nami/native/nami-tide.log`; the managed side throws `Il2CppHookException` with the code number).

### 6.6 Remove typed and raw hooks

| Call | Effect |
|---|---|
| `hook.Dispose()` | Removes that hook and restores the original bytes; idempotent (safe to call twice) |
| `WaveIl2Cpp.UnhookAll("my.mod")` | Removes every raw and typed hook owned by `"my.mod"` |

```csharp
hook.Dispose();
WaveIl2Cpp.UnhookAll("my.mod");
```

Expected output: game methods behave as before your mod loaded; your callbacks never fire again.
Note: typed native stubs are retired rather than freed on unhook so an in flight callback cannot race code reclamation; this is a bounded process lifetime cost (`docs/tide.md` Typed hook arguments).

## 7. Transpilers: rewrite the IL body itself

Use a transpiler when a prefix or postfix is not enough, for example to change an operator inside the method. Transpilers run before prefix and postfix wrapping, in registration order, each seeing the previous output (`src/Nami.Wave/Wave.Transpile.cs`, `src/Nami.Wave/Internal/PatchedBodyBuilder.cs` method `Build`).

The cursor is an insertion point between instructions, never a list index. Branch targets are first class `WaveIlLabel` objects anchored to nodes, so inserting or removing code elsewhere can never redirect a jump.

### 7.1 Cursor basics

| Operation | What it does |
|---|---|
| `Current` | The instruction right after the cursor point (null at the end) |
| `Next()` and `Prev()` | Step over or step back one instruction |
| `Goto(op)` or `Goto(match)` or `Goto(originalOffset)` | Move the point before the first match at or after the point; returns `false` and does not move when absent |
| `GotoLabel(label)` | Jump the point to an anchored label |
| `DefineLabel()`, `MarkLabel(label)`, `AnchorHere()` | Create and anchor branch targets |
| `Emit(op, operand)` | Insert before `Current`; the point stays so sequential emits keep order |
| `Remove()` | Delete `Current`; labels and exception block edges re anchor to the successor |
| `Replace(op)` or `Replace(op, operand)` | Change `Current` opcode (and optionally operand) |
| Branch operands | Must be `WaveIlLabel` (single target) or `WaveIlLabel[]` (switch); raw offsets are rejected |

Steps:

1. Add a transpiler with `Wave.Transpile(target, "my.mod", il => { ... })` or pass `transpiler:` to `Wave.Patch`.
2. Inside, `Goto` the instruction you want.
3. `Emit`, `Remove`, or `Replace` at that point.
4. Run the game and check the changed behavior.

```csharp
using System.Reflection.Emit;
using Nami.Wave;

// Turn TakeDamage subtraction into addition (example shape).
Wave.Transpile(takeDamage, owner: "my.mod", il =>
{
    if (!il.Goto(OpCodes.Sub)) throw new Exception("Sub not found");
    il.Replace(OpCodes.Add);
});
```

Expected output: the method now adds where it used to subtract. If `Goto` returns `false`, your delegate should throw; the install fails loudly instead of patching the wrong place (`src/Nami.Wave/Internal/PatchedBodyBuilder.cs` wraps transpiler throws in `HookException`).

### 7.2 Transpiler conflicts (two mods edit the same IL)

Every edit is stamped with its owner. Editing IL another owner introduced (or already edited) still applies deterministically (later transpilers win) but records a `WaveTranspilerConflict` (`src/Nami.Wave/Wave.Transpile.cs`):

1. Subscribe to `Wave.TranspilerConflict` and log it.
2. Optionally read `Wave.RecentTranspilerConflicts` (bounded ring, newest last, max 256).

```csharp
Wave.TranspilerConflict += c =>
    Log($"transpiler clash on {c.Target}: {c.Modifier} edited {c.PriorOwner} IL ({c.Edit})");
```

Expected output: overlapping edits apply in order and you get a log line instead of silent wrong behavior. A throwing log handler is swallowed and never breaks patching.

## 8. Limits and caveats (read before shipping)

| Caveat | Rule | Source |
|---|---|---|
| Windows x64 only | The decoder and detour are x64 specific by design | `docs/wave.md` Scope |
| Tiny methods | Under 5 clean prologue bytes: refused with `HookException`, never corrupt; 5 to 13 bytes use a 5 byte near jump; 14 plus use the absolute jump | `docs/wave.md` Scope |
| Tiered JIT | Hook methods that are already hot and stable; warm the method before hooking; if the JIT replaces the body after hooking, the hook can be bypassed | `docs/wave.md` Scope |
| Fast path shape | Prefix only, static, max 4 params, each param and return reference free primitive, enum, `IntPtr`, or `UIntPtr`, no byref; anything richer takes the IL copy body automatically | `src/Nami.Wave/Wave.Fast.cs`, `docs/wave.md` |
| Fast skips | Return the type default; there is no postfix phase on the fast path | `docs/wave.md` |
| M1 frozen | `Wave.Hook` stays parameterless void only | `src/Nami.Wave/Wave.cs`, `docs/wave.md` |
| Ref returns | Untested on the CoreCLR copy path | `docs/wave.md` Scope |
| Exotic `calli` | Vararg, nested fnptr, and generic `calli` sites are refused with a precise error | `docs/wave.md` Scope |
| IL2CPP install | Game window must exist; call `Tide.EnsureReady()` first; callbacks run on the game main thread and must not block | `src/Nami.Wave/Wave.Il2Cpp.cs`, `docs/tide.md` |
| IL2CPP prologues | Under 5 clean bytes refuse; leaf getters and lazy init thunks are covered | `docs/tide.md` section 9 |

UNVERIFIED: exact native `nami_il2cpp_hook` numeric codes beyond -3 (main thread executor unavailable) were not rechecked against `native/native_stub.h` and `native/tide_il2cpp_patch.h` in this pass; the managed side reports the code number and points at `nami/native/nami-tide.log`.

## 9. Quick checklist before you ship a patch

1. I use Tide calls where a patch is not needed.
2. CoreCLR target: my hook parameter names match exactly, `__result` is postfix only, `__state` is `object` by ref.
3. My prefix returns `bool` only when I want skip semantics.
4. IL2CPP target: I call `Tide.EnsureReady()` first and keep callbacks short and non blocking.
5. Typed hook: my `parameterTypes` array is the exact shape (empty for zero params), max 12.
6. I never store `This`, `GetObject`, or string reads past the callback.
7. I dispose hooks on unload, or use `UnhookAll` / `UnpatchAll` for my owner.
8. I log `Wave.TranspilerConflict` when I ship a transpiler.

Expected output: patches install, compose with other mods in a defined order, and uninstall restores the game exactly.
