Stashbox supports the lazy resolution of the services:
```c#
container.RegisterType<ICreature, Dwarf>("Bruenor");
container.RegisterType<ICreature, Drow>("Drizzt");
container.RegisterType<ICreature, Human>("Catti-brie");
container.RegisterType<ICreature, Barbarian>("Wulfgar");
container.RegisterType<ICreature, Halfling>("Regis");
```
Then you can get your service lazily loaded by wrapping your type request into a `Lazy<T>` type.
```c#
var lazyMemberOfTheCompanionsOfTheHall = container.Resolve<Lazy<ICreature>>("Regis");
```
This works for every other injection type as well.
```c#
class CompanionsOfTheHall
{
	[Dependency("Regis")]
	public Lazy<ICreature> Regis { get; set; }

	public CompanionsOfTheHall([Dependency("Bruenor")]ICreature bruenor, [Dependency("Drizzt")]ICreature drizzt, [Dependency("Catti-brie")]ICreature cattibrie, [Dependency("Wulfgar")]ICreature wulfgar)
	{
		//...
	}
}
```