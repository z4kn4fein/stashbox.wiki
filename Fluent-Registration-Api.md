The fluent API allows the following operations:
- **WithName** - sets the name of the registration.
- **WithLifetime** - sets a custom lifetime for the registration.
- **WithSingletonLifetime** - sets a singleton lifetime for the registration.
- **WithScopedLifetime** - sets a scoped lifetime for the registration.
- **WhenHas** - sets an attribute condition for the registration.
- **WhenDependantIs** - sets a dependant target condition for the registration.
- **When** - sets a custom user-defined condition for the registration.
- **WithInjectionParameters** - sets injection parameters for the registration.
- **WithFactory** - sets a delegate factory for the registration.
- **WithInstance** - sets an existing instance for the registration.
- **WithAutoMemberInjection** - enables the auto member injection and sets the rule for it.
- **WithConstructorSelectionRule** - sets the constructor selection rule for the registration.
- **WithConstructorByArgumentTypes** - selects a constructor by its argument types, which will be used during the resolution.
- **WithConstructorByArguments** - selects a constructor by its arguments for resolution, those arguments will be used to invoke the selected constructor.
- **WithoutDisposalTracking** - force disables the disposal tracking on the registration.
- **WithFinalizer** - sets a custom cleanup delegate which will be invoked when the scope holding the instance is being disposed.
- **WithInitializer** - sets a custom initializer delegate which will be invoked when the given service is being resolved.
- **InjectMember** - marks a member (property / field) as a dependency, which should be filled by the container.
- **ReplaceExisting** - tells the container that it should replace an existing registration if there is any with the given one.
- **AsImplementedTypes** - the service will be mapped to all of its implemented interfaces and base types.
- **AsServiceAlso** - binds the currently configured registration to an additional service type.
- **InNamedScope** - sets a scope name condition for the registration, it will be used only when a scope with the same name requests it.
- **DefinesScope** - this registration would be used as a logical scope for its dependencies, the dependencies registered with the `InNamedScope` setting with the same name will be preferred during the resolution.
- **WithPerResolutionRequestLifetime** - sets the lifetime to `ResolutionRequestLifetime`. The container will inject this registration in a singleton per resolution request manner.

### Example:
```c#
container.Register<Drizzt>(context => context
.WithConstructorByArgumentTypes(typeof(Twinkle), typeof(Icingdeath))
.WithName("Drizzt")
.WithoutDisposalTracking()
.WhenHas<InfravisionNeeded>()
.WithLifetime(new DrowLifetime())
.AsImplementedTypes());
```