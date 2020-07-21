Stashbox supports the registration of decorator services to take advantage of the [Decorator pattern](https://en.wikipedia.org/wiki/Decorator_pattern).

## Example
```c#
// here we have a regular sword.
public class Sword : IWeapon
{ 
    public int CalculateDamage() 
    { }
}

// let's give it some magical traits!
public class FrostSword : IWeapon
{
    public FrostSword(IWeapon weapon)
    { }

    public int CalculateDemage() 
    { /* add the frost bonus to the original damage */ }
}

container.Register<IWeapon, Sword>()
         .RegisterDecorator<IWeapon, FrostSword>();

var weapon = container.Resolve<IWeapon>(); // new FrostSword(new Sword()));
```

## Wrappers
Decorators are also applied to wrapped services:
```c#
container.Resolve<Lazy<IWeapon>>(); // new Lazy<IWeapon>(new FrostSword(new Sword())));
```
The decorator can also depend on the original service as a wrapper:
```c#
public class FrostSword : IWeapon
{
    public FrostSword(Func<IWeapon> weapon)
    { }
}
```

## Generic decorators
Stashbox supports the registration of open generic decorators which allows the decoration of open generic services.

```c#
public class Sword<TRune> : IWeapon<TRune> { }
public class FrostSword<TRune> : IWeapon<TRune> { }

container.Register(typeof(IWeapon<>), typeof(Sword<>))
         .RegisterDecorator(typeof(IWeapon<>), typeof(FrostSword<>));

var weapon = container.Resolve<IWeapon<RuneOfIce>>(); // new FrostWind<RuneOfIce>(new Sword<RuneOfIce>());
```
> The generic constraint filter [described here](https://github.com/z4kn4fein/stashbox/wiki/Generics#collection-filters-by-constraints) also works with decorators.

## Lifetime
Decorator services could have their own lifetime:
```c#
container.RegisterScoped<IWeapon, Sword>()
         .RegisterDecorator<IWeapon, FrostSword>(config => config.WithTransientLifetime());

// the decorator gets transient lifetime, 
// the decorated service remains scoped.
var weapon = container.Resolve<IWeapon>(); // Transient[new FrostSword](Scoped[new Sword()]) 
```
But when they don't have set any, they will use the lifetime of the decorated service.
```c#
container.RegisterScoped<IWeapon, Sword>()
         // as the decorator doesn't have its own lifetime, 
         // it'll use the decorated service's lifetime.
         .RegisterDecorator<IWeapon, FrostSword>();

// the decorator inherits the decoratee's scoped lifetime
var weapon = container.Resolve<IWeapon>(); // Scoped[new FrostSword](Scoped[new Sword()]) 
```

### Order of nested decorators
The decoration order is the same as the registration order of the decorators:
```c#
container.Register<IWeapon, Sword>()
         .RegisterDecorator<IWeapon, FrostSword>()
         .RegisterDecorator<IWeapon, ChillToTheBone>()

var piwafwi = container.Resolve<ICloak>(); 
// new ChillToTheBone(new FrostSword(new Sword()));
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
With the decorator support and with the proxy generator of [Castle DynamicProxy](http://www.castleproject.org/projects/dynamicproxy/) we can take the advantage of the benefits of Aspect Oriented Programming:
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