## Mapping to the same type
When you want to register multiple implementations of a service, you can differentiate them with a given **name**:
```c#
container.RegisterType<ICreature, Dwarf>("Bruenor");
container.RegisterType<ICreature, Drow>("Drizzt");
container.RegisterType<ICreature, Human>("Catti-brie");
container.RegisterType<ICreature, Barbarian>("Wulfgar");
container.RegisterType<ICreature, Halfling>("Regis");
```
Then you can get all of your services by calling the `ResolveAll()` method:
```c#
var companionsOfTheHall = container.ResolveAll<ICreature>();
```
## Injecting multiple services
You can also get all implementations injected into constructor/member/method:
```c#
class CompanionsOfTheHall
{
    [Dependency]
    public IReadOnlyCollection<ICreature> Members { get; set; }

    public CompanionsOfTheHall(IEnumerable<ICreature> members)
    { }
	
    //or
	
    public CompanionsOfTheHall(ICreature[] members)
    { }

    //or
	
    public CompanionsOfTheHall(ICollection<ICreature> members)
    { }

    //etc...
}
```
## Result type
You can also specify in which form you want to get the requested collection:
```c#
var companions = container.Resolve<IEnumerable<ICreature>>();
//or
var companions = container.Resolve<ICreature[]>();
//or
var companions = container.Resolve<IReadOnlyCollection<ICreature>>();

//etc...
```