In some cases, you may want to use factory delegates to activate your services and use pre-evaluated values to override their dependencies. You can achieve this in the following ways:
## Requesting `Func<>`
You can request a factory delegate, which you can use later for creating your service by wrapping its type with `Func<>`.
```c#
class Catti : IHuman
{
    public Catti(IWeapon weapon)
    {
        //...
    }
}

container.Register<IWeapon, Khazidhea>();
container.Register<IHuman, Catti>();

var factory = container.Resolve<Func<IHuman>>();
var catti = factory();
```
You can also perform dependency overriding with delegate arguments.
```c#
var factory = container.Resolve<Func<IWeapon, IHuman>>();
var catti = factory(new Taulmaril());
```
> The container will choose the `Taulmaril` object we passed as a delegate argument as Catti's main weapon over the registered `Khazidhea`.

## Using the `ResolveFactory()`
You can request `Func<>` delegates also with the `ResolveFactory()` method.
```c#
var factory = container.ResolveFactory<IWeapon, IHuman>();
var catti = factory(new Taulmaril());
```
The main difference between this method and requesting `Func<>` directly from the container is that with `ResolveFactory()` you can create delegates without specifying the argument types with generic parameters.
```c#
var factory = container.ResolveFactory(typeof(IHuman), name: null, parameterTypes: typeof(IWeapon));
var catti = factory.DynamicInvoke(new Taulmaril());
```
> Any number of type arguments are supported.