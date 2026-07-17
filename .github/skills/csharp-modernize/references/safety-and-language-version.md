# Safety and language-version reference

Use this reference to decide whether a requested modernization can be applied without changing behavior or the externally observable API.

## Effective language version

Determine the value per project and per target framework.

1. Evaluate `LangVersion` through MSBuild. Check the project, `Directory.Build.props`, `Directory.Build.targets`, and imported props/targets in evaluation order; later assignments and conditions can override earlier values.
2. If no explicit value survives evaluation, use the target-framework default.
3. For `<TargetFrameworks>`, evaluate each target independently. A single explicit `LangVersion` applies to all targets unless conditioned.
4. `.editorconfig` configures style diagnostics, not compiler language acceptance.
5. Generated code participates in the same compilation and language version, but must not be edited.
6. `#error version` is an authoritative diagnostic probe when complex MSBuild evaluation makes the effective value uncertain. Use it only through a temporary, fully cleaned-up probe and never leave it in source.

Useful inspection commands, adjusted to repository conventions:

```text
dotnet --info
dotnet msbuild path/to/project.csproj -getProperty:LangVersion -getProperty:TargetFramework -getProperty:TargetFrameworks -getProperty:Nullable
dotnet msbuild path/to/project.csproj -p:TargetFramework=netX.Y -getProperty:LangVersion
```

An empty evaluated `LangVersion` means the compiler derives its default; it does not mean "latest."

## Target-framework defaults

Current official defaults as of July 2026:

| Target framework | Default C# |
|---|---:|
| .NET 11.x | 15 |
| .NET 10.x | 14 |
| .NET 9.x | 13 |
| .NET 8.x | 12 |
| .NET 7.x | 11 |
| .NET 6.x | 10 |
| .NET 5.x | 9.0 |
| .NET Core 3.x | 8.0 |
| .NET Core 2.x | 7.3 |
| .NET Standard 2.1 | 8.0 |
| .NET Standard 2.0 / 1.x | 7.3 |
| .NET Framework | 7.3 |

Microsoft documents language versions newer than the version associated with the target TFM as unsupported. Do not work around this by setting a higher `LangVersion`; report the required TFM upgrade separately.

For multi-targeting, the conservative shared ceiling is the oldest target's default. Do not introduce TFM-conditional syntax into a shared source file. Conditional `LangVersion` is useful only when source sets are already separated by target and the repository intentionally accepts divergent syntax.

## Runtime and library availability

A compiler that accepts a language feature does not guarantee that every target provides the runtime types, members, or compiler-support attributes needed by its lowering. Evaluate API availability separately for every TFM and conditional reference set, especially when source is shared by a multi-targeted project.

For each candidate:

1. Resolve required APIs against each target's actual references, including packages and existing compatibility shims; do not infer availability from the installed SDK alone.
2. Prefer an existing repository polyfill or compatibility package when it already establishes the intended cross-target contract.
3. If a support type is missing, consider a polyfill only when it can be internal, conditionally included solely for affected targets, match the compiler- or runtime-required shape, preserve behavior, and remain absent from public/protected signatures.
4. Avoid duplicate-type conflicts on newer targets by using the repository's existing TFM conditions or source-item conventions.
5. If a safe polyfill or existing target-specific source split is unavailable, skip the modernization for shared source rather than leaving one target uncompilable or changing its public API.

## Reproducible LangVersion changes

- Use a released numeric value: `7.3`, `8.0`, ..., `14.0`.
- Do not introduce `latest`, `latestMajor`, `default`, or `preview`. Their meaning depends on the installed compiler, and `default` is not equivalent to omitting the property.
- Do not downgrade an effective version unless the user explicitly requests it.
- Modify the existing controlling assignment when one exists.
- Add the property to a project file for a single-project change. Use a shared props file only when all affected C# projects have the same requested target and no unrelated language shares that property.
- Treat the bump separately from syntax rewrites so failures can be attributed correctly.

## C# 14 bump hazards

A C# 14 compiler can change unedited code:

| Hazard | Preflight action |
|---|---|
| Bare `field` in property accessors | Find declarations and references. Preserve old identifier binding with `this.field` or `@field`; local declarations named `field` must be escaped or renamed. |
| `extension` contextual keyword | Find types, aliases, type parameters, return types, and constructor-like syntax named `extension`; escape or rename only where required to preserve binding. |
| `scoped` in simple lambda parameter lists | Find user-defined types named `scoped` used in lambda parameters; escape the type name. |
| First-class span conversions | Review overload sets containing arrays, `Span<T>`, `ReadOnlySpan<T>`, and collection interfaces. Build errors or changed overload selection require explicit casts / `.AsSpan()` / `.AsEnumerable()` that preserve the old target. |
| Array `.Reverse()` | On unsupported pre-.NET 10 targets, C# 14 can bind to in-place `MemoryExtensions.Reverse` instead of LINQ. The supported solution is not to use C# 14 on that TFM. |
| New compiler diagnostics | Compare warnings, especially pattern disposal, redundant patterns, ref safety, embedded attributes, records with pointer members, partial members, and metadata-only executables. |

Source: [C# compiler breaking changes since C# 13](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/breaking-changes/compiler%20breaking%20changes%20-%20dotnet%2010).

## API-surface checklist

Any candidate that changes an externally visible item is outside this skill. Do not apply it or present it as a modernization opportunity:

- Namespace, type name or kind, accessibility, base type, interface list, layout, or generic constraints.
- Public or protected member name, kind, static/virtual/abstract/sealed state, return type, parameter type, parameter name, default value, `params`, `ref` kind, tuple element name, or generic constraints.
- Property `get` / `set` / `init`, `required`, field mutability, event shape, or constructor availability.
- Attributes, including nullable metadata and caller-info attributes.
- Record-generated equality, deconstruction, cloning, or printing members.
- Extension-method/member metadata or discoverability.

Source compatibility includes named arguments and nullable warnings in consuming projects. Binary compatibility includes signatures and emitted attributes. Reflection- and serializer-observable metadata can affect behavior even when CLR signatures are unchanged.

Private implementation details can also be behaviorally observed. Before removing or renaming a private field, check:

- Reflection and string-based lookup (`GetField`, binding flags, dependency injection, test helpers).
- Serializer, ORM, UI binding, and source-generator attributes or conventions.
- `nameof`, expression trees, debugger/display attributes, and native interop.
- Existing tests that intentionally inspect implementation state.

Absence of an in-repository reference reduces risk but cannot prove that external reflection does not exist. Keep such conversions small and report the residual risk.

## Semantic-equivalence checklist

For every candidate, compare:

- Number and order of evaluations of receivers, arguments, properties, and indexers.
- Selected overload, inferred generic arguments, implicit conversions, boxing, and expression-tree shape.
- Exception type, parameter name, message source, and throw timing.
- Resource disposal scope and reverse order.
- Deferred versus eager enumeration.
- Mutation, aliasing, and allocation behavior where callers or tests can observe it.
- String value, newline kind, indentation, encoding, and interpolation.
- Lock identity, reentrancy, and synchronization primitive.
- Initialization order and whether an assignment targets storage or invokes a property setter.

Compiler success is necessary but not sufficient: overload resolution and reflection can change while code still compiles.

## Nullable-reference safety

Nullable annotations do not add runtime checks, but the compiler emits `NullableAttribute` and `NullableContextAttribute`. Consumers and reflection-based frameworks use that metadata. Entity Framework Core, serializers configured to respect nullable annotations, and downstream compiler analysis can all behave differently.

Default rules:

1. Do not alter public or protected nullability.
2. Do not enable nullable project-wide as part of a syntax pass.
3. Do not annotate override or interface implementations differently from their contracts.
4. Restrict automatic annotations to locals and private implementation members in a nullable-enabled context.
5. Skip reflected, serialized, data-bound, generated, or interop types.
6. Use flow analysis and tests; do not guess from naming.
7. For private implementation-only helpers, use `System.Diagnostics.CodeAnalysis` contracts such as `NotNull`, `MaybeNull`, `NotNullWhen`, `MaybeNullWhen`, `NotNullIfNotNull`, `MemberNotNull`, and `MemberNotNullWhen` when they precisely describe existing behavior. These attributes improve flow analysis; they are not warning suppressions.
8. Do not add these attributes to public or protected members: they change the externally visible nullability contract and are outside this skill.
9. Never silence warnings with `!`, pragmas, or `NoWarn`.

If the user explicitly requests a nullable migration that changes externally visible metadata, state that it is outside this skill and handle it as a separate contract-aware task.


## Official sources

- [C# language-version history](https://github.com/dotnet/csharplang/blob/main/Language-Version-History.md)
- [Configure C# language version](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version)
- [C# language versioning and TFM defaults](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-versioning)
- [Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-reference-types)
- [C# code-style language rules](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/style-rules/language-rules)
