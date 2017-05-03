When you are creating a new instance of Stashbox you can use an action delegate to customize it's configuration e.g.:
```c#
var container = new Stashbox(config => config
	.WithCircularDependencyTracking()
	.WithCircularDependencyWithLazy()
	.WithConstructorSelectionRule(Rules.ConstructorSelection.PreferLeastParameters)
	//etc...);
```

The reconfiguration of the container also supported by calling the `container.Configure(...)` method.

### Options available
 - **WithDisposableTransientTracking()** - Enables the tracking of disposable transient objects.
 - **WithParentContainerResolution()** - Enables the resolution through the parent container.
 - **WithCircularDependencyTracking()** - Enables the circular dependency tracking.
 - **WithCircularDependencyWithLazy()** - Allows circular dependencies through `Lazy<>` objects.
 - **WithOptionalAndDefaultValueInjection()** - Enables the optional and default value injection.
 - **WithUnknownTypeResolution()** -  Enables the unknown type resolution.
 - **WithMemberInjectionWithoutAnnotation(...)** - Enables the member injection without annotation.
     - *PropertiesWithPublicSetter* - With this flag the container will perform auto injection on properties which has a public setter.
     - *PropertiesWithLimitedAccess* - With this flag the container will perform auto injection on properties which has a non public setter as well.
     - *PrivateFields* - With this flag the container will perform auto injection on private fields too.
 - **WithConstructorSelectionRule(...)** - Sets the constructor selection rule.
     - *PreferMostParameters* - Prefers the constructor which has the longest parameter list.
     - *PreferLessParameters* - Prefers the constructor which has the shortest parameter list.