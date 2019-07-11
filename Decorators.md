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

container.Register<ICloak, Cloak>()
         .RegisterDecorator<ICloak, Piwafwi>();

var piwafwi = container.Resolve<ICloak>(); // new Piwafwi(new Cloak()));
```

## Wrappers
The wrapped service will be the decorator which holds the original one:
```c#
container.Resolve<Lazy<ICloak>>(); // new Lazy<ICloak>(new Piwafwi(new Cloak())));
```
The decorator can depend on the original service as a wrapper:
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
The decorator service gets the lifetime configuration directly from the original service.

### Order of nested decorators
The decoration order is the same as the registration order of the decorators:
```c#
container.Register<ICloak, Cloak>()
         .RegisterDecorator<ICloak, Piwafwi>()
         .RegisterDecorator<ICloak, PiwafwiOfFireResistance>()
         .RegisterDecorator<ICloak, PiwafwiDestroyedBySun>();

var piwafwi = container.Resolve<ICloak>(); // new PiwafwiDestroyedBySun(new PiwafwiOfFireResistance(new Piwafwi(new Cloak())));
```

## Customizations
You can customize your decorator registrations with the subset of the [fluent configuration api](https://github.com/z4kn4fein/stashbox/wiki/Fluent-registration-api).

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
With the decorator pattern support and with the proxy generator of [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy/) we can take the advantage of the Aspect Oriented Programmings benefits.
#### Example
```c#
public class BarbarianAttackInterceptor : IInterceptor 
{
    public void Intercept(IInvocation invocation)
    {
        Shout("TEMPUS!");
        invocation.Proceed();
    }
}

var proxyBuilder = new DefaultProxyBuilder();
var barbarianProxy = proxyBuilder
    .CreateInterfaceProxyTypeWithTargetInterface(
         typeof(IBarbarian), 
         new Type[0], 
         ProxyGenerationOptions.Default);

container.Register<IInterceptor, BarbarianAttackInterceptor>()
         .Register<IBarbarian, Wulfgar>()
         .RegisterDecorator<IBarbarian>(barbarianProxy);
```