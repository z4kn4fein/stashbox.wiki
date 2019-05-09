
## Standard
The following example shows how you can bind your service to an interface or abstract base class.
```c#
container.Register<ICreature, Elf>();
//or without generic parameters
container.Register(typeof(ICreature), typeof(Elf));

//resolution
var creature = container.Resolve<ICreature>();
//or without generic parameters
var creature = container.Resolve(typeof(ICreature));
```
> The container will resolve the *Elf* type as an *ICreature*.

You can also register a service to itself, without specifying a base.
```c#
container.Register<Elf>();
//or without generic parameters
container.Register(typeof(Elf));

//resolution
var elf = container.Resolve<Elf>();
//or without generic parameters
var elf = container.Resolve(typeof(Elf));
```

## Named
If you want to bind more implementations to a single service type then you can name your registration in the following way:
```c#
container.Register<ICreature, Dwarf>("Bruenor");
container.Register<ICreature, Drow>("Drizzt");

//resolution
var creature = container.Resolve<ICreature>("Bruenor");
```
> As the name is an `object` it can be anything.

## Instance
In some cases, you may want to use already instantiated services as dependencies:
```c#
var elf = new Elf();
container.RegisterInstanceAs<ICreature>(elf);
```
> The container will always return with the prepared instance, when an ICreature is requested.

## ReMap
Stashbox supports the remapping of already registered services:
```c#
container.Register<IDwarf, Bruenor>();
container.ReMap<IDwarf, Pwent>();
```
> If there are multiple services mapped to an interface, *ReMap* will replace all of them with the given one, if you want to replace only one specified service, use the **ReplaceExisting()** configuration e.g. `container.Register<IDwarf, Bruenor>(context => context.ReplaceExisting());`

## WireUp
Similar to the *Instance* registration except that this type of registration will tell the container, that it should execute further operations (member injection, container extensions, etc.) on the registered instance.
```c#
var elf = new Elf();
container.WireUp<ICreature>(elf);
```
## BuildUp
Similar to the *WireUp* except that the given instance will not be registered into the container.
```c#
var elf = new Elf();
var builtElf = container.BuildUp<ICreature>(elf);
```
## Injection parameters
If you have some special parameters in your services constructor which you'd like to set manually (primitive types for example, or some pre-evaluated values) you can use injection parameters.
```c#
class Drizzt : IDrow
{
    public Drizzt(IWeapon leftHand, IWeapon rightHand)
    {
        //...
    }
}
container.Register<IWeapon, Twinkle>();
container.Register<IDrow, Drizzt>(context => context.WithInjectionParameters(new InjectionParameter { Value = new Icingdeath(), Name = "rightHand" });
```
> The configuration above indicates that Stashbox will inject the pre-evaluated *Icingdeath* object as Drizzts right-hand weapon and the other one will be resolved through the standard registration.