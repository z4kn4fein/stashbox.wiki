Stashbox supports the creation of child containers which you can use for separating scopes for your services. 

If you creates a new child container it will remain in a child-parent relationship with the original one, which means when you want to resolve something which is not available in the child, it will try to resolve it through it's parent.
##Using a child container
```c#
class Drizzt : IDrow
{
	[Dependency("Icingdeath")]
	public IWeapon RightHand { get; set; }
	
	[Dependency("Twinkle")]
	public IWeapon LeftHand { get; set; }
}

container.RegisterType<IWeapon, Twinkle>("Twinkle");

var child = container.CreateChildContainer();
child.RegisterType<IWeapon, Icingdeath>("Icingdeath");
child.RegisterType<IDrow, Drizzt>();

var drizzt = child.Resolve<IDrow>();
```
> In the example above, `Twinkle` will be injected by the parent container, but if you registers a new service with the name Twinkle into the child, the child's one will be used.

The extensions and the resolvers are being copied to the child from the parent during child creation.