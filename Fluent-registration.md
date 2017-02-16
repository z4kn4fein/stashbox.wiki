As you may noticed from the several parts of the examples, there is a fluent way for configuring a service registration. The fluent API starts with the `PrepareType()` method and allows the following operations:
```c#
container.PrepareType<..., ...>()
.WithName(...)
.WithLifetime(...)
.WhenHas<...>()
.WhenHas<...>()
.WhenDependantIs<...>()
.WhenDependantIs<...>()
.When(...)
.When(...)
.WithInjectionParameters(...)
.WithFactory(...)
.Instance(...)
.Register()
.ReMap();
```
You always have to finish the fluent configuration with the `Register()` or the `ReMap()` method. 

This is neccessary because when registrations and resolutions are executed concurrently, a registration could easily get an inconsistent state if it's being registered into the container too early. 

To avoid this only the `Register()` or `ReMap()` call will finalize the actual configuration and registers it into the container.