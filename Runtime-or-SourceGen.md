For the most part, the runtime Shimr package (IFY.Shimr) has full feature parity with the source-gen package (IFY.Shimr.SourceGen).  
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