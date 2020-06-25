With lifetime managers you can customize the way how Stashbox will manage the lifecycle of your services.

## Default lifetime
You can control which lifetime should be used when you don't specify one during the registration of a service. By default it's the Transient lifetime, but you can modify it with the `new StashboxContainer(config => config.WithDefaultLifetime(<LIFETIME>))` container configuration option. You can choose either from the pre-defined lifetimes in the `Lifetimes` static class or use a [custom one](#custom-lifetime).

## Transient lifetime
With this lifetime configuration, a new instance is created for every resolution request.
```c#
container.Register<IDrow, Drizzt>();
// or
container.Register<IDrow, Drizzt>(config => config.WithLifetime(Lifetimes.Transient));
```

## Singleton lifetime
If you register your service with a singleton lifetime, Stashbox will create an instance from the requested service at the first resolution, and will store it for further requests.
```c#
container.RegisterSingleton<IDrow, Drizzt>();
// or
container.Register<IDrow, Drizzt>(config => config.WithLifetime(Lifetimes.Singleton));
```
## Scoped lifetime
If you register your service with scoped lifetime, Stashbox will create a singleton instance for every scope opened from the container.
```c#
container.RegisterScoped<IDrow, Drizzt>();
// or
container.Register<IDrow, Drizzt>(config => config.WithLifetime(Lifetimes.Scoped));

using(var scope = container.BeginScope())
    var drizzt = scope.Resolve<IDrow>();
```
> The scoped service will be resolved to the same instance (singleton) for the entire lifetime of the scope.

## Named scope lifetime
Same as the scoped lifetime except that the given service will be only selected when the resolution request is coming from a scope with the same name.
```c#
container.Register<IDrow, Drizzt>(config => config.InNamedScope("CompanionsOfTheHall"));

using(var scope = container.BeginScope("CompanionsOfTheHall"))
    var drow = scope.Resolve<IDrow>(); // Drizzt
```
The same applies to services which are defining scopes within themselves:
```c#
container.Register<CompanionsOfTheHall>(config => config.DefinesScope("CompanionsOfTheHall"));
container.Register<IDrow, Drizzt>(config => config.InNamedScope("CompanionsOfTheHall"));
// Or
container.Register<IDrow, Drizzt>(config => config.InScopeDefinedBy<CompanionsOfTheHall>());
```

## Per scoped request lifetime
With this lifetime the requested service will behave like a singleton, but only within a scoped dependency request. That means every scoped service will get a new exclusive instance as dependency, which will be used by their sub-dependencies as well (like a singleton).
```c#
container.Register<IDrow, Drizzt>(config => config.WithPerScopedRequestLifetime());
```

## Custom lifetime
If you'd like to use a custom lifetime then you can create your own implementation by inheriting either from `FactoryLifetimeDescriptor` or from `ExpressionLifetimeDescriptor` depending on how do you want to manage the given service, then you can pass it to the `WithLifetime()` configuration method.

- **ExpressionLifetimeDescriptor**: With this you can build your lifetime manager based on the expression form of the service instantiation.
  ```c#
  class DwarvenLifetime : ExpressionLifetimeDescriptor
  {
      protected override Expression ApplyLifetime(
          Expression expression, // The expression which describes the service creation
          ServiceRegistration serviceRegistration, 
          ResolutionContext resolutionContext, 
          Type resolveType)
      {
          // Lifetime managing functionality
      }
  }
  ```

- **FactoryLifetimeDescriptor**: With this you can build your lifetime manager based on a pre-compiled factory delegate used for service instantiation.
  ```c#
  class DwarvenLifetime : FactoryLifetimeDescriptor
  {
      protected override Expression ApplyLifetime(
          Func<IResolutionScope, object> factory, // The factory used for service creation
          ServiceRegistration serviceRegistration, 
          ResolutionContext resolutionContext, 
          Type resolveType)
      {
          // Lifetime managing functionality
      }
  }
  ```
Then you can use your lifetime manager like this:
```c#
container.Register<IDwarf, Bruenor>(config => config.WithLifetime(new DwarvenLifetime()));
```
> You can check the already implemented [lifetime managers](https://github.com/z4kn4fein/stashbox/tree/master/src/Lifetime) for an example.