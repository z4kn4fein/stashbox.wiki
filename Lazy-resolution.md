##`Lazy<T>`
If you need something lazy loaded, just ask Stashbox and it'll wrap your service into a `Lazy<T>` type.
```c#
container.RegisterType<ICreature, Dwarf>("Bruenor");
container.RegisterType<ICreature, Drow>("Drizzt");
container.RegisterType<ICreature, Human>("Catti-brie");
container.RegisterType<ICreature, Barbarian>("Wulfgar");
container.RegisterType<ICreature, Halfling>("Regis");
```
Then you can get your service lazy loaded in the following way:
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
##`Func<T>`
You can also use the `Func<T>` resolution feature of the container, which also allows lazy resolution.
```c#
var lazyMemberOfTheCompanionsOfTheHallFactory = container.Resolve<Func<ICreature>>("Regis");
var regis = lazyMemberOfTheCompanionsOfTheHallFactory();
```