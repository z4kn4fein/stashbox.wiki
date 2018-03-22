In some cases, you may want to use factory delegates to activate your services, and use pre-evaluated values to override their dependencies. You can achieve this with the following ways.
## Using `Func<>`
You can use `Func<>` to get factory delegates to create your services, and if you want, you can also override their dependencies with the delegate arguments.
```c#
class Catti : IHuman
{
    public Catti(IWeapon weapon)
    {
        //...
    }
}

container.RegisterType<IWeapon, Khazidhea>();
container.RegisterType<IHuman, Catti>();

//resolution
var factory = container.Resolve<Func<IWeapon, IHuman>>();
var catti = factory(new Taulmaril());
```
> The factory will create Catti and instead of the registered `Khazidhea`, Stashbox will inject `Taulmaril` as Catti's weapon through the delegate argument.

## Using the `ResolveFactory(...)` method
Stashbox supports the creation of factory delegates without generic parameters as well:
```c#
var factory = container.ResolveFactory(typeof(IHuman), name: null, parameterTypes: typeof(IWeapon));
var catti = factory.DynamicInvoke(new Taulmaril());
```
> Any number of type arguments are supported.

You can also use the generic version of the `ResolveFactory()`, in this case it will produce `Func<>` delegates:
```c#
var factory = container.ResolveFactory<IWeapon, IHuman>();
var catti = factory(new Taulmaril());
```