Stashbox is a lightweight, portable dependency injection framework for .NET based solutions.

## Core attributes
 - Thread-safe and lock-free operations.
 - Memory efficency - reduces its memory footprint as much as possible.
 - [Circular dependency detection](https://github.com/z4kn4fein/stashbox/wiki/Container-configuration#options-available) - checks the dependency tree for cycles and throws a specific [CircularDependencyException](https://github.com/z4kn4fein/stashbox/wiki/Exceptions#circulardependencyexception) if it finds any. 
 - [Diagnostics](https://github.com/z4kn4fein/stashbox/wiki/Container-diagnostics) - detects and warns about common configuration issues.
 - [Fast feedback](https://github.com/z4kn4fein/stashbox/wiki/Exceptions) - throws exceptions early with as much detail about the issue as possible.

## Features
 - [Fluent interface](https://github.com/z4kn4fein/stashbox/wiki/Fluent-registration-api) - for faster and easier configuration, [attribute based](https://github.com/z4kn4fein/stashbox/wiki/Resolution-by-attributes) and [conventional resolution](https://github.com/z4kn4fein/stashbox/wiki/Conventional-resolution) is also supported.
 - [Interface/implementation mapping](https://github.com/z4kn4fein/stashbox/wiki/Service-registration) - [single service](https://github.com/z4kn4fein/stashbox/wiki/Service-registration#standard), [instance registration](https://github.com/z4kn4fein/stashbox/wiki/Service-registration#instance), service [remapping](https://github.com/z4kn4fein/stashbox/wiki/Service-registration#remap) and replacing is also supported.
 - [Named registration](https://github.com/z4kn4fein/stashbox/wiki/Service-registration#named) - multiple implementations are identifiable with names.
 - [Assembly registration](https://github.com/z4kn4fein/stashbox/wiki/Assembly-registration) - service lookup in assemblies and auto determining the interface types.
 - [Factory delegate registration](https://github.com/z4kn4fein/stashbox/wiki/Factory-registration) - factory delegate registration with parameters (used for dependency overriding). 
 - [Open generic registration](https://github.com/z4kn4fein/stashbox/wiki/Generics) - closed generic types are constructed from open generic definitions with constraint and nested generic definition checking.
 - [Wiring into the container](https://github.com/z4kn4fein/stashbox/wiki/Service-registration#wireup) - further operations like member and method injection is executed on existing instances.
 - [Initializer / finalizer](https://github.com/z4kn4fein/stashbox/wiki/Scopes#cleanup-delegate) - custom initializer *(called when a service is instantiated by the container)* and finalizer *(called when the container or scope which created the service is being disposed)* actions can be set.
 - [Multiple service resolution](https://github.com/z4kn4fein/stashbox/wiki/Multi-resolution) - all registered implementation of a service can be obtained.
 - [Unknown type resolution](https://github.com/z4kn4fein/stashbox/wiki/Container-configuration#options-available) - non-registered services can be resolved or injected.
 - [Default and optional value injection](https://github.com/z4kn4fein/stashbox/wiki/Container-configuration#options-available) - primitive types or dependencies with default or optional values can be injected.
 - [Building up existing instances](https://github.com/z4kn4fein/stashbox/wiki/Service-resolution#buildup) - member and method injection is executed on existing instances without wiring them into the container.
 - [Child containers](https://github.com/z4kn4fein/stashbox/wiki/Scopes#child-scopes) - building up and maintaining the parent/child hierarchy between the containers.
 - [Lifetime scopes](https://github.com/z4kn4fein/stashbox/wiki/Scopes#lifetime-scope) - maintaining the lifetime of scoped registrations.
 - [Lifetime management](https://github.com/z4kn4fein/stashbox/wiki/Lifetimes) - `Singleton`, `Scoped`, `NamedScope` and `PerResolutionRequest` are built-in, but custom, user-defined lifetimes are supported as well.
 - [Conditional resolution](https://github.com/z4kn4fein/stashbox/wiki/Conditional-resolution) - attribute, parent-type and custom, user-defined conditions can be specified.
 - [IDisposable and IAsyncDisposable object tracking](https://github.com/z4kn4fein/stashbox/wiki/Scopes#disposal) - `IDisposable` and `IAsyncDisposable` objects are disposed by the container.
 - [Generic wrappers](https://github.com/z4kn4fein/stashbox/wiki/Generic-wrappers)
     - Collections: everything assignable to `IEnumerable<T>` e.g. `T[]`, `ICollection<T>`, `IReadOnlyCollection<T>`, `IList<T>` etc.
     - `Lazy<>`, `Func<>`, `Tuple<>`
     - [Parameter injection with delegate arguments](https://github.com/z4kn4fein/stashbox/wiki/Delegate-resolution) (e.g. `Func<TParam, TService>`, `Func<TParam1, TParam2, TService>`) applied to subdependencies as well.
     - Nested wrappers like `Tuple<TService, IEnumerable<Func<TParam, Lazy<TService1>>>>`.
 - [Custom resolvers](https://github.com/z4kn4fein/stashbox/wiki/Resolvers) - the existing activation rutines are extendable with custom resolvers.
 - [Custom configuration](https://github.com/z4kn4fein/stashbox/wiki/Container-configuration) - the behavior of the container can be controlled by custom configuration options.
 - [Decorator support / Interception](https://github.com/z4kn4fein/stashbox/wiki/Decorators) - decorator services can be registered and used for interception with [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy).