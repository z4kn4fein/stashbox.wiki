Stasbox is using custom resolver implementations to activate special services. These Resolvers are holding the rules how different types should be instantiated like `IEnumerable`, `Func<>` or even a type which is completely unknown for the container.

## Pre-defined Resolvers
* `EnumerableResolver`: It can resolve every registered type of a service as a collection type.
* `LazyResolver`: It can resolve services wrapped by a `Lazy<>`.
* `FuncResolver`: It can resolve services wrapped into a `Func<>` delegate.
* `TupleResolver`: It can resolve services wrapped into a `Tuple<>`.
* `OptionalValueResolver`: It can resolve optional parameters as dependencies.
* `DefaultValueResolver`: It can resolve default values.
* `UnknownTypeResolver`: It can resolve services which are not registered into the container.
* `ParentContainerResolver`: It can resolve services which are only registered in one of the parent containers.

## User-defined Resolvers
You can also implement your own resolver to define custom rules how your services should be activated by the container.
```c#
class MagicalWeaponResolver : IResolver
{
    public Expression GetExpression(IResolutionStrategy resolutionStrategy,
                                    TypeInformation typeInfo, 
                                    ResolutionContext resolutionContext)
    {
        //Resolution expression generation
    }

    public bool CanUseForResolution(TypeInformation typeInfo, 
                                    ResolutionContext resolutionContext)
    {
	//Executes the predicate which determines that the resolver 
        //is able to activate the requested service or not.
        return Gauntlgrym.CanProduce(typeInfo);
    }
}
```
Then you can register your custom resolver like:
```c#
container.RegisterResolver(new MagicalWeaponResolver());
```

## Visiting order
Stashbox visits the resolvers in the following order to accomplish the current resolution request:

1. `EnumerableResolver`
2. `LazyResolver`
3. `FuncResolver`
4. `TupleResolver`
5. `OptionalValueResolver`
6. `DefaultValueResolver`
7. **Custom, user-defined resolvers**
8. `ParentContainerResolver`
9. `UnknownTypeResolver`