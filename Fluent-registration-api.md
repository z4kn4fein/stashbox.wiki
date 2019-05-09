The fluent API allows the following operations:
- **WithName** - Sets the name of the registration. 
  ```c#
  container.Register<IDrow, Drizzt>(config => config.WithName("Drizzt"));
  ```
  > Allows to resolve a service by it's name like: `container.Resolve<Drow>("Drizzt")`

- **WithLifetime** - Sets a custom lifetime for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(config => config.WithLifetime(new DrowLifeTime()));
  ```

- **WithSingletonLifetime** - Sets a singleton lifetime for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(config => config.WithSingletonLifetime());
  ```

- **WithScopedLifetime** - Sets a scoped lifetime for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(config => config.WithScopedLifetime());
  ```

- **WhenHas** - Sets an attribute condition for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(config => config.WhenHas<NeutralGoodAttribute>());
  ```

- **WhenDependantIs** - Sets a parent target condition for the registration.
  ```c#
  container.Register<IWeapon, Twinkle>(config => config.WhenDependantIs<Drizzt>());
  ```

- **When** - sets a custom user-defined condition for the registration.  
  ```c#
  container.Register<IWeapon, Twinkle>(config => config.When(typeInfo => typeInfo.ParentType == typeof(Drizzt)));
  ```

- **WithInjectionParameters** - Sets injection parameters for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(context => 
    context.WithInjectionParameters(new InjectionParameter { Value = new Icingdeath(), Name = "rightHand" });
  ```

- **WithInjectionParameters** - Sets an injection parameter for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(context => context.WithInjectionParameter(rightHand, new Icingdeath());
  ```

- **WithFactory** - Sets a delegate factory for the registration.
  ```c#
  container.Register<IDrow>(context => context.WithFactory(resolver => new Drizzt(resolver.Resolve<IWeapon>()));
  ```

- **WithInstance** - Sets an existing instance for the registration.
  ```c#
  container.Register<IDrow>(context => context.WithInstance(new Drizzt()));
  ```
  > By passing true for the `wireUp` the container will perform member and method injection on the registered instance.
    `context.WithInstance(new Drizzt(), wireUp: true)`

- **WithAutoMemberInjection** - Enables the auto member injection and sets the rule for it.
  ```c#
  container.Register<IDrow, Drizzt>(context => context.WithAutoMemberInjection());
  ```
  Custom auto member injection rules:
  - *PropertiesWithPublicSetter* - With this flag the container will perform auto injection on properties which has a public setter.
    ```c#
    context.WithAutoMemberInjection(Rules.AutoMemberInjectionRules.PropertiesWithPublicSetter)
    ```
  - *PropertiesWithLimitedAccess* - With this flag the container will perform auto injection on properties which has a non public setter as well.
    ```c#
    context.WithAutoMemberInjection(Rules.AutoMemberInjectionRules.PropertiesWithLimitedAccess)
    ```
  - *PrivateFields* - With this flag the container will perform auto injection on private fields too.
    ```c#
    context.WithAutoMemberInjection(Rules.AutoMemberInjectionRules.PrivateFields)
    ```
  Member selection filter:
    ```c#
    container.Register<IDrow, Drizzt>(context => context.WithAutoMemberInjection(filter: member => member.Type != typeof(IDrow)));
    ```
    > With the filter above, the container will exclude all the class members with the type `IDrow` from auto injection.
    

- **WithConstructorSelectionRule** - Sets the constructor selection rule for the registration.
  ```c#
  container.Register<IDrow, Drizzt>(context => context.WithConstructorSelectionRule());
  ```
  Custom constructor selection rules:
  - *PreferMostParameters* - Prefers the constructor which has the longest parameter list.
    ```c#
    context.WithConstructorSelectionRule(Rules.ConstructorSelection.PreferMostParameters)
    ```
  - *PreferLeastParameters* - Prefers the constructor which has the shortest parameter list.
    ```c#
    context.WithConstructorSelectionRule(Rules.ConstructorSelection.PreferLeastParameters)
    ```
  - *Custom*
    ```c#
    context.WithConstructorSelectionRule(constructors => { /* custom constructor sorting logic */ })
    ```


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