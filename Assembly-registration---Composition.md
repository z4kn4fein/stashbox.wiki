## Assembly registration
You can register services defined within a given assembly:
```c#
container.RegisterAssembly(assembly);
```
> In this case all those services which are defined in the given assembly will be registered by their implemented interfaces and base types, and also by themselves.

You can also register an assembly by using just a type defined in it:
```c#
container.RegisterAssemblyContaining<Drizzt>();
```

You can pass an assembly collection also:
```c#
container.RegisterAssemblies(new[] { assembly1, assembly2 });
```

### Filter
You can specify which services you want to register from an assembly with a filter predicate:
```c#
container.RegisterAssembly(assembly, type => type == typeof(Drizzt));
//or
container.RegisterAssemblyContaining<Drizzt>(type => type == typeof(Drizzt));
//or 
container.RegisterAssemblies(new[] { assembly1, assembly2 }, type => type == typeof(Drizzt));
```

### Configuration
You can use the configurator parameter to configure the service registrations:
```c#
container.RegisterAssembly(assembly, configurator: context => context.WithScopedLifetime());
```