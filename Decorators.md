Stashbox supports the decoration of all the built-in service types (including wrappers, open generics, etc.) by injecting the decorator service into the resolution graph. With this, you can use the decorated services like the original ones.

## Example
```c#
public class Cloak: ICloak
{
    //...
}

public class Piwafwi : ICloak
{
    public Piwafwi(ICloak cloak)
    {
	//...
    }
}

container.RegisterType<ICloak, Cloak>();
container.RegisterDecorator<ICloak, Piwafwi>();

var piwafwi = container.Resolve<ICloak>();
```

## Wrappers
The wrapped service will be the decorator holding the original one, this `var piwafwi = container.Resolve<Lazy<ICloak>>();` will return the decorator wrapped by the `Lazy<>`. 
The decorator also can depend on the original service as a wrapper:
```c#
public class Piwafwi : ICloak
{
    public Piwafwi(Func<ICloak> cloak)
    {
	//...
    }
}
```

## Lifetime
The decorator service inherits the lifetime configuration of the original service.

### Order of nested decorators
The decoration order is the same as the registration order of the decorators:
```c#
container.RegisterType<ICloak, Cloak>();
container.RegisterDecorator<ICloak, Piwafwi>();
container.RegisterDecorator<ICloak, PiwafwiOfFireResistance>();
container.RegisterDecorator<ICloak, PiwafwiDestroyedBySun>();

var piwafwi = container.Resolve<ICloak>(); // new PiwafwiDestroyedBySun(new PiwafwiOfFireResistance(new Piwafwi(new Cloak())));
```

## Customizations
You can customize your decorator registration with the [fluent configuration api](https://github.com/z4kn4fein/stashbox/wiki/Fluent-configuration).

Available options:
```c#
container.RegisterDecorator<IDrow, Drizzt>(context => context
    .WithInjectionParameters(...)
    .WithConstructorSelectionRule(...)
    .WithAutoMemberInjection(...)
    .WithConstructorByArgumentTypes(...)
    .WithConstructorByArguments(...)
    .WithoutDisposalTracking()
    .ReplaceExisting());
```

## Interception
With the decorator pattern support and with the proxy generator of the [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy/) we can take the advantage of the Aspect Oriented Programming's benefits.
#### Example
```c#
public class BarbarianAttackInterceptor : IInterceptor 
{
    public void Intercept(IInvocation invocation)
    {
        Shout("TEMPUS!")
        invocation.Proceed();
    }
}

var barbarianProxy = proxyBuilder.CreateInterfaceProxyTypeWithTargetInterface(typeof(IBarbarian), new Type[0], ProxyGenerationOptions.Default);

container.RegisterType<IInterceptor, BarbarianAttackInterceptor>();
container.RegisterType<IBarbarian, Wulfgar>();
container.RegisterDecorator<IBarbarian>(barbarianProxy, context => context
    .WithConstructorSelectionRule(Rules.ConstructorSelection.PreferMostParameters));
```