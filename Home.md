Welcome to the Shimr wiki!

Start with the [project README](https://github.com/IFYates/IFY.Shimr/blob/master/README.md) for an overview of the library.  
This wiki will eventually cover individual features and detailed examples.

## Featureset
* Shim property/field/method
  * Auto-shim type
* Shim method (inc. generic-method and constraints)
  * Auto-shim method return
  * Auto-unshim method parameter
* Shim collections (`IEnumerable<object>.Shim<T>()`) & unshim (`IShim.Unshim()`, `Unshim<T>()`)
* Static members (incl. events)
* Constructors (incl. generic constructors)
* Events
* Indexers (incl. multi-parameter)
* Rename or disambiguate members (`ShimAttribute`)
* Proxy/override members (`ShimProxyAttribute`)
* Ignore missing members (`IgnoreMissingMembers<T>()`)
* Support implemented interfaces

### Basics
Any public field, property, method, or event can be shimmed to a facade with one line of code:

```C#
public class TestClass {
    public string Value { get; set; }
    public void Test() {
        ...
    }
}
public interface ITest {
    string Value { get; set; }
    void Test();
}

ITest asFacade = new TestClass().Shim<ITest>();
```

If `TestClass` does not contain all of the items in `ITest`, this will fail. The converse is not true; just like a normal class-interface relationship.

## Renaming and Disambiguating Members
The proxy/facade patterns can also make it easier to unify different implementations. _Shimr_ can help by enabling renaming or disambiguating implementation members using the `ShimAttribute`.

```C#
public class TestClass {
    public string LibrarySpecificName() {
        ...
    }
}
public interface IFacadeClass {
    [Shim("LibrarySpecificName")]
    string CommonName();

    // Disambiguate when multiple base types or interfaces define the same member
    [Shim(typeof(IBaseInterface))]
    string Value { get; }

    // Combine type disambiguation and rename
    [Shim(typeof(IBaseInterface), "OtherName")]
    string RenamedBaseValue { get; }
}
```

### Fields
_Shimr_ will allow you to define a property in your proxy to cover a field in the implementation:
```C#
public class TestClass {
    public string Name;
}
public interface ITest {
    string Name { get; set; }
}
// Use: new TestClass().Shim<ITest>().Name
```

Note: If the underlying field is readonly, defining the `set` will not fail on shim, but will fail on use.

Renaming with the `ShimAttribute` and auto-shimming both work in the way you'd expect.

### Overriding return/parameter types
For simple class members, the above will be enough to decouple from the concrete class; however, if the member returns or takes other concrete types, Inversion of Control and unit testability are not hugely improved.
The "auto" shim and unshim logic can be used to further decouple from the concrete classes.

```C#
public class TestClass {
    TestClass Value { get; set; }
    public OtherTestClass Convert(AnotherTestClass from) {
        ...
    }
}
public interface IClassConverter {
    ITestClass Value { get; set; }
    IOtherTestClass Convert([TypeShim(typeof(AnotherTestClass))] IAnotherTestClass from);
}
```

If the return type of the interface member is not the true return type of the method being proxied, it must be an interface that the return value will be auto-shimmed to.
The `TypeShimAttribute` on the parameter specifies the true type of the parameter in the method being proxied. The interface type will be unshimmed to the original type when passed in. Note that the passed in object must also implement `IShim` (all _Shimr_ shims will do this) in order to be returned to the original class parameter type.

These concepts can automatically be applied to arrays and direct `IEnumerable<?>` usages.

### Static members
For situations where you need to proxy static members, _Shimr_ provides a `ShimBuilder.Create<>()` method and the `StaticShimAttribute`. This allows for using proxies around static methods at runtime, but creating instance mocks at test.
A shim interface **cannot** contain a mix of static and instance member shims, but can contain static methods proxied from different types.

```C#
public class TestClass {
	public static string Value { get; set; }
	public static void Test() {
		...
	}

	// Instance members
}
public class AnotherTestClass {
	public static void AnotherTest() {
		...
	}
}
public interface IStaticTest {
	[StaticShim(typeof(TestClass))]
	string Value { get; set; }
	[StaticShim(typeof(TestClass))]
	void Test();
	[StaticShim(typeof(AnotherTestClass))]
	void AnotherTest();
}

public void DoTest() {
	IStaticTest factory = ShimBuilder.Create<IStaticTest>();
	factory.Test();
}
```

The attribute can be placed on the interface, to reduce usages:
```C#
[StaticShim(typeof(TestClass))]
public interface IStaticTest {
	string Value { get; set; }
	void Test();
	[StaticShim(typeof(AnotherTestClass))]
	void AnotherTest();
}
```

### Constructors
As with static methods, _Shimr_ allows you to call instance constructors from a static factory based on arguments, where the name of the factory method is unchecked and the return type is assumed to be the constructor provider or a shim of it.
Since constructors are treated like static members, they can be mixed in the same interface.

```C#
public class TestClass {
	public TestClass(string arg1) {
		...
	}

	// Instance members
}
public interface ITestFactory {
	[ConstructorShim(typeof(TestClass))]
	ITestClass CreateNew(string arg1);
}
public interface ITestClass {
	// Instance members
}

public void DoTest() {
	ITestFactory factory = ShimBuilder.Create<ITestFactory>();
	ITestClass inst = factory.CreateNew();
}
```

If the `StaticShimAttribute` has been placed on the interface for the same type, the declaration can be simplified:
```C#
[StaticShim(typeof(TestClass))]
public interface ITestFactory {
	[ConstructorShim]
	ITestClass CreateNew(string arg1);
}
```

### Implemented interface members
As _Shimr_ shims are normal interfaces, implemented members work as normal.

```C#
public interface ITestShim {
	void Test(); // Shim
  public void Test2() {
    // Logic
  }
}
```

Note that `this` will refer to the shim instance, so calling the same member will cause recursion.

### Indexers
Both single- and multi-parameter indexers can be shimmed directly:
```C#
public class Grid {
    public string this[int row, int col] { get => ...; set => ...; }
}
public interface IGrid {
    string this[int row, int col] { get; set; }
}
// Use: var grid = new Grid().Shim<IGrid>();
```

### Unshimming and Collections
Every shimmed instance implements `IShim`, which exposes the original underlying object. You can also shim and unshim collections directly:

```C#
// Unshim a single instance
TestClass original = (TestClass)((IShim)facade).Unshim();

// Shim a collection of instances
IEnumerable<ITest?>? shims = items.Shim<ITest>();

// Unshim a collection back to concrete instances
IEnumerable<TestClass> originals = shims!.Unshim<TestClass>();
```

### Ignoring Missing Members
If you want to shim a type that does not implement every member of the shim interface, call `IgnoreMissingMembers<T>()`. Missing members will throw `NotImplementedException` if invoked:

```C#
ShimBuilder.IgnoreMissingMembers<ITest>();
ITest shim = partialObject.Shim<ITest>();
```

### Generic Constructors
`ConstructorShimAttribute` also supports unbound generic target types:

```C#
public interface IFactory {
    [ConstructorShim(typeof(List<>))]
    IList<T> CreateList<T>(IEnumerable<T> items);
}
```

### Proxy members
Use `ShimProxyAttribute` to redirect or override a shimmed member with an implementation in another class (for example, a static helper method). When the proxy method takes the shim interface as its first parameter, calling that same member on `self` invokes the underlying target member instead of recursing infinitely:
```C#
public class Target {
    public string Format(string input) => input;
}
public static class TargetHelpers {
    public static string Format(ITarget self, string input)
        => $"[{self.Format(input)}]";
}
public interface ITarget {
    [ShimProxy(typeof(TargetHelpers), ProxyBehaviour.Override)]
    string Format(string input);
}
```

Available `ProxyBehaviour` modes:
* `Graceful` (also `Default`): overrides the member if it exists on the target, otherwise adds it.
* `Override`: requires the member to exist on the target.
* `Add`: requires the member **not** to exist on the target.

## Troubleshooting
* **`SHIMR203` (SourceGen) / `MissingMemberException` (Runtime):** The target type is missing a member declared on the shim interface (or has a mismatched signature). Ensure you are shimming the concrete type (not a narrower interface), use `[Shim("RealName")]` if renamed, or call `ShimBuilder.IgnoreMissingMembers<T>()`.
* **`TypeLoadException` / `MethodAccessException` (Runtime):** `IFY.Shimr` emits dynamic types in a separate assembly and cannot access `internal`/`private` types or interfaces without `InternalsVisibleTo`. Use `IFY.Shimr.SourceGen` instead, or make the types `public`.
* **`NotSupportedException` ("is not registered as a shim"):** In SourceGen, the compile-time type of the expression passed to `.Shim<T>()` must match a type seen at compile time. Cast from `object` or a base interface before calling `.Shim<T>()`.
* **More details:** See [API Reference](API-Reference) and [Runtime or SourceGen](Runtime-or-SourceGen).

## Limitations
* Currently, generic methods will not provide any auto-shim logic on the generic constraints.
* Returns and parameters containing deep generic types (e.g., `Func<TestClass>`) will not be auto-shimmed; except for `IEnumerable<>`