Compact API reference for **IFY.Shimr** (runtime) and **IFY.Shimr.SourceGen** (compile-time).

## Core Entry Points

| API | Namespace | Description |
| --- | --- | --- |
| `TInterface? Shim<TInterface>(this object? inst)` | `IFY.Shimr.Extensions` | Wrap an instance as `TInterface` (also implements `IShim`). Returns `null` if `inst` is `null`. |
| `IEnumerable<TInterface?>? Shim<TInterface>(this IEnumerable<object>? inst)` | `IFY.Shimr.Extensions` | Wrap each element in a sequence as `TInterface`. |
| `T Unshim<T>(this object shim)` | `IFY.Shimr.Extensions` | Casts `shim` to `T`, or calls `((IShim)shim).Unshim()`. |
| `IEnumerable<T> Unshim<T>(this IEnumerable<object> shims)` | `IFY.Shimr.Extensions` | Unshims each element in a sequence. |
| `TInterface Create<TInterface>()` | `IFY.Shimr` (`ShimBuilder`) | Create a factory shim for an interface decorated with `StaticShimAttribute` / `ConstructorShimAttribute`. |
| `void IgnoreMissingMembers<TInterface>()` | `IFY.Shimr` (`ShimBuilder`) | Allow missing members on `TInterface`; calling them throws `NotImplementedException`. |
| `object IShim.Unshim()` | `IFY.Shimr` | Returns the underlying wrapped instance. |

> **Runtime-only APIs (`IFY.Shimr`):** `ShimBuilder.Shim(Type, object?)`, `ShimBuilder.Create(Type)`, `Type.CreateProxy()`, and `ShimBuilder.ResetState()`.

## Attributes (`namespace IFY.Shimr`)

| Attribute | Targets | Constructors | Purpose |
| --- | --- | --- | --- |
| `ShimAttribute` | `Method`, `Property` | `(string name)`<br>`(Type definitionType)`<br>`(Type definitionType, string name)` | Rename or disambiguate a target member (e.g. inherited conflict). |
| `TypeShimAttribute` | `Parameter` | `(Type realType)` | Auto-unshim an interface parameter back to `realType` before invoking the target. |
| `StaticShimAttribute` | `Interface`, `Property`, `Method` | `(Type targetType)` | Bind static members on `targetType` to a factory interface created via `ShimBuilder.Create<T>()`. |
| `ConstructorShimAttribute` | `Method` | `()`<br>`(Type targetType)` | Bind a factory method to a constructor on `targetType` (supports unbound generic types like `typeof(List<>)`). |
| `ShimProxyAttribute` | `Method`, `Property` | `(Type implementationType)`<br>`(Type implementationType, ProxyBehaviour behaviour)`<br>`(Type implementationType, string implementationName)`<br>`(Type implementationType, string implementationName, ProxyBehaviour behaviour)` | Redirect or override a member with a helper implementation. |

## `ProxyBehaviour` (`namespace IFY.Shimr`)

| Value | Behaviour |
| --- | --- |
| `Graceful` / `Default` | Overrides if the target member exists, otherwise adds it. |
| `Override` | Requires the target member to exist. |
| `Add` | Requires the target member **not** to exist. |

## SourceGen Diagnostics

| Code | Severity | Meaning |
| --- | --- | --- |
| `SHIMR000` | Info | No uses of Shimr found. |
| `SHIMR102` | Warning | Undetermined shim type; will not be registered. |
| `SHIMR200` | Error | Unexpected error generating shims. |
| `SHIMR201` | Error | Shim type is not an interface. |
| `SHIMR202` | Error | Target type cannot be an interface here. |
| `SHIMR203` | Error | Target does not contain required member (use `[Shim]`, cast to the concrete type, or call `IgnoreMissingMembers<T>()`). |
| `SHIMR204` | Error | Invalid return type for `[ConstructorShim]`. |

## Supported vs Unsupported

- **Supported:** properties, fields (wrapped as properties), methods, generic methods & constraints (`class`, `class?`, `struct`, `unmanaged`, `notnull`, base classes, interfaces, `new()`), single- & multi-parameter indexers, events (instance & static), static members, constructors (incl. generic), default interface methods, auto-shim return types & `IEnumerable<T>` / arrays, `internal` types (SourceGen only), mutable structs, `ToString()` forwarding.
- **Not yet supported:** `ref` / `out` / `in` parameters, default parameter values, deep generic auto-shimming other than `IEnumerable<T>` / arrays (e.g. `Func<ConcreteType>`), `[ShimProxy]` on events/indexers in SourceGen, `init`-only setters in Dynamic.
