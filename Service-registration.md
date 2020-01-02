
## Standard
The following example shows how you can bind your service to an interface or abstract base class.
```c#
container.Register<ICreature, Elf>();
//or without generic parameters
container.Register(typeof(ICreature), typeof(Elf));
```
> The container will resolve the *Elf* type as an *ICreature*.

You can also register a service to itself, without specifying a base.
```c#
container.Register<Elf>();
//or without generic parameters
container.Register(typeof(Elf));
```

## Named
If you want to bind more implementations to a service type you have the option to differentiate them by names:
```c#
container.Register<ICreature, Dwarf>("Bruenor")
         .Register<ICreature, Drow>("Drizzt");
```
> The name parameter is an `object` so it can be anything else, not just `string`.

## Instance
In some cases, you may want to use already instantiated services as dependencies:
```c#
var elf = new Elf();
container.RegisterInstanceAs<ICreature>(elf);
```
> The container will always return with the prepared instance when an `ICreature` is requested.

You can also register multiple instances at the same time:
```c#
var dizzt = new Drizzt();
var bruenor = new Bruenor();
container.RegisterInstancesAs<ICreature>(dizzt, bruenor);
```

## ReMap
Stashbox supports the remapping of already registered services. 

**Important:** If there are multiple services mapped to an interface, *ReMap()* will replace all of them with the current one.
```c#
container.Register<IDwarf, Bruenor>()
         .ReMap<IDwarf, Pwent>();
```
> If you want to replace only one specified service, use the **ReplaceExisting()** configuration e.g. `container.Register<IDwarf, Bruenor>(context => context.ReplaceExisting());`

## WireUp
Similar to the [Instance registration](https://github.com/z4kn4fein/stashbox/wiki/Service-registration#instance) except that this will tell the container, that it should execute further operations (member injection, container extensions, etc.) on the registered instance during resolution.
```c#
var elf = new Elf();
container.WireUp<ICreature>(elf);
```
## Injection parameters
If you already have some pre-evaluated dependencies which you'd like to use at resolution time, then you can set them as injection parameters for your service.
```c#
class Drizzt : IDrow
{
    public Drizzt(IWeapon leftHand, IWeapon rightHand)
    {
        //...
    }
}

container.Register<IDrow, Drizzt>(context => context
    .WithInjectionParameter("rightHand", new Icingdeath()
    .WithInjectionParameter("leftHand", new Twinkle());
```