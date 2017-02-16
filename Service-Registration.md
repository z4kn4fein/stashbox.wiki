##Standard
The following example shows how you can bind your service to an interface or abstract base class.
```c#
container.RegisterType<ICreature, Elf>();
//or without generic parameters
container.RegisterType(typeof(ICreature), typeof(Elf));

//resolution
var creature = container.Resolve<ICreature>();
//or without generic parameters
var creature = container.Resolve(typeof(ICreature));
```
> The container will resolve the *Elf* type as an *ICreature*.

You can also register a service to itself, without specifying a base.
```c#
container.RegisterType<Elf>();
//or without generic parameters
container.RegisterType(typeof(Elf));

//resolution
var elf = container.Resolve<Elf>();
//or without generic parameters
var elf = container.Resolve(typeof(Elf));
```
> **Every function on the container is available with generic parameters and with simple type arguments as well.**

##Named
If you want to bind more implementations to a single service type then you can name your registration in the following way:
```c#
container.RegisterType<ICreature, Dwarf>("Bruenor");
container.RegisterType<ICreature, Drow>("Drizzt");

//resolution
var creature = container.Resolve<ICreature>("Bruenor");
```
> **Every registration can be named.**

##Instance
In some cases, you may want to use already instantiated services as dependencies:
```c#
var elf = new Elf();
container.RegisterInstance<ICreature>(elf);
```
> The container will return with the prepared instance every time when an ICreature is being resolved.

##ReMap
Stashbox supports the remapping of already registered services:
```c#
container.RegisterType<IDwarf, Bruenor>();
container.ReMap<IDwarf, Pwent>();
```
##WireUp
Similar to the *Instance* registration except that with this type of registration the container will execute further operations (member injection, container extensions, etc.) on the registered instance.
```c#
var elf = new Elf();
container.WireUp<ICreature>(elf);
```
##BuildUp
Similar to the *WireUp* except that with this method the container will execute post build operations e.g. member injection, container extensions, etc. on the given instance without registering it into the container.
```c#
var elf = new Elf();
var builtElf = container.BuildUp<ICreature>(elf);
```
##Injection parameters
If you have some special parameters in your service's constructor which you'd like to set manually (primitive types for example, or some pre-evaluated values) you can use injection parameters.
```c#
class Drizzt : IDrow
{
	public Drizzt(IWeapon leftHand, IWeapon rightHand)
	{
		//...
	}
}
container.RegisterType<IWeapon, Twinkle>();
container.PrepareType<IDrow, Drizzt>().WithInjectionParameters(new InjectionParameter { Value = new Icingdeath(), Name = "rightHand" }).Register();
```
> The configuration above indicates that Stashbox will inject the pre-evaluated *Icingdeath* object as Drizzt's right-hand weapon and the other one will be resolved through the standard registration.

##Container factory
You can also register a service with a factory delegate which gets the container itself as an argument.
```c#
container.PrepareType<IDrow, Drizzt>().WithFactory(container => new Drizzt(container.Resolve<IWeapon>(), container.Resolve<IWeapon>())).Register();
```
