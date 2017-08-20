If you want to specify in which cases you want to inject some special dependencies, you can use the conditional resolution feature of Stashbox.
## Parent type filter
```c#
class Wulfgar : IBarbarian
{
    [Dependency]
    public IWeapon Weapon { get; set; }
}

container.RegisterType<IWeapon, AegisFang>(context => context.WhenDependantIs<Wulfgar>());
```
> The constraint above indicates that Stashbox will choose the `AegisFang` implementation of the `IWeapon` interface when `Wulfgar` is being resolved.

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
You can specify custom filters yourself if you decorate your registration with `When(...)` calls e.g.:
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