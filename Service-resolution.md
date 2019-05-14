## Standard
The following example shows how you can request a service instance from the container by its type.
```c#
class Drizzt : IDrow
{
    public Drizzt(IWeapon weapon)
    {
        //... 
    }
}

container.Resolve<IDrow>();
//or without generic parameters
container.Resolve(typeof(IDrow));
```

## Named
When you have multiple registrations differentiated by names, you can select the right one by passing its name to the `Resolve()` method.
```c#
container.Resolve<IDrow>(Names.Drizzt);
//or without generic parameters
container.Resolve(typeof(IDrow), Names.Drizzt);
```
> You can also use *named injection* with the `DependencyAttribute` described [here](https://github.com/z4kn4fein/stashbox/wiki/Attributes).

## Dependency override
At resolution time you have the option to override the dependencies of your resolved service by passing them as an `object[]` to the `Resolve()` method.
```c#
class Twinkle : IWeapon
{
}

container.Resolve<IDrow>(dependencyOverrides: new object[] { new Twinkle() });
```

## Failing resolution handling
When the resolution of a service fails, by default the container throws a `ResolutionFailedException` with details about the failure in its `Message` property, however, you can override this behavior by setting the `nullResultAllowed` parameter of the `Resolve()` method to `true`. With this, instead of throwing the `ResolutionFailedException` just a null result will be returned by the container.
```c#
container.Resolve<IDrow>(nullResultAllowed: true);
```

## On the fly activation
When you only want to quickly build up an instance from a type (just as you'd do it with `Activator.CreateInstance()`) without a registration, you have the option to use the container's `Activate()` method. It also allows dependency overriding with `object` arguments and depending on the container's configuration it also can perform member injection on the created instance.
```c#
container.Activate<IDrow>();
// or with dependency override
container.Activate<IDrow>(new Twinkle());
```
## BuildUp
You have the option to request an *on the fly* post-processing (member/method injection, execute container extensions etc.) on an already instantiated service with the `BuildUp()` method.
```c#
var drizzt = new Drizzt();
var builtDrizzt = container.BuildUp(drizzt);
```
## Binding an instance to a `ResolutionScope`
You have the option to bind an already instantiated service to a `ResolutionScope`. This means that the service's lifetime will be tracked by the given scope and will be disposed when the scope is being disposed.
```c#
var drizzt = new Drizzt();
var builtDrizzt = scope.PutInstanceInScope(drizzt);
```
You can also disable the lifetime tracking by passing `true` for the `withoutDisposalTracking` parameter, then only the strong reference to the instance will be dropped when the scope is being disposed.
```c#
var drizzt = new Drizzt();
var builtDrizzt = scope.PutInstanceInScope(drizzt, true);
```