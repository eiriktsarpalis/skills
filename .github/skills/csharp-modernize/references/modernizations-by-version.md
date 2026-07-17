# Modernizations by C# language version

On every run, inspect all entries from the earliest applicable version through the project's usable target. The target is only an upper bound; the project's current language version does not imply that earlier modernization opportunities have already been applied. The levels are:

- **A**: apply by default after semantic review.
- **G**: guarded; apply only when all listed conditions are proven.

Analyzer IDs identify built-in Roslyn assistance, not blanket authorization. Respect `.editorconfig`, inspect each fix, and validate.

Only the A and G entries below are modernization candidates. Language features omitted from a version are outside this skill's source-only, API-neutral scope and should not be surfaced as opportunities.

## C# 2

No generally useful source-only rewrite is in scope for this version.

## C# 3

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Object initializer | G | `var x = new C(); x.P = 1;` -> `var x = new C { P = 1 };` | The assignments are contiguous, target the new object, and no constructor/assignment side effect ordering changes. IDE0017. |
| Collection initializer | G | `var x = new List<int>(); x.Add(1);` -> `var x = new List<int> { 1 };` | Contiguous `Add` calls with identical overload binding and exception timing. IDE0028. |
| Auto-property | G | Explicit field plus trivial property -> auto-property | The private field is not observed or referenced elsewhere and removing its name cannot affect reflection/serialization. IDE0032. Prefer C# 14 `field` when custom accessor logic remains. |

## C# 4

No generally useful source-only rewrite is in scope for this version.

## C# 5

No generally useful source-only rewrite is in scope for this version.

## C# 6

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| `nameof` | A | `"value"` -> `nameof(value)` | The string denotes that exact symbol and preserving the symbol-derived value is intended. IDE0082 / IDE0280. |
| Null propagation | G | `x == null ? null : x.P` -> `x?.P` | Receiver evaluation count, lifted value type, and fallback semantics match. IDE0031. |
| String interpolation | G | `string.Format("{0}: {1}", a, b)` -> `$"{a}: {b}"` | Formatting provider, alignment, format strings, and evaluation order remain identical. IDE0071 covers simplification, not every conversion. |
| Expression-bodied members | A | `int M() { return x; }` -> `int M() => x;` | Single expression and repository preference. IDE0021-IDE0027, IDE0053, IDE0061. |
| Auto-property initializer | G | Constructor-only backing initialization -> property initializer | Initialization order and setter bypass remain identical; no field reflection. |
| Null-conditional delegate invocation | A | Copy/check/invoke idiom -> `Handler?.Invoke(...)` | Standard event invocation pattern with equivalent thread-safety intent. |

## C# 7.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Inline `out` variable | A | `int n; TryParse(s, out n)` -> `TryParse(s, out var n)` | Variable is not used before the call and scope remains acceptable. IDE0018. |
| Type pattern | A | `var s = o as string; if (s != null)` -> `if (o is string s)` | Same scope and no side-effecting re-evaluation. IDE0019 / IDE0020 / IDE0038. |
| Throw expression | A | Null-check then throw -> `x ?? throw ...` | Exception construction, parameter name, and timing match. IDE0016. |
| Local function | G | Non-escaping helper lambda -> local function | Delegate identity, allocation, recursion, and capture semantics are not observed. IDE0039. |
| Local deconstruction | G | Separate local assignments -> deconstruction | Restrict to local variables; preserve assignment order, conversions, and tuple element names. IDE0042. |

## C# 7.1

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Default literal | A | `default(T)` -> `default` | Target type is unambiguous and unchanged. IDE0034. |
| Inferred tuple names | A | `(name: name, age: age)` -> `(name, age)` | Tuple names remain identical. IDE0037. |

## C# 7.2

No generally useful source-only rewrite is in scope for this version.

## C# 7.3

| Feature | Level | Application |
|---|---:|---|
| Tuple equality | G | Replace element-by-element equality only when operator binding and evaluation order are identical. |

## C# 8.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Using declaration | G | `using (var x = Open()) { ... }` -> `using var x = Open(); ...` | Disposal still occurs at the same point and in the same reverse order. Do not widen a lifetime past code that depends on release. IDE0063. |
| Switch expression | G | Return/assignment-only switch statement -> expression | Arms preserve guards, order, exhaustiveness, exceptions, and side effects. IDE0066. |
| Property / recursive patterns | G | Repeated type/null/property checks -> one pattern | Property getters are side-effect-free or evaluation count remains identical. IDE0078 / IDE0260. |
| Static local function | A | Add `static` | Compiler proves there are no captures. IDE0062. |
| Index / range | G | `a[a.Length - 1]` -> `a[^1]` | Same indexer binds. Never replace deferred LINQ slicing with eager indexing. IDE0056 / IDE0057. |
| Null-coalescing assignment | G | `if (x is null) x = y;` -> `x ??= y;` | Target evaluation count and property/indexer side effects are equivalent. |
| Readonly struct/member | G | Add `readonly` to a private implementation-only struct/member | Compiler proves no writes, and defensive-copy or metadata changes are not observable. IDE0250 / IDE0251. |
| Nullable reference annotations | G | Annotate proven local/private null state | Follow "Nullable-reference safety" in `safety-and-language-version.md`; externally visible annotations and project-wide enablement are outside scope. |

## C# 9.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Target-typed `new` | A | `Dictionary<string, int> x = new Dictionary<string, int>();` -> `Dictionary<string, int> x = new();` | The target type is apparent and unchanged. Does not apply to `var`. IDE0090. |
| Static anonymous function | A | `x => x + 1` -> `static x => x + 1` | Compiler proves no capture. IDE0320. |
| Relational/logical patterns | G | `x >= 0 && x <= 10` -> `x is >= 0 and <= 10` | Scrutinee evaluation and operator semantics match; skip user-defined comparison operators or side-effecting getters. IDE0078 / IDE0260. |

## C# 10.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| File-scoped namespace | A | `namespace N { ... }` -> `namespace N; ...` | Exactly one non-nested namespace; preserve namespace-scoped using placement; repository permits it. IDE0160 / IDE0161. |
| Extended property pattern | A | `{ Method: { Name: "M" } }` -> `{ Method.Name: "M" }` | Same property chain and null semantics. IDE0170. |

## C# 11.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Raw string literal | G | `"{\"name\":\"Ada\"}"` -> `"""{"name":"Ada"}"""` | Exact UTF-16 value, newline sequence, interpolation, and indentation are proven equal. Prefer only when escaping is materially reduced. |
| UTF-8 literal | G | Constant UTF-8 byte construction -> `"text"u8` | Consumer already expects `ReadOnlySpan<byte>` and byte content, allocation, lifetime, and overload binding match. IDE0230. |
| List pattern | G | Count/index checks -> `[first, ..]` | Indexer, length, and evaluation semantics are equivalent; no side-effecting custom accessors. |

For multiline raw strings, the closing delimiter's indentation is removed from every nonblank content line. The opening and final newlines are not part of the value. Blank-line whitespace has additional prefix rules. Test exact values rather than relying on visual comparison.

## C# 12.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Collection expression for explicit array | A | `int[] x = new[] { 1, 2 };` -> `int[] x = [1, 2];` | Target remains the same array type; not an overload argument; element order and conversions match. IDE0300 / IDE0306. |
| Empty collection expression | G | `Array.Empty<T>()` / explicit empty collection -> `[]` | Target type is explicit and concrete behavior is unchanged. Skip interface targets where implementation identity matters. IDE0301. |
| Collection spread | G | Sequential collection building -> `[.. source, item]` | Evaluation is eager in both forms, left-to-right order matches, and no `Add` overload or concrete-type behavior changes. IDE0302-IDE0305 as applicable. |
| Primary constructor | G | Trivial constructor -> primary constructor | Same constructor signature; all secondary constructors chain; initialization order, capture lifetime, hidden storage, field reflection, and style are acceptable. IDE0290. Prefer truly empty or direct-initialization constructors. |

Collection expressions are target-typed and always eagerly materialize. Skip them in ambiguous overload arguments, expression trees that do not support the shape, lazy `IEnumerable<T>` flows, or custom collection builders unless tests prove concrete behavior.

## C# 13.0

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Escape character | G | `(char)27` or `\u001b` -> `\e` | Exact character value and repository readability preference. |
| Implicit index in object initializer | G | Simplify matching `Index`-aware initializer | Same indexer overload and mutations. |

## C# 14.0

Official overview: [What's new in C# 14](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14).

### `field`-backed properties

| Transformation | Level | Conditions |
|---|---:|---|
| Remove a single-use explicit backing field | G | Apply the API and semantic-equivalence checklists in `safety-and-language-version.md`. Preserve initializer-direct-to-storage behavior. Skip reflection/serialization, attributes, indexers, ref returns, conflicting `field` identifiers, and external field uses. |
| Simplify `get => field` to `get;` | A | The property already uses synthesized `field`; IDE0360. |
| Lazy getter using `field` | G | Existing lazy field/property idiom has identical nullability, exception, and synchronization behavior. |

The bare token `field` is a contextual keyword in property accessors, including nested lambdas and local functions. `nameof(field)` is invalid. A synthesized field has a compiler-generated metadata name and can have nullability inferred through C# 14 null-resilience analysis.

### Other C# 14 features

| Feature | Level | Before -> after | Conditions |
|---|---:|---|---|
| Null-conditional assignment | A | `if (x is not null) x.P = Get();` -> `x?.P = Get();` | Guard contains only the assignment; receiver and RHS evaluation match. RHS remains unevaluated when null. |
| Unbound generic in `nameof` | A | `nameof(List<int>)` -> `nameof(List<>)` | Type arguments were arbitrary and only the generic type name is intended. IDE0340. |
| Implicitly typed lambda parameters with modifiers | A | `(string text, out int result)` -> `(text, out result)` | Types remain unambiguous and overload binding is unchanged. IDE0350 may assist. |

## Official sources

- [C# language-version history](https://github.com/dotnet/csharplang/blob/main/Language-Version-History.md)
- [C# 14 `field` specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/proposals/csharp-14.0/field-keyword)
- [C# code-style analyzer index](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/style-rules/language-rules)
- [Raw string literal specification](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-11.0/raw-string-literal.md)
- [Collection expressions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions)
- [Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types)
