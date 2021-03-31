### v1.6.1
Fixed override/add method with parameters causing exception.
Property and field overrides/adds can be done with methods.
MissingMemberException instead of InvalidCastException thrown for unmatched shim members.

### v1.6.0
Able to add methods/properties to shims.
Can override shim method/property from underlying implementation.

### v1.5.0
Support implemented interface methods.
Support for shimming generic methods.
Dropped StaticShimAttribute.IsConstructor property.
Removed .NET Core 3.1 build.

### v1.4.2
Dedicated ConstructorShimAttribute.
StaticShimAttribute can be applied to interface for factory default.

### v1.4.1
Updated packages.

### v1.4.0
Can shim factory methods to provide constructors for concrete type.
Removed need to specify the underlying return type when auto-shimming.

### v1.3.0
Support renaming underlying members in shims.

### v1.2.1
Support for shim of static fields.
Shim supports heirarchical definitions (e.g., IDisposable).

### v1.2.0
Added support to shim implementation fields using properties.

### v1.1.0
Renamed Shimterface class to ShimBuilder, to fix namespace collision.

### v1.0.0.1
Rebuilt for .NET Standard 2.1

### v1.0.0.0
Original release for .NET Core
