## Mapping to the same type
When are registering multiple implementations for a service, you can request a collection of them:
```c#
// register all implementations.
container.Register<ICreature, Dwarf>("Bruenor")
         .Register<ICreature, Drow>("Drizzt")
         .Register<ICreature, Human>("Catti-brie")
         .Register<ICreature, Barbarian>("Wulfgar")
         .Register<ICreature, Halfling>("Regis");

// get all of them.
var companionsOfTheHall = container.ResolveAll<ICreature>();
```

## Injecting multiple services
You can also get all implementations by constructor injection:
```c#
class CompanionsOfTheHall
{
    public CompanionsOfTheHall(IEnumerable<ICreature> members)
    { }
}
```
Or property/field injection:
```c#
class CompanionsOfTheHall
{
    [Dependency]
    public IEnumerable<ICreature> Members { get; set; }
}
```

## Result type
You can also specify in which form you want to get the requested collection:
```c#
container.Resolve<IEnumerable<ICreature>>();
// or
container.Resolve<ICreature[]>();
// or
container.Resolve<IReadOnlyCollection<ICreature>>();
```