# Tide Guide: Talk to the Game From Your Mod

Tide lets your mod read and change the game while it runs.
Your mod runs on Nami .NET. The game runs on Unity Mono or Unity IL2CPP.
Tide sends your request to the game main thread and brings back the answer.

Rule 1: every Tide call blocks until the game main thread runs it.
Rule 2: every Tide call runs on the game main thread, never on your thread.
Rule 3: a failed call throws. It never fails silently.

You need:

- The `Nami.Tide` package in your mod project.
- The game running under Nami (injected, not plain Steam launch).
- Tide enabled (see Step 1).

All Tide types live in the `Nami` namespace:

```csharp
using Nami;
```

| Type | What it is |
|---|---|
| `Tide` | Bridge status, log helper, simple static call helper |
| `GameClass` | One game class: static fields, static methods, new objects, find objects |
| `GameObject` | One live game object: instance fields and methods, must be disposed |
| `TideValue` | One typed argument or return slot |
| `TideType` | Tag for the type: `Void, I32, I64, R4, R8, Bool, String, Object` |
| `TideTypes` | Maps a C# type to a `TideType` |
| `TideArrays` | Reads and writes a game `System.Array` handle |
| `TideBatch` | Runs up to 256 ops in one main thread trip |
| `Tide.TideException` | The error Tide throws |

Sources: `src/Nami.Tide/Tide.cs`, `src/Nami.Tide/GameClass.cs`, `src/Nami.Tide/TideValue.cs`, `src/Nami.Tide/TideBatch.cs`, `native/loader/tide_abi.h`, `docs/tide.md`, `docs/modding.md`.

---

## 1. Enable Tide

Tide is opt in. Do these steps in order.

Step 1: open `<game>/nami/nami.json`.

Step 2: set this key:

```json
{
  "enableMonoBridge": true
}
```

Step 3: launch the game with Nami.

Step 4: open `nami.log`. Look for this line:

```
[boot] Tide bridge OK: Unity Debug.Log executed on the game main thread
```

Expected output:

- Line present: Tide works on this game.
- Line missing: check `nami/native/nami-tide.log` for the native reason.

Why a flag exists: the Mono path patches a live game export. It is verified on Unity Mono Windows x64 across four titles (2022.3 and Unity 6). The flag keeps it off unless you ask. Source: `docs/tide.md` section 3, `docs/modding.md` section 2.

---

## 2. Check the bridge before you call it

Do this at the top of `OnLoad`. Do not call Tide when the loader is missing.

| Member | What it answers | File |
|---|---|---|
| `Tide.IsAvailable` | True when `nami_loader.dll` is loaded in this process. False in unit tests. | `src/Nami.Tide/Tide.cs` |
| `Tide.ActiveBackend` | `Mono`, `Il2Cpp`, or `None`. Picked once on first use. IL2CPP means `GameAssembly.dll` was found. | `src/Nami.Tide/Tide.cs` |
| `Tide.IsReady` | True when ops can run now. Mono: true as soon as the loader is present. IL2CPP: true only after the game main window exists. | `src/Nami.Tide/Tide.cs` |
| `Tide.EnsureReady()` | Retries the IL2CPP window install. Returns the new `IsReady`. Call it in a loop on IL2CPP until true. | `src/Nami.Tide/Tide.cs` |

Pattern for every mod:

```csharp
public override void OnLoad()
{
    if (!Tide.IsAvailable)
        return;

    if (!Tide.EnsureReady())
    {
        Context.Log.Warn("Tide not ready yet, will retry on next tick.");
        return;
    }

    Tide.UnityLog("MyMod loaded");
}
```

Expected output:

- In game: message appears in Unity log.
- Outside game (unit test): `IsAvailable` is false, your mod skips Tide.
- IL2CPP early boot: `EnsureReady()` returns false until the game window exists. Retry later.

Notes:

- `Tide.ActiveBackend` installs the IL2CPP window drain on first read when IL2CPP is detected. Source: `src/Nami.Tide/Tide.cs` (`ActiveBackend` getter).
- On IL2CPP, `EnsureReady()` is the only extra step. Mono needs no retry. Source: `src/Nami.Tide/Tide.cs` (`IsReady`, `EnsureReady`).

---

## 3. Resolve a game class

Every static access starts with `Resolve`.

```csharp
var playerStats = GameClass.Resolve("Assembly-CSharp", "MyGame", "PlayerStats");
```

Rules:

1. Pass assembly, namespace, class name in that order.
2. Assembly works with or without `.dll`. `"Assembly-CSharp"` and `"Assembly-CSharp.dll"` both work.
3. `Resolve` is cheap. It only stores the three strings. Native lookup runs on first use and is memoized. Source: `src/Nami.Tide/GameClass.cs` (`Resolve`), `docs/tide.md` section 6 (member cache).
4. Names are case sensitive. A wrong name throws `TideException` with code `-1` when you use it.

Common Unity assemblies:

| Assembly | Holds |
|---|---|
| `Assembly-CSharp` | Game code |
| `UnityEngine.CoreModule` | `GameObject`, `Debug`, `Time`, `Application` |
| `mscorlib` or `System` | `System.Environment`, `System.Math` |

Example:

```csharp
var time = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Time");
float scale = time.GetStaticFloat("timeScale");
```

Expected output: `scale` holds the current time scale (normally `1.0`).

---

## 4. Read and write static fields

Static means shared by the whole class, not tied to one object. Fields and properties both work. If the name is not a field, Tide tries the property getter or setter. Source: `docs/tide.md` section 6 (property fallback).

### 4a. Typed static getters

| Method | Reads | Returns |
|---|---|---|
| `GetStaticInt(field)` | int | `int` |
| `GetStaticLong(field)` | long | `long` |
| `GetStaticFloat(field)` | float | `float` |
| `GetStaticDouble(field)` | double | `double` |
| `GetStaticBool(field)` | bool | `bool` |
| `GetStaticString(field)` | string | `string?`, null when game value is null |
| `GetStaticObject(field)` | Unity object | `GameObject`, you own it, dispose it |

Example:

```csharp
var app = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Application");
bool bg = app.GetStaticBool("runInBackground");
string? version = app.GetStaticString("unityVersion");
```

Expected output: `bg` is true or false. `version` is text like `2022.3.5f1` or null.

### 4b. Typed static setters

| Method | Writes |
|---|---|
| `SetStaticInt(field, value)` | int |
| `SetStaticLong(field, value)` | long |
| `SetStaticFloat(field, value)` | float |
| `SetStaticDouble(field, value)` | double |
| `SetStaticBool(field, value)` | bool |
| `SetStaticString(field, value)` | string, null clears it |
| `SetStaticObject(field, value)` | Unity object, null writes a null handle |

Example:

```csharp
var time = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Time");
time.SetStaticFloat("timeScale", 0.5f);
```

Expected output: game runs at half speed. Set back to `1.0f` to undo.

### 4c. Disposal rule for static object reads

`GetStaticObject` gives you a new handle. You must dispose it.

```csharp
using var cam = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Camera")
    .GetStaticObject("main");
string? name = cam.GetString("name");
```

Wrong: keep the handle and never dispose it. Each leaked handle pins game memory.

Right: `using var` or `try` plus `Dispose()`.

---

## 5. Generic static access: `Get<T>`, `Set<T>`, `Call<TResult>`

Use generics when you do not want to pick the exact `GetStatic*` name. Tide picks the `TideType` for you with `TideTypes.Of<T>()`. Source: `src/Nami.Tide/GameClass.cs` (`Get<T>`, `Set<T>`, `Call<TResult>`), `src/Nami.Tide/TideValue.cs` (`TideTypes`).

Supported `T`:

| `T` | `TideType` used |
|---|---|
| `int` | `I32` |
| `long` | `I64` |
| `float` | `R4` |
| `double` | `R8` |
| `bool` | `Bool` |
| `string` | `String` |
| `GameObject` | `Object` |
| enum with int storage | `I32` |
| enum with long storage | `I64` |

Any other `T` throws `NotSupportedException` before any game call runs.

Examples:

```csharp
var app = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Application");

// Same as GetStaticBool("runInBackground"):
bool bg = app.Get<bool>("runInBackground") ?? false;

// Same as SetStaticBool:
app.Set("runInBackground", true);

// Static call that returns a value:
int args = app.Call<int>("get_targetFrameRate");
```

Disposal and ownership rules:

- `Get<string>` copies the native string and frees the native buffer for you. No extra free step.
- `Get<GameObject>` gives you a new handle. Dispose it like `GetStaticObject`.
- `Set<T>` with a `GameObject` value passes the handle. It does not take ownership. You still dispose your wrapper.

---

## 6. Call static methods

Static calls take `TideValue` arguments. Build each argument with a factory (see section 9).

### 6a. Void static calls (no return value)

| Method | Args |
|---|---|
| `CallStatic(method)` | 0 args |
| `CallStatic(method, a0)` | 1 arg |
| `CallStatic(method, a0, a1)` | 2 args |
| `CallStatic(method, a0, a1, a2)` | 3 args |
| `CallStaticVoid(method, TideValue[])` | Any count, pass an array |

Example 1: no args.

```csharp
var math = GameClass.Resolve("Assembly-CSharp", "MyGame", "SaveSystem");
math.CallStatic("SaveAll");
```

Example 2: one string arg. `Debug.Log(object)` takes one object, so a string works.

```csharp
var debug = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Debug");
debug.CallStatic("Log", TideValue.FromString("hello from my mod"));
```

Expected output: text appears in the Unity log.

Example 3: N args with an array.

```csharp
debug.CallStaticVoid("Log", new[] { TideValue.FromString("n args path") });
```

### 6b. Static calls with a return value

| Method | Use |
|---|---|
| `CallStaticValue(method, TideValue[], returnType)` | You pick the `TideType` |
| `Call<TResult>(method, params TideValue[])` | Tide picks the `TideType` from `TResult` |

Example with `TideType`:

```csharp
TideValue ret = math.CallStaticValue("Add", new[] { TideValue.FromInt(2), TideValue.FromInt(3) }, TideType.I32);
int sum = ret.Int32;
```

Example with generics (simpler):

```csharp
int sum = math.Call<int>("Add", TideValue.FromInt(2), TideValue.FromInt(3)) ?? 0;
```

Disposal rule:

- `CallStaticValue` with `TideType.String`: copy `ret.String`, then call `ret.FreeNativeReturn()`.
- `CallStaticValue` with `TideType.Object`: wrap with `GameObject.FromHandle(ret.Handle)` and dispose the wrapper later.
- `Call<TResult>` with `string` or `GameObject` handles both steps for you (string freed, object wrapped). Source: `src/Nami.Tide/GameClass.cs` (`Convert<T>`).

### 6c. Helpers `Tide.UnityLog` and `Tide.InvokeStatic`

| Helper | What it does | Backend note |
|---|---|---|
| `Tide.UnityLog(message)` | Calls `Debug.Log(object)` | Mono: direct native export. IL2CPP: routed through the typed call op. Returns false instead of throwing on failure. Source: `src/Nami.Tide/Tide.cs`. |
| `Tide.InvokeStatic(assembly, ns, klass, method)` | Calls a static method with zero args | Same routing rule. Returns true when the method ran without a game exception. |

```csharp
Tide.UnityLog("mod loaded");
Tide.InvokeStatic("Assembly-CSharp", "MyGame", "SaveSystem", "SaveAll");
```

Use these for one line probes. Use `GameClass` for everything typed.

---

## 7. Create objects: `NewObject`

`NewObject` runs the parameterless constructor (`.ctor`) and returns a live handle.

```csharp
var goClass = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "GameObject");
using var go = goClass.NewObject();
int id = go.CallIntMethod("GetInstanceID");
Tide.UnityLog($"made GameObject #{id}");
```

Rules:

1. Caller owns the handle. Dispose it. `using var` is the normal pattern.
2. A zero handle means failure. The wrapper throws rather than returning a dead object on most paths, but always check for null where the signature allows it.
3. The new object is a real game object. For `GameObject`, it enters the scene like `new GameObject()` in game code. UNVERIFIED: exact scene placement and naming defaults for a Tide-created `GameObject` beyond the verified handle and `GetInstanceID` steps in `docs/tide.md` section 4. Mark any extra claim UNVERIFIED rather than guessing.

Expected output: Unity log shows `made GameObject #<number>`.

---

## 8. Find live scene objects: `FindObject`

`FindObject` returns the first loaded object of that class, or null when none exists.

```csharp
var cameraClass = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Camera");
using var cam = cameraClass.FindObject();
if (cam is not null)
{
    string? name = cam.CallStringMethod("get_name");
    Tide.UnityLog($"found camera {name}");
}
```

Rules you must follow:

1. It finds active objects only.
2. It needs a visible game window. During early boot or with no window, it fails. Call `Tide.EnsureReady()` first and retry later on IL2CPP.
3. It runs at a frame boundary through the window executor on Mono (`nami_tide_object_op_window`, 30 second timeout). Do not call it in a tight loop. Source: `src/Nami.Tide/Tide.cs` (`NativeObjectOpWindow`), `src/Nami.Tide/GameClass.cs` (`FindObject`), `native/loader/tide_abi.h` (`TideCall_FindObject`), `docs/tide.md` section 8.
4. Never call the singular `Object.FindObjectOfType` yourself through Tide. That wrapper aborts the process (`0xe0000001`) when called from outside game code. Tide's `FindObject` uses the plural `FindObjectsOfType` plus element 0, which is safe. Source: `docs/tide.md` sections 7 and 8.
5. `GameObject.Find(name)` (name search) is a separate method. It runs through the normal invoke path, not the window path. Source: `docs/tide.md` section 8.
6. Caller owns the returned handle. Dispose it.

Expected output on a normal scene: the same camera that `Camera.main` returns (often named `Main Camera` or `MainCamera`). Source: `docs/tide.md` section 4.

---

## 9. Instance access: `GameObject`

`GameObject` is an opaque handle to one live game object. The number inside (`HandleValue`) is a 64 bit handle into a native table backed by Mono GCHandles (Mono) or IL2CPP GC handles (IL2CPP). Your code never touches raw game pointers. Source: `native/loader/tide_abi.h`, `docs/tide.md` section 6.

### 9a. Instance field getters

| Method | Reads |
|---|---|
| `GetInt(field)` | int |
| `GetLong(field)` | long |
| `GetFloat(field)` | float |
| `GetDouble(field)` | double |
| `GetBool(field)` | bool |
| `GetString(field)` | string, null when game value is null |
| `GetObject(field)` | Unity object, you own it |

```csharp
using var cam = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Camera")
    .GetStaticObject("main");
float fov = cam.GetFloat("fieldOfView");
```

### 9b. Instance field setters

| Method | Writes |
|---|---|
| `SetInt(field, value)` | int |
| `SetLong(field, value)` | long |
| `SetFloat(field, value)` | float |
| `SetDouble(field, value)` | double |
| `SetBool(field, value)` | bool |
| `SetString(field, value)` | string, null clears |
| `SetObject(field, value)` | Unity object, null writes null |

```csharp
cam.SetFloat("fieldOfView", 90.0f);
```

Expected output: camera field of view changes at once.

### 9c. Instance methods: exact arities

Tide gives you small overloads for common cases plus array forms for the rest. Count your args and pick the matching row. Do not pass extra args to a fixed overload.

Void calls (no return):

| Method | Args |
|---|---|
| `Call(method)` | 0 args |
| `Call(method, a0)` | 1 arg |
| `Call(method, a0, a1)` | 2 args |
| `CallVoid(method, TideValue[])` | Any count |

Typed calls (with return):

| Method | Args | Returns |
|---|---|---|
| `CallIntMethod(method)` | 0 args | `int` |
| `CallIntMethod(method, a0)` | 1 arg | `int` |
| `CallLongMethod(method)` | 0 args only | `long` |
| `CallFloatMethod(method)` | 0 args only | `float` |
| `CallDoubleMethod(method)` | 0 args only | `double` |
| `CallBoolMethod(method)` | 0 args only | `bool` |
| `CallStringMethod(method)` | 0 args only | `string?` |
| `CallObjectMethod(method)` | 0 args only | `GameObject`, you own it |
| `Call<TResult>(method, params TideValue[])` | Any count | `TResult?`, Tide picks the type |

Source: `src/Nami.Tide/GameClass.cs` (`GameObject` method block).

Examples:

```csharp
// 0 args, int return:
int id = go.CallIntMethod("GetInstanceID");

// 1 arg, int return (example shape, method must exist on the class):
int v = go.CallIntMethod("GetValue", TideValue.FromInt(0));

// N args with generic call:
string? s = go.Call<string>("ToString");
```

For a 2 arg instance call that returns nothing, use the void forms:

```csharp
go.Call("SetPosition", TideValue.FromFloat(1.0f), TideValue.FromFloat(2.0f));
```

For a 2 arg instance call that returns a value, use the generic form:

```csharp
int r = go.Call<int>("Add", TideValue.FromInt(2), TideValue.FromInt(3)) ?? 0;
```

Why only `CallIntMethod` has a 1 arg overload: that is what the code ships. The generic `Call<TResult>` covers every other arity. Source: `src/Nami.Tide/GameClass.cs`.

### 9d. Generic instance access

Same type map as static generics (section 5).

```csharp
float fov = cam.Get<float>("fieldOfView") ?? 60f;
cam.Set("fieldOfView", 90.0f);
string? label = cam.Call<string>("ToString");
```

Ownership: `Get<string>` and `Call<string>` free the native buffer for you. `Get<GameObject>` and `Call<GameObject>` hand you a new handle to dispose.

---

## 10. `TideValue`: build args, read returns

`TideValue` is one typed slot: a tag plus an 8 byte union. Strings ride as a UTF-8 pointer plus length. Object slots hold a 64 bit handle. Source: `src/Nami.Tide/TideValue.cs`, `native/loader/tide_abi.h`.

### 10a. Factories (build an argument)

| Factory | Makes |
|---|---|
| `TideValue.FromInt(int)` | `I32` |
| `TideValue.FromLong(long)` | `I64` |
| `TideValue.FromFloat(float)` | `R4` |
| `TideValue.FromDouble(double)` | `R8` |
| `TideValue.FromBool(bool)` | `Bool` |
| `TideValue.FromString(string?)` | `String`, null makes a null slot |
| `TideValue.FromHandle(long)` | `Object`, `0` means null |

```csharp
var a = TideValue.FromInt(7);
var b = TideValue.FromString("hi");
var c = TideValue.FromHandle(go.HandleValue);
```

### 10b. Readers (read a return slot)

| Reader | Reads |
|---|---|
| `.Int32` | int |
| `.Int64` | long |
| `.Single` | float |
| `.Double` | double |
| `.Boolean` | bool |
| `.String` | string, copies from native buffer, null when empty |
| `.Handle` | object handle |

```csharp
TideValue ret = math.CallStaticValue("Add", new[] { TideValue.FromInt(2), TideValue.FromInt(3) }, TideType.I32);
int sum = ret.Int32;
```

### 10c. Ownership: two free methods, different jobs

This is the most common leak or crash site. Learn the two methods.

| Method | Frees what | When to call it |
|---|---|---|
| `FreeNativeReturn()` | Native string buffer made by the game side (`mono_string_to_utf8` on Mono, `malloc` UTF-8 on IL2CPP) | After you copy a string RETURN from `CallStaticValue`, `CallMethod` internals, or batch `Ret` slots. The typed `GetStaticString`, `GetString`, `CallStringMethod`, generic `Get<string>`, and batch `GetString(i)` already call it for you. |
| `FreeStringBuffer()` | Your own `AllocHGlobal` buffer made by `TideValue.FromString` | Only when you keep a `FromString` value and never pass it to a call. Normal calls free arg buffers for you in a `finally` block. |

Rules:

1. String ARG buffers are freed by the call. `TideObjectOp.Call` and `CallInstance` free every string arg after the op, on success and on failure. You do nothing. Source: `src/Nami.Tide/Tide.cs` (`FreeArgStrings` in `finally`).
2. String RETURN buffers must be freed after you copy them. The one line getters do it for you. Raw `CallStaticValue` with `TideType.String` does not. Copy `.String`, then call `FreeNativeReturn()`.
3. Never call `FreeStringBuffer()` on a return. Never call `FreeNativeReturn()` on an arg you built with `FromString`. They free different allocators. Mixing them corrupts memory.
4. Batch arg buffers are freed by `Flush()`. Batch string returns must be read with `GetString(i)` before `Dispose()`. `Dispose()` frees unread native strings as a safety net, but read them yourself. Source: `src/Nami.Tide/TideBatch.cs`.

Correct raw string return:

```csharp
TideValue ret = obj.CallStaticValue("GetName", Array.Empty<TideValue>(), TideType.String);
string? name;
try
{
    name = ret.String;
}
finally
{
    ret.FreeNativeReturn();
}
```

---

## 11. `GameObject` lifetime: `Dispose` and `FromHandle`

### 11a. `Dispose`

Frees the native GC handle. Rules, all verified in `src/Nami.Tide/GameClass.cs` (`GameObject.Dispose`):

1. `Dispose()` is idempotent. Call it twice safely. The second call does nothing.
2. After dispose, `Handle` is `0` and `IsDisposed` is true.
3. Use after dispose throws `ObjectDisposedException`. Every getter, setter, and call checks first.
4. Outside a game process (`Tide.IsAvailable` false), `Dispose()` just zeroes the handle.
5. Borrowed handles (Wave hook frames) are a no-op in `Dispose()`. Valid only during the callback. Do not dispose them. This guide covers Tide only; Wave owns that path.

Pattern:

```csharp
using var go = goClass.NewObject();
// use go here
// disposed here, even on exception
```

Manual pattern when `using` does not fit:

```csharp
GameObject? go = null;
try
{
    go = goClass.NewObject();
}
finally
{
    go?.Dispose();
}
```

### 11b. `FromHandle`

Wraps a raw handle number you already have (for example from `TideValue.Handle` or batch `GetHandle`).

```csharp
long raw = ret.Handle;
using var wrapped = GameObject.FromHandle(raw);
```

Rules:

1. `FromHandle(0)` returns null. Zero always means null object.
2. The new wrapper owns the handle. Dispose the wrapper when done.
3. Do not wrap the same raw handle twice. Two wrappers would free the same native handle twice. Wrap once, share the wrapper.

---

## 12. Enums

Game enums travel as their underlying integer. There is no enum slot in `TideType`.

| Case | Rule |
|---|---|
| int backed enum | Use `int` accessors. Read with `GetStaticInt`, `GetInt`, `Get<int>`, `GetEnum` for arrays. Write with `SetStaticInt`, `SetInt`. Pass with `TideValue.FromInt`. |
| long backed enum | Use `long` accessors. Read with `GetStaticLong`, `GetLong`, `Get<long>`. Maps to `TideType.I64`. Source: `src/Nami.Tide/TideValue.cs` (`TideTypes.Of<T>`), `src/Nami.Tide/GameClass.cs` (`ToValue`, `Convert`). |
| Generic enum | `Get<MyEnum>` and `Set<MyEnum>` work. Tide picks `I32` or `I64` from the enum storage. |
| Enum method arg | Pass the underlying value. Tide matches it to the enum parameter. |
| Wrong width | Reading an int backed enum as `I64` yields no value (native `Void`, managed `0`). Source: `docs/tide.md` section 5. |

Example with an int backed enum:

```csharp
int raw = QualitySettings.GetStaticInt("shadowResolution");
var level = (ShadowResolution)raw;
QualitySettings.SetStaticInt("shadowResolution", (int)ShadowResolution.High);
```

Generic form (same result, less code):

```csharp
ShadowResolution level2 = QualitySettings.Get<ShadowResolution>("shadowResolution") ?? ShadowResolution.Low;
QualitySettings.Set("shadowResolution", ShadowResolution.High);
```

Enum storage check when unsure:

```csharp
bool isLong = Type.GetTypeCode(Enum.GetUnderlyingType(typeof(MyEnum))) == TypeCode.Int64;
```

---

## 13. Arrays: `TideArrays`

A game array arrives as a `GameObject` handle. Pass that handle to `TideArrays`. Source: `src/Nami.Tide/GameClass.cs` (`TideArrays`), `docs/tide.md` section 5.

Step 1: get the array as an object.

```csharp
using var args = envClass.Call<GameObject>("GetCommandLineArgs");
```

Step 2: ask for the length.

```csharp
int n = TideArrays.GetLength(args);
```

Step 3: read elements with the matching type.

| Read | Element kind |
|---|---|
| `GetInt(array, i)` | int |
| `GetLong(array, i)` | long |
| `GetFloat(array, i)` | float |
| `GetDouble(array, i)` | double |
| `GetBool(array, i)` | bool |
| `GetEnum(array, i)` | int backed enum, returns underlying int |
| `GetString(array, i)` | string element |
| `GetObject(array, i)` | reference element, you own it, dispose it |

| Write | Element kind |
|---|---|
| `SetInt(array, i, v)` | int, also how you write enum elements (cast to int first) |
| `SetLong(array, i, v)` | long |
| `SetFloat(array, i, v)` | float |
| `SetDouble(array, i, v)` | double |
| `SetBool(array, i, v)` | bool |
| `SetString(array, i, v)` | string element |
| `SetObject(array, i, v)` | reference element |

Enum rule: there is `GetEnum` but no `SetEnum`. Write enum elements with `SetInt`. Source: `src/Nami.Tide/GameClass.cs` (`TideArrays` has `GetEnum`, no `SetEnum`).

Full example:

```csharp
var env = GameClass.Resolve("mscorlib", "System", "Environment");
using var arr = env.Call<GameObject>("GetCommandLineArgs", TideValue.FromString("dummy"));
if (arr is not null)
{
    int n = TideArrays.GetLength(arr);
    for (int i = 0; i < n; i++)
    {
        string? s = TideArrays.GetString(arr, i);
        Tide.UnityLog($"args[{i}] = '{s}'");
    }
}
```

Expected output: one log line per argument. Verified shape in `docs/tide.md` section 4 (`args[0] = '...Game.exe'`).

Backend note: element reads use `System.Array.GetValue` on Mono. On IL2CPP they go through native `Il2CppArray` access (offset `0x20`) because `GetValue` and `SetValue` throw there. You call the same `TideArrays` API either way. Source: `docs/tide.md` section 5.

---

## 14. Batch many ops: `TideBatch`

One Tide call costs one main thread round trip. Five calls cost five trips. The trip dominates the cost, not the data. `TideBatch` packs up to 256 ops into one trip. Source: `src/Nami.Tide/TideBatch.cs` (`MaxOps = 256`), `docs/tide.md` section 5.

### 14a. Flow: enqueue, flush, read

Step 1: create the batch with `using var`.

Step 2: enqueue ops. Each enqueue returns an index. Save it.

Step 3: call `Flush()` exactly once.

Step 4: read results with the index. Check `WasOk(i)` or `CodeOf(i)` first, or let the reader throw.

Step 5: read string results before `Dispose()`. The `using` block disposes at the end.

```csharp
using var batch = new TideBatch();
int a = batch.EnqueueCallStatic(mathClass, "Max", TideType.I32, TideValue.FromInt(3), TideValue.FromInt(7));
int b = batch.EnqueueGetStatic(playerClass, "score", TideType.I32);
int c = batch.EnqueueSetStatic(playerClass, "score", TideValue.FromInt(100));
batch.Flush();

int max = batch.GetInt(a);
int score = batch.GetInt(b);
```

Expected output: `max` is `7`. `score` is the value before the set ran in the same batch. UNVERIFIED: exact in batch ordering of the read at `b` relative to the write at `c` when both touch the same field. Read the values and test on your game rather than assuming order.

### 14b. Enqueue methods

| Method | Op |
|---|---|
| `EnqueueGetStatic(class, field, resultType)` | Static field read |
| `EnqueueSetStatic(class, field, value)` | Static field write |
| `EnqueueCallStatic(class, method, resultType, args...)` | Static call, `Void` means fire and forget |
| `EnqueueGetInstance(obj, field, resultType)` | Instance field read |
| `EnqueueSetInstance(obj, field, value)` | Instance field write |
| `EnqueueCallInstance(obj, method, resultType, args...)` | Instance call, `this` is prepended for you |

### 14c. Result readers

| Reader | Needs enqueue type |
|---|---|
| `WasOk(i)` | Any. True when op `i` returned 0. Never throws for a bad index, returns false. |
| `CodeOf(i)` | Any. Native code for op `i`. Needs `Flush()` first. |
| `GetInt(i)` | `I32` |
| `GetLong(i)` | `I64` |
| `GetFloat(i)` | `R4` |
| `GetDouble(i)` | `R8` |
| `GetBool(i)` | `Bool` |
| `GetHandle(i)` | `Object`, raw handle number |
| `GetString(i)` | `String`, copies and frees native buffer |
| `GetObject(i)` | `Object`, wraps handle in a `GameObject` you own |

Rules:

1. Max 256 ops. The 257th enqueue throws `InvalidOperationException`. Source: `src/Nami.Tide/TideBatch.cs` (`MaxOps`).
2. One `Flush()` only. Enqueue after flush throws. Double flush throws. Read before flush throws. Use after dispose throws.
3. Empty batch flush is legal. It marks flushed and makes no loader trip.
4. A failing op does not stop the batch. Every op runs. Check per op results. The typed readers throw `TideException` for a failed op index.
5. Wrong reader type throws `InvalidOperationException`. Enqueued `I32` but called `GetString(i)` is an error.
6. Flush needs the loader. No loader throws `InvalidOperationException`. A dead pump throws `TideException` with the batch code.
7. Arg `TideValue` buffers are consumed by the batch. `Flush()` frees them on success and failure. `Dispose()` frees leftovers when flush never ran.
8. String results must be read before dispose. `GetString(i)` frees the native buffer as it copies. `Dispose()` frees unread ones as a safety net, but read them first.

---

## 15. Errors: `TideException` and the three codes

Every failing op throws `Tide.TideException`. No silent failures. Source: `src/Nami.Tide/Tide.cs` (`TideException`), `native/loader/tide_abi.h` (`TideResult`), `docs/tide.md` section 5.

| `Code` | Name in native header | Meaning | What to do |
|---|---|---|---|
| `-1` | `ApiNotReady`, `NotFound`, `InvalidArg` (aliased, same number) | Not found, bad arg shape, or bridge not ready. Class, member, or assembly name wrong. Arity wrong. Value type unsupported. | Check spelling, case, assembly, arg count, and arg types. Check `IsReady` on IL2CPP. |
| `-2` | `MonoException` | The game method ran and threw. Works on both backends despite the name. | Read the message. It holds the game exception `ToString` (type plus message plus stack). Fix your input or catch the game error. `IsMonoException` is true. |
| `-3` | `PumpUnavailable` | Main thread drain missing or timed out. | Check `nami/native/nami-tide.log`. On Mono the hook may have refused. On IL2CPP the window may be missing. Retry after `EnsureReady()`. |

Example:

```csharp
try
{
    int hp = stats.GetStaticInt("MaxHealth");
}
catch (Tide.TideException ex) when (ex.Code == -1)
{
    Context.Log.Warn($"member missing: {ex.Message}");
}
catch (Tide.TideException ex) when (ex.IsMonoException)
{
    Context.Log.Warn($"game threw: {ex.Message}");
}
```

Full detail also lands in `nami/native/nami-tide.log`. Quote that file when asking for help.

---

## 16. Overload scoring: which method runs

Games often have several methods with one name (`Log(string)` and `Log(object)`). Tide picks by scoring your argument types against each overload signature. Source: `native/loader/tide_objects.cpp` (`find_method_for_args_uncached`), `native/loader/tide_il2cpp_ops.cpp` (same scoring), `docs/tide.md` section 6.

| Match | Score | Example |
|---|---|---|
| Exact type match | plus 3 | int arg to int param, string arg to string param |
| `object` param, any value | plus 2 | int arg to `object` param (boxed, see below) |
| String arg to class or interface param | plus 1 | string to `object` |
| Primitive arg to other reference param (class, interface, base class) | plus 1 | int to `object`, boxed |
| Primitive arg to `string` param | unusable | int to `string` never binds |
| Anything else mismatched | unusable | int to float param is rejected, no guessing |

Highest total wins. Exact matches beat boxing. Impossible bindings are rejected rather than coerced.

Boxing rule: a primitive passed to a reference typed parameter (`object`, interface, base class) is boxed into its `System.*` wrapper automatically. `CallStatic("Log", TideValue.FromInt(5))` calls `Debug.Log(object)` with a boxed `Int32`. Source: `native/loader/tide_objects.cpp` (`box_primitive`), `docs/tide.md` section 5.

What this means for you:

1. Pass the exact types when you can. Exact wins.
2. An int will find `Log(object)` when no `Log(int)` exists. That is correct, not a bug.
3. An int will never bind to a `string` param. You get code `-1`. Convert it yourself with `ToString()` and `FromString`.
4. When overloads tie or nothing scores, you get `-1`. Disambiguate by checking the game method list. UNVERIFIED: a managed side way to list overloads through Tide alone. Use a decompiler on the game assembly to see the exact signatures.

---

## 17. Backend notes: Mono versus IL2CPP

Same C# API on both. Different engine underneath. `Tide.ActiveBackend` tells you which one is live. Source: `src/Nami.Tide/Tide.cs`, `docs/tide.md` sections 2, 6, 9.

| Topic | Mono | IL2CPP |
|---|---|---|
| Detect | No `GameAssembly.dll`. Classic Unity Mono. | `GameAssembly.dll` present. |
| Main thread drain | Detour over `mono_runtime_invoke`. Game main thread drains the queue inline. | Subclassed game main window. `WM_NAMI_DRAIN` message drains the queue in the window proc. |
| Patching | Patches a live export, hence opt in flag. | No code patch, only window subclass, but boot self test still needs the flag. |
| `UnityLog`, `InvokeStatic` | Direct native exports. | Routed through the typed call op. Same result. |
| `FindObject` | Window executor at frame boundary. Needs visible window. 30 second timeout. | Same API. Window executor distinction is a no-op internally because the IL2CPP drain already runs with no nested invoke frame. Still needs the window. Source: `src/Nami.Tide/Tide.cs` (`RunOp`). |
| `FindObjectsOfType` rule | Required. Singular `FindObjectOfType` aborts (`0xe0000001`) from outside game code on both drains and the window proc. | Same rule. Use `FindObject()`, never the singular wrapper. Source: `docs/tide.md` sections 7 and 8. |
| Properties | Field miss falls back to property getter or setter. | No reflection API for properties. Falls back to `get_X` and `set_X` method invokes. Same calling shape for you. |
| Arrays | `System.Array.GetValue` and `SetValue`. | Native `Il2CppArray` access (items at `0x20`). `GetValue` and `SetValue` throw there, so Tide avoids them. Same `TideArrays` API for you. |
| Strings | Returns are `mono_string_to_utf8` buffers, freed with `nami_tide_free`. | Returns are `malloc` UTF-8 buffers, freed with `nami_il2cpp_free`. `FreeNativeReturn()` picks the right free for the active backend. Source: `src/Nami.Tide/Tide.cs` (`NativeFreeFor`). |
| Handles | Mono GCHandle backed, full 64 bit `_v2` variants (legacy 32 bit entry points fault on Unity 6 handles above 4 GB). | IL2CPP GC handle backed, full 64 bit page table indices, same truncation warning. Never truncate a handle to int. Source: `docs/tide.md` sections 6 and 9. |
| Exceptions | Game throw surfaces as code `-2` with exception `ToString` in the message. | Same `-2` shape. Surfaced via `Exception.ToString()` invoke because the format helper crashes in the window context. Same `TideException` for you. |

---

## 18. Full example: put it together

```csharp
using Nami;
using Nami.Sdk;

[NamiPlugin]
[PluginInfo("com.example.tidedemo", "Tide Demo", "1.0.0")]
public sealed class TideDemo : NamiPlugin
{
    public override void OnLoad()
    {
        // Step 1: bridge present and ready.
        if (!Tide.IsAvailable)
            return;
        if (!Tide.EnsureReady())
            return;

        // Step 2: prove the log path.
        Tide.UnityLog("TideDemo loaded");

        // Step 3: static field read and write.
        var time = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Time");
        float scale = time.GetStaticFloat("timeScale");
        Context.Log.Info($"timeScale is {scale}");
        time.SetStaticFloat("timeScale", 0.5f);

        // Step 4: generic read of a bool property.
        var app = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "Application");
        bool bg = app.Get<bool>("runInBackground") ?? false;
        Context.Log.Info($"runInBackground is {bg}");

        // Step 5: make a live object, call a method, dispose it.
        var goClass = GameClass.Resolve("UnityEngine.CoreModule", "UnityEngine", "GameObject");
        using var go = goClass.NewObject();
        int id = go.CallIntMethod("GetInstanceID");
        Tide.UnityLog($"made GameObject #{id}");

        // Step 6: batch the per tick reads into one trip.
        using var batch = new TideBatch();
        int iScale = batch.EnqueueGetStatic(time, "timeScale", TideType.R4);
        int iBg = batch.EnqueueGetStatic(app, "runInBackground", TideType.Bool);
        batch.Flush();
        if (batch.WasOk(iScale))
            Context.Log.Info($"batched timeScale is {batch.GetFloat(iScale)}");
    }
}
```

Expected output:

1. Unity log shows `TideDemo loaded` and `made GameObject #<number>`.
2. Mod log shows the two `timeScale` and `runInBackground` lines.
3. Game runs at half speed until you set `timeScale` back to `1.0f`.

---

## 19. Checklist before you ship

1. Guard every Tide path with `Tide.IsAvailable` plus `Tide.EnsureReady()`.
2. `using var` every `GameObject` you own: `NewObject`, `FindObject`, `GetStaticObject`, `GetObject`, `CallObjectMethod`, `Get<string>` no, `Get<GameObject>` yes, batch `GetObject(i)` yes.
3. Copy string returns, then free only where the API says so. Raw `CallStaticValue` string returns need `FreeNativeReturn()`. Typed string getters do it for you. Never mix the two free methods.
4. Read batch strings before the `using` block ends.
5. Count instance method args against the arity table in section 9c. Use `Call<TResult>` or `CallVoid` with an array for the rest.
6. Pass enum values as their underlying int or long. Read int backed enums with the int readers.
7. Use `FindObject()` for scene discovery. Never invoke singular `FindObjectOfType` through Tide.
8. Catch `TideException`, branch on `Code` (`-1`, `-2`, `-3`), and include `nami/native/nami-tide.log` in bug reports.
9. Batch per tick work. One `Flush()` per tick beats five single calls.

UNVERIFIED items (not invented, left open):

- Default scene name and placement details of a Tide created `GameObject` beyond handle plus `GetInstanceID`.
- In batch order of a read and a write to the same field inside one `Flush()`.
- A Tide only overload listing API. Use a decompiler for exact signatures.
