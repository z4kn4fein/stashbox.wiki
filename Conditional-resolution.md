You have to option to specify what conditions must be met in order for a service to be selected during the resolution.
## Parent type filter
```c#
class Wulfgar : IBarbarian
{
    [Dependency]
    public IWeapon Weapon { get; set; }
}

container.RegisterType<IWeapon, AegisFang>(context => context.WhenDependantIs<Wulfgar>());
```
> The constraint above indicates that Stashbox must choose the `AegisFang` implementation of the `IWeapon` interface when `Wulfgar` is being resolved.

## Attribute filter
If you set an attribute filter for your registration, Stashbox will inject it only, if the dependency is decorated with that attribute:
```c#
class NeutralGoodAttribute : Attribute { }
class ChaoticEvilAttribute : Attribute { }

class Drizzt : IDrow
{
    [Dependency, NeutralGood]
    public IPatron Patron { get; set; }
}

class Yvonnel : IDrow
{
    [Dependency, ChaoticEvil]
    public IPatron Patron { get; set; }
}

container.RegisterType<IPatron, Mielikki>(context => context.WhenHas<NeutralGood>());
container.RegisterType<IPatron, Lolth>(context => context.WhenHas<ChaoticEvil>());
```
## Custom user-defined filter
You can specify custom filters with the `When(...)` configuration expression e.g.:
```c#
class Drizzt : IDrow
{
	public IPatron Patron { get; set; }
}

class Yvonnel : IDrow
{
	public IPatron Patron { get; set; }
}

container.RegisterType<IPatron, Mielikki>(context => context.When(t => t.ParentType.Equals(typeof(Drizzt))));
container.RegisterType<IPatron, Lolth>(context => context.When(t => t.ParentType.Equals(typeof(Yvonnel))));
```