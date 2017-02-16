Stashbox supports the creation of child scopes which you can use for separating scopes for your services. 

If you creates a new child scope it will remain in a child-parent relationship with the original one, which means when you want to resolve something which is not available in the child, it will try to resolve it through it's parent.

If you register a service with scoped lifetime then the whole registration will copied into the child with a clean state. It means the scoped registrations will produce singleton instances between scopes, so every new scope will create a new singleton service and will use it during the whole lifetime of the scope. 

The child scope will be destroyed when it's `Dispose()` method called. 
##Using a child scope
```c#
class Drizzt : IDrow
{
	[Dependency("Icingdeath")]
	public IWeapon RightHand { get; set; }
	
	[Dependency("Twinkle")]
	public IWeapon LeftHand { get; set; }
}

container.RegisterScoped<IWeapon, Twinkle>("Twinkle");
container.RegisterSingleton<IWeapon, Icingdeath>("Icingdeath");

var twinkle = container.Resolve<IWeapon>("Twinkle"); // Creates the singleton instance in the root scope
var twinkle = container.Resolve<IWeapon>("Icingdeath"); // Creates the singleton instance in the root scope

using(var scope = container.BeginScope())
{
	scope.RegisterType<IDrow, Drizzt>();

	var drizzt = scope.Resolve<IDrow>(); // A new 'Twinkle' instance will be injected into Drizzt's left hand,
										 // cause it was registered as a scoped service, it will remain the same
										 // during the lifetime of the child scope.

										 // 'Icingdeath' will remain the same from the root scope, 
										 // cause it was registered as a singleton 
}
```
> In the example above, `Twinkle` will be injected by the parent container, but if you registers a new service with the name Twinkle into the child, the child's one will be used.

All the extensions and resolvers are being copied to the child from the parent during child creation.