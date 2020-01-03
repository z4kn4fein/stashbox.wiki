When you are creating a new instance of Stashbox you can use an action delegate to customize it e.g.:
```c#
var container = new StashboxContainer(config => config
	.WithCircularDependencyTracking()
	.WithCircularDependencyWithLazy()
	.WithConstructorSelectionRule(Rules.ConstructorSelection.PreferLeastParameters)
	//etc...
);
```

The **re-configuration** of the container also supported by calling the `container.Configure(...)` method.

### Options available
 - **WithDisposableTransientTracking()** - Enables the tracking of disposable transient objects.
 - **WithCircularDependencyTracking(runtimeTrackingEnabled)** - Enables the circular dependency tracking.
   > By default the container checks for circular dependencies when it builds the expression graph, but this could not prevent stack overflows when factory delegates passed by the user are containing circular dependencies. If you pass a `true` for the `runtimeTrackingEnabled` parameter the container will generate checking nodes into the expression graph which allows the tracking of circular dependencies in user-defined factory delegates.
 - **WithUniqueRegistrationIdentifiers()** - Enables the unique registration identifier generation, it allows multiple services registered with the same implementation types without naming.
 - **WithCircularDependencyWithLazy()** - Allows circular dependencies through `Lazy<>` objects.
 - **WithOptionalAndDefaultValueInjection()** - Enables the optional and default value injection.
 - **WithUnknownTypeResolution(configurator)** -  When the container finds an unknown but a resolvable type (not an interface, abstract or sealed class), it'll try to register that type and then resolve it. You can also use a configurator delegate to control how the unknown type registrations should behave e.g: `config.WithUnknownTypeResolution(context => context.AsImplementedTypes())`
 - **WithMemberInjectionWithoutAnnotation(rule, filter)** - Enables the auto member injection without attributes.
     - *PropertiesWithPublicSetter* - With this flag the container will perform auto-injection on properties with public setters.
     - *PropertiesWithLimitedAccess* - With this flag the container will perform auto-injection on properties even when they don't have a public setter.
     - *PrivateFields* - With this flag the container will perform auto-injection on private fields too.

     Member selection filter: `config.WithMemberInjectionWithoutAnnotation(filter: member => member.Type != typeof(IDrow))`
 - **WithConstructorSelectionRule(selectionRule)** - Sets the constructor selection rule.
     - *PreferMostParameters* - Prefers the constructor which has the longest parameter list.
     - *PreferLeastParameters* - Prefers the constructor which has the shortest parameter list.
- **TreatParameterAndMemberNameAsDependencyName()** - Enables conventional resolution, which means the container treats the constructor/method parameter or member names as dependency names used by named resolution.
- **WithNamedDependencyResolutionForUnNamedRequests()** - Enables the resolution of a named registration when a request ha been made without dependency name but with the same type.
- **WithMicrosoftExpressionCompiler()** - Forces the usage of Microsoft expression compiler to compile expression trees. This can be useful on platforms where the IL generator modules are not available, therefore the expression compiler in Stashbox couldn't work.
- **WithDefaultLifetime(lifetime)** - Sets the default lifetime, used when a service doesn't have a configured one. 
    > Usage example: `new StashboxContainer(c => c.WithDefaultLifetime(new ScopedLifetime()))`.