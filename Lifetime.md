Stashbox supports the lifetime management of the service registrations, which means you can customize the way how Stashbox will manage the lifetime of your services.
##Transient lifetime
If you register your service with transient lifetime, Stashbox will always create a new instance of it.
```c#
container.PrepareType<IDrow, Drizzt>().WithLifetime(new TransientLifetime()).Register();
```
> If you don't specify any lifetime manager, Stashbox will use TransientLifetime by default.

##Singleton lifetime
If you register your service with singleton lifetime, Stashbox will create an instance from the requested service at the first resolution and stores it for the further requests.
```c#
container.PrepareType<IDrow, Drizzt>().WithLifetime(new SingletonLifetime()).Register();
```
##Scoped lifetime
If you register your service with scoped lifetime, Stashbox will create a singleton instance for every child scope opened from the container itself.
```c#
container.PrepareType<IDrow, Drizzt>().WithLifetime(new ScopedLifetime()).Register();
```
Then if you open a new scope: 
```c#
using(var scope = container.BeginScope())
    var scopedService = scope.Resolve<IScoped>();
> The scoped service will be the same instance (singleton) for the entire lifetime of the scope.
```
##Custom lifetime
If you'd like to use a custom lifetime then you can create your own by implementing the `LifetimeBase` base class and pass it to the `WithLifetime()` method.
```c#
class DwarvenLifetime : LifetimeBase
{
	//...
}

container.PrepareType<IDwarf, Bruenor>().WithLifetime(new DwarvenLifetime()).Register();
```
> You can check the already implemented `TransientLifetime` or `SingletonLifetime` as an example for a custom lifetime.