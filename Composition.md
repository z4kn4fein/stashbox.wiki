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

You can wire up your *ICompositionRoot* implementation by setting it explicitly during the registration:
```c#
container.ComposeBy<DwarfCompositionRoot>();
//... other composition root registrations
```

You can also let the container find and execute the available *ICompositionRoot* implementations inside an assembly or assemblies:
```c#
container.ComposeAssembly(assembly);
//or
container.ComposeAssemblies(new[] { assembly1, assembly2 });
```
> The container will search for *ICompositionRoot* implementations inside the given assemblies and will execute their `Compose()` method passing itself as a parameter, so **ONLY** the services that are registered in them will be wired into the container, any other services inside the assembly/assemblies will be excluded.