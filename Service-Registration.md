
## Standard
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

## Named
If you want to bind more implementations to a single service type then you can name your registration in the following way:
```c#
container.RegisterType<ICreature, Dwarf>("Bruenor");
container.RegisterType<ICreature, Drow>("Drizzt");

//resolution
var creature = container.Resolve<ICreature>("Bruenor");
```
> As the name is an `object` type it can be anything.

## Instance
In some cases, you may want to use already instantiated services as dependencies:
```c#
var elf = new Elf();
container.RegisterInstance<ICreature>(elf);
```
> The container will return with the prepared instance every time when an ICreature is being resolved.

## ReMap
Stashbox supports the remapping of already registered services:
```c#
container.RegisterType<IDwarf, Bruenor>();
container.ReMap<IDwarf, Pwent>();
```
## WireUp
Similar to the *Instance* registration except that with this type of registration the container will execute further operations (member injection, container extensions, etc.) on the registered instance.
```c#
var elf = new Elf();
container.WireUp<ICreature>(elf);
```
## BuildUp
Similar to the *WireUp* except that the given instance will not being registered into the container.
```c#
var elf = new Elf();
var builtElf = container.BuildUp<ICreature>(elf);
```
## Injection parameters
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
container.RegisterType<IDrow, Drizzt>(context => context.WithInjectionParameters(new InjectionParameter { Value = new Icingdeath(), Name = "rightHand" });
```
> The configuration above indicates that Stashbox will inject the pre-evaluated *Icingdeath* object as Drizzt's right-hand weapon and the other one will be resolved through the standard registration.

## Container factory
You can also register a service with a factory delegate which gets the container itself as an argument.
```c#
container.RegisterType<IDrow, Drizzt>(context => context.WithFactory(container => new Drizzt(container.Resolve<IWeapon>("Twinkle"), container.Resolve<IWeapon>("Icingdeath")));

container.Resolve<IDrow>(); //the container will use the given factory to instantiate Drizzt.
```

## Factory registration
You can register `Func<>` delegates as your service factories:
```c#
container.RegisterFunc<IDrow>(resolver => new Drizzt(resolver.Resolve<IWeapon>()));
```
Then when you can access the passed factory by requesting a `Func<>` delegate: 
```c#
var factory = container.Resolve<Func<IDrow>>();
var drizzt = factory();
```

### Custom parameters
You can also register factory delegates with custom parameters:
```c#
container.RegisterFunc<IWeapon, IWeapon, IDrow>((leftHand, rightHand, resolver) => new Drizzt(leftHand, rightHand));

//then request the factory
var factory = container.Resolve<Func<IWeapon, IWeapon, IDrow>>();
var drizzt = factory(new Icingdeath(), new Twinkle());
```

## Multiple registration
You can register a service collection with several options:
```c#
class Bruenor : IDwarf, ICreature { /*...*/ }
class Drizzt : IDrow, ICreature { /*...*/ }

container.RegisterTypes(new[] { new Drizzt(), new Bruenor() });
```
The example above will register the services mapped to their impemented interfaces, so the mapping will look like:
* ICreature -> Drizzt
* ICreature -> Bruenor
* IDrow -> Drizzt 
* IDwarf -> Bruenor

### Filters
You can specify which types you want to register:
#### Single type filter
```c#
container.RegisterTypesAs<IDrow>(new[] { new Drizzt(), new Bruenor() });
```
> In this case only `Drizzt` will be registered into the container.
#### Filter predicate
```c#
container.RegisterTypes<IDrow>(new[] { new Drizzt(), new Bruenor() }, type => type == typeof(Bruenor));
```
> In this case only `Bruenor` will be registered into the container.

### Configuration
You can specify a configurator lambda expression for the elements of the service collection:
```c#
container.RegisterTypes(new[] { new Drizzt(), new Bruenor() }, configurator: context => 
{
    if(context.ImplementationType == typeof(Drizzt))
        context.WithScopedLifetime();
});
```
> The example above will register `Drizzt` with scoped lifetime and leaves the other services with the default configuration.

### Register services to themselves
You have the option to map the services to themselves instead of their implemented interfaces:
```c#
container.RegisterTypesAsSelf(new[] { new Drizzt(), new Bruenor() });
```
In this case the mapping will look like:
* Drizzt -> Drizzt
* Bruenor -> Bruenor

## Assembly registration