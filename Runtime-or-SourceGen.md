For the most part, the runtime Shimr package (`IFY.Shimr`) has full feature parity with the source-gen package (`IFY.Shimr.SourceGen`).  
Any exceptions to that are listed here.

# Missing members at design time
Because source-gen shims are resolved at design time, all shimmed members must exist on the exact type that is being shimmed. This is different to runtime shims, where the actual instance type is used.

For example, if we had this code in our solution:
```cs
interface IMyService
{
    string Id { get; }
}
class MyClass : IMyService
{
    public string Id { get; }
    public string Name { get; } // Not part of IMyService
}

interface IShimMyService
{
    string Id { get; }
    string Name { get; }
}

IMyService inst = new MyClass();
IShimMyService shim = inst.Shim<IShimMyService>();
```

The runtime package will resolve a valid shim of `MyClass -> IShimMyService`, as this is the runtime type of `inst`; however, the source-gen package will generate a shim of `IMyService -> IShimMyService`, which is missing the `Name` property and will cause a compile-time error.

Ignoring missing members will not work, as the shimmed `Name` property will throw a `NotImplementedException`, if invoked.  
The only solution for a source-gen shim is to either cast the variable at invocation or to bind the member to the implementing type.

e.g.,
```cs
// 1. Cast variable to known implementor first
IShimMyService shim1 = ((MyClass)inst).Shim<IShimMyService>();

// 2. Bind to known implementor
interface IShimMyService
{
    string Id { get; }
    [Shim(typeof(MyClass))] string Name { get; }
}
```

# Minor functional differences
* **`internal` types and interfaces:** Dynamic shims are emitted in a separate dynamic assembly, so they cannot shim `internal`/`private` interfaces or access non-public target types without `InternalsVisibleTo`. SourceGen generates shims inside your assembly, so `internal` interfaces, classes, and members work directly.
* **Read-only fields with a `set` accessor:** Dynamic shims succeed on creation and throw `InvalidOperationException` when the setter is called. SourceGen fails to compile if a setter targets a `readonly` field.
* **`[ShimProxy]` member support:** Dynamic shims support proxying properties to methods that accept the shim instance as their first parameter. SourceGen currently only supports full proxy/override recursion handling for methods (not events or indexers).
* **Enumerable return overrides:** Dynamic `ShimBuilder.Shim<T>(IEnumerable<object>)` always materializes an array (`T?[]?`), in order to ensure the shims are ready, whereas SourceGen keeps non-array `IEnumerable<T>` return overrides lazy and only calls `.ToArray()` when the interface member returns an array.
* **`init`-only properties:** SourceGen supports shimming `{ get; init; }` properties (reading works; calling `init` throws `NotSupportedException`). Dynamic currently throws `TypeLoadException` when creating the shim.