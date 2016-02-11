Stashbox allows you to resolve all the available services bound to an interface or base class.
```c#
container.RegisterType<ICreature, Dwarf>("Bruenor");
container.RegisterType<ICreature, Drow>("Drizzt");
container.RegisterType<ICreature, Human>("Catti-brie");
container.RegisterType<ICreature, Barbarian>("Wulfgar");
container.RegisterType<ICreature, Halfling>("Regis");

//resolution
var companionsOfTheHall = container.ResolveAll<ICreature>();

//or
class CompanionsOfTheHall
{
	public CompanionsOfTheHall(IEnumerable<ICreature> members)
	{
		//...
	}
	
	//or
	
	public CompanionsOfTheHall(ICreature[] members)
	{
		//...
	}
}
```