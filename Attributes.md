For a deeper customization you can use the following built-in attributes to get more control on the dependency resolution.
## Constructor injection
If you have multiple registrations for a service type, you can specify which one should be chosed by the container with the `Dependency` attribute.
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
## Member injection
The `Dependency` attribute also can be used for property and field injection.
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
## Injection method
The `InjectionMethod` attribute can used to specify which methods you want to get called when the container resolves the service.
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