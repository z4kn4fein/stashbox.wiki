As you may noticed from the several parts of the examples, there is a fluent way for configuring a service registration. The fluent API allows the following operations:
- **WithName** - sets the name of the registration.
- **WithLifetime** - sets a custom lifetime for the registration.
- **WithSingletonLifetime** - sets a singleton lifetime for the registration.
- **WithScopedLifetime** - sets a scoped lifetime for the registration.
- **WhenHas** - sets an attribute condition for the registration.
- **WhenDependantIs** - sets a dependant target condition for the registration.
- **When** - sets a usual condition for the registration.
- **WithInjectionParameters** - sets injection parameters for the registration.
- **WithFactory** - sets a delegate factory for the registration.
- **WithInstance** - sets an existing instance for the registration.
- **WithAutoMemberInjection** - enables auto member injection and sets the rule for it.
- **WithConstructorSelectionRule** - sets the constructor selection rule for the registration.
- **WithConstructorByArgumentTypes** - selects a constructor for resolution by it's argument types.
- **WithConstructorByArguments** - selects a constructor for resolution by it's arguments, those arguments will be used to invoke the selected constructor.
- **WithoutDisposalTracking** - force disables the disposal tracking on the registration.
- **WithFinalizer** - sets a custom cleanup delegate which will be invoked when the scope holding the instance is being disposed.
- **ReplaceExisting** - tells the container that it should replace an existing registration with the current one if there is any.
- **AsImplementedTypes** - the service will be mapped to all of it's implemented interfaces and base types.

### Example:
```c#
container.RegisterType<Drizzt>(context => context
.WithConstructorByArgumentTypes(typeof(Twinkle), typeof(Icingdeath))
.WithName("Drizzt")
.WithoutDisposalTracking()
.WhenHas<InfravisionNeeded>()
.WithLifetime(new DrowLifetime())
.AsImplementedTypes());
```