In some cases, you may want to use pre-evaluated values at resolution time to override the parameters which would be resolved by the container. You have two options to achieve this.
##Type overrides
Override parameters by their type:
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
var catti = container.Resolve<IHuman>(overrides: new[] { new TypeOverride(typeof(IWeapon), new Taulmaril()) });
```
> The configuration above indicates that instead of the standard registration, Stashbox will override Catti's weapon with Taulmaril.  

##Named overrides
Override parameters by their name:
```c#
var catti = container.Resolve<IHuman>(overrides: new[] { new NamedOverride("weapon", new Taulmaril()) });
```