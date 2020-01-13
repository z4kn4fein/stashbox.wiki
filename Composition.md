Stashbox supports the service registration via `ICompositionRoot` implementations.
```c#
class MithralHall : ICompositionRoot
{
    public void Compose(IStashboxContainer container)
    {
       container.Register<IDwarf, Bruenor>()
                .Register<IDwarf, Pwent>();
    }
}
```

You can wire up your `ICompositionRoot` implementation during the registration:
```c#
container.ComposeBy<MithralHall>();
```

You can also let the container find and execute all available `ICompositionRoot` implementations inside an assembly:
```c#
container.ComposeAssembly(assembly);
//or
container.ComposeAssemblies(new[] { assembly1, assembly2 });
```
> The container will search for `ICompositionRoot` implementations inside the given assemblies and will execute their `Compose()` method passing itself as a parameter.
## Dependencies inside
Your `ICompositionRoot` implementation also can depend on services registered into the container:
```c#
class MithralHall : ICompositionRoot
{
    private readonly IForge forge;
    private readonly IMaterial material;

    public MithralHall(IForge forge, IMaterial material)
    {
        this.forge = forge;
        this.material = material;
    }

    public void Compose(IStashboxContainer container)
    {
       container.Register<IDwarf, Bruenor>(context => context
                    .WithInitializer(bruenor => burenor
                        .Prepare(this.forge.ForgeWeapon(this.material))))
                .Register<IDwarf, Pwent>();
    }
}
```
### Dependency override
You can also override it's dependencies at composition time:
```c#
container.ComposeBy<MithralHall>(new Undercity(), new Mithril());
```