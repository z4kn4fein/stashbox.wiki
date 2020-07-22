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
public class FrostEffect : IWeapon
{
    public FrostEffect(IWeapon weapon)
    { }

    public int CalculateDemage() 
    { /* add the frost bonus to the original damage */ }
}

container.Register<IWeapon, Sword>()
         .RegisterDecorator<IWeapon, FrostEffect>();

var weapon = container.Resolve<IWeapon>(); // new FrostEffect(new Sword()));
```

## Wrappers
Decorators are also applied to wrapped services:
```c#
container.Resolve<Lazy<IWeapon>>(); // new Lazy<IWeapon>(new FrostEffect(new Sword())));
```
The decorator can also depend on the original service as a wrapper:
```c#
public class FrostEffect : IWeapon
{
    public FrostEffect(Func<IWeapon> weapon)
    { }
}
```

## Generic decorators
Stashbox supports the registration of open generic decorators which allows the decoration of open generic services.

```c#
public class Sword<TRune> : IWeapon<TRune> { }
public class FrostEffect<TRune> : IWeapon<TRune> { }

container.Register(typeof(IWeapon<>), typeof(Sword<>))
         .RegisterDecorator(typeof(IWeapon<>), typeof(FrostEffect<>));

var weapon = container.Resolve<IWeapon<RuneOfIce>>(); // new FrostEffect<RuneOfIce>(new Sword<RuneOfIce>());
```
> The generic constraint filter [described here](https://github.com/z4kn4fein/stashbox/wiki/Generics#collection-filters-by-constraints) also works with decorators.

## Lifetime
Decorator services could have their own lifetime:
```c#
container.RegisterScoped<IWeapon, Sword>()
         .RegisterDecorator<IWeapon, FrostEffect>(config => config.WithTransientLifetime());

var weapon = container.Resolve<IWeapon>(); // Transient[new FrostEffect](Scoped[new Sword()]) 
```
But when they don't have set any, they will use the lifetime of the decorated service.
```c#
container.RegisterScoped<IWeapon, Sword>()
         // as the decorator doesn't have its own lifetime, 
         // it'll use the decorated service's lifetime.
         .RegisterDecorator<IWeapon, FrostEffect>();

// the decorator inherits the decoratee's scoped lifetime
var weapon = container.Resolve<IWeapon>(); // Scoped[new FrostEffect](Scoped[new Sword()]) 
```

### Order of nested decorators
The decoration order is the same as the registration order of the decorators:
```c#
container.Register<IWeapon, Sword>()
         .RegisterDecorator<IWeapon, FrostEffect>()
         .RegisterDecorator<IWeapon, ChillToTheBone>()

var weapon = container.Resolve<IWeapon>(); // new ChillToTheBone(new FrostEffect(new Sword()));
```

## Conditinal decoration
With the [conditional resolution api](https://github.com/z4kn4fein/stashbox/wiki/Conditional-resolution) you can control when a decorator should be selected to a given service.
```c#
container.Register<IWeapon, Sword>("Sword")
         .Register<IWeapon, Axe>("Axe")
         // select only when the type Sword is being resolved.
         .RegisterDecorator<IWeapon, FrostEffect>(config => config.WhenDecoratedServiceIs<Sword>())
         // select only when the type Axe is being resolved.
         .RegisterDecorator<IWeapon, FireEffect>(config => config.WhenDecoratedServiceIs<Axe>());

var sword = container.Resolve<IWeapon>("Sword"); // new FrostEffect(new Sword());
var axe = container.Resolve<IWeapon>("Axe"); // new FireEffect(new Axe());
```
Another example with attributes:
```c#
class Drizzt
{
    [ElvenSword]
    public IWeapon Weapon { get; set; }
}

class Bruenor
{
    [DwarvenAxe]
    public IWeapon Weapon { get; set; }
}

container.Register<IWeapon, Scimitar>(config => config.WhenDependantIs<Drizzt>())
         .Register<IWeapon, Axe>(config => config.WhenDependantIs<Bruenor>())
         .RegisterDecorator<IWeapon, Silver>(config => config.WhenHas<ElvenSwordAttribute>())
         .RegisterDecorator<IWeapon, Mithral>(config => config.WhenHas<DwarvenAxeAttribute>());

var bruenor = container.Resolve<Bruenor>(); // new Bruenor { Weapon = new Mithral(new Axe()); }
var drizzt = container.Resolve<Drizzt>(); // new Drizzt { Weapon = new Silver(new Scimitar()); }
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