You have the option to specify what conditions a service must satisfy to become selected during resolution.
## Parent type filter
```c#
class Wulfgar : IBarbarian
{
    public Wulfgar(IWeapon weapon)
    { }
}

container.Register<IWeapon, AegisFang>(context => context.WhenDependantIs<Wulfgar>());
```
> The constraint above indicates that Stashbox must choose `AegisFang` when `Wulfgar` is being resolved.

## Attribute filter
If you set an attribute filter for your registration, Stashbox will use it only, when a dependency is decorated with the given attribute:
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

container.Register<IPatron, Mielikki>(context => context.WhenHas<NeutralGoodAttribute>())
         .Register<IPatron, Lolth>(context => context.WhenHas<ChaoticEvilAttribute>());
```
## Custom user-defined filter
You can specify custom filters with the `When(TypeInformation)` configuration expression e.g.:
```c#
class Drizzt : IDrow
{
    public IPatron Patron { get; set; }
}

class Yvonnel : IDrow
{
    public IPatron Patron { get; set; }
}

container.Register<IPatron, Mielikki>(context => context
    .When(t => t.ParentType.Equals(typeof(Drizzt))))

container.Register<IPatron, Lolth>(context => context
    .When(t => t.ParentType.Equals(typeof(Yvonnel))));
```