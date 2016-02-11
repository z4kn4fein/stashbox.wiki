For a deeper customization you can use the following built-in attributes to get more control on the dependency resolution.
##Constructor injection
If you'd like to specify your preferences about which constructor you want to use for resolution, you can use the `InjectionConstructor` attribute.
```c#
class Bruenor : IDwarf
{
	public Bruenor(IWeapon weapon)
	{ 
		//...
	}
	
	[InjectionConstructor]
	public Bruenor(IShield shield, IWeapon weapon)
	{
		//...
	}
}
```
If you have multiple registrations for a service, you can use the `Dependency` attribute to specify which one you want to being injected.
```c#
class Drizzt : IDrow
{
	public Drizzt([Dependency("Twinkle")]IWeapon leftHand, [Dependency("Icingdeath")]IWeapon rightHand)
	{
		//...
	}
}

container.RegisterType<IWeapon, Twinkle>("Twinkle");
container.RegisterType<IWeapon, Icingdeath>("Icingdeath");
```
##Member injection
Stashbox supports property and field injection, again with the `Dependency` attribute.
```c#
class Drizzt : IDrow
{
	[Dependency("Icingdeath")]
	public IWeapon RightHand { get; set; }
	
	[Dependency("Twinkle")]
	private IWeapon leftHand;
}

container.RegisterType<IWeapon, Twinkle>("Twinkle");
container.RegisterType<IWeapon, Icingdeath>("Icingdeath");
```
##Injection method
Stashbox supports the invocation of methods at resolve time if you decorate them with the `InjectionMethod` attribute.
```c#
class Drizzt : IDrow
{
	[InjectionMethod]
	public void CallGuenhwyvar([Dependency("orcs")]IEnumerable<ICreature> targets)
	{
		//...
	}
}
```