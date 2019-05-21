Stashbox supports the service registration via `ICompositionRoot` implementations.
```c#
class DwarfCompositionRoot : ICompositionRoot
{
    public void Compose(IStashboxContainer container)
    {
       container.Register<IDwarf, Bruenor>();
       container.Register<IDwarf, Pwent>();
    }
}
```

You can wire up your `ICompositionRoot` implementation during the registration:
```c#
container.ComposeBy<DwarfCompositionRoot>();
```

You can also let the container find and execute all available `ICompositionRoot` implementations inside an assembly:
```c#
container.ComposeAssembly(assembly);
//or
container.ComposeAssemblies(new[] { assembly1, assembly2 });
```
> The container will search for `ICompositionRoot` implementations inside the given assemblies and will execute their `Compose()` method passing itself as a parameter.