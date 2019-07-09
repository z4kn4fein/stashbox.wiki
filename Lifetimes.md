With lifetime managers you can customize the way how Stashbox will manage the lifecycle of your services.
## Transient lifetime
With this lifetime configuration, for every resolution request, a new instance will be created from the registered service.
If you don't specify an explicit lifetime manager, the container will use the default `TransientLifetime`.

## Singleton lifetime
If you register your service with a singleton lifetime, Stashbox will create an instance from the requested service at the first resolution, and will store it for further requests.
```c#
container.RegisterSingleton<IDrow, Drizzt>();
```
## Scoped lifetime
If you register your service with scoped lifetime, Stashbox will create a singleton instance for every child scope opened from the container.
```c#
container.RegisterScoped<IDrow, Drizzt>();
```
Then if you open a new scope: 
```c#
using(var scope = container.BeginScope())
    var drizzt = scope.Resolve<IDrow>();
```
> The scoped service will be the same instance (singleton) for the entire lifetime of the scope.

## Named scope lifetime
Same as the scoped lifetime except that the service will only be selected by the container, when the resolution request is coming from a scope with the same name.
```c#
container.Register<IDrow, Drizzt>(config => config.InNamedScope("CompanionsOfTheHall"));
```
Then if you open a new named scope: 
```c#
using(var scope = container.BeginScope("CompanionsOfTheHall"))
    var drizzt = scope.Resolve<IDrow>();
```

## Per resolution request lifetime
With this lifetime the requested service will behave like a singleton, but only within the dependency graph of a resolution request.
```c#
container.Register<IDrow, Drizzt>(config => config.WithPerResolutionRequestLifetime());

class Entreri : IEnemyOfDrizzt { // has a dependency on Drizzt }
class Errtu : IEnemyOfDrizzt { // has a dependency on Drizzt }

// all the enemies will get the same instance of Drizzt
var enemiesOfDrizzt = container.ResolveAll<IEnemyOfDrizzt>();

// they will also get the same instance but a new one, because this is a new request
var enemiesOfDrizztAgain = container.ResolveAll<IEnemyOfDrizzt>();
```

## Custom lifetime
If you'd like to use a custom lifetime then you can create your own implementation by inheriting from the `LifetimeBase` base class and you can pass it to the `WithLifetime()` configuration method.
```c#
class DwarvenLifetime : LifetimeBase
{
    //...
}

container.Register<IDwarf, Bruenor>(context => context.WithLifetime(new DwarvenLifetime());
```
> You can check the already implemented [lifetime managers](https://github.com/z4kn4fein/stashbox/tree/master/src/Lifetime) as an example for a custom lifetime.