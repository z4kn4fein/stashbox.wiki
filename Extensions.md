If you'd like to extend the functionality of Stashbox by your own custom logic you can create an extension for it.
## RegistrationExtension
With this type of extension you can inject your custom operations into the service registration flow.
To create a `RegistrationExtension` you should implement the `IRegistrationExtension` interface:
```c#
public class ContainerExtension : IRegistrationExtension
{
    public void Initialize(IContainerContext containerContext)
    {
        //will be called when the extension is being registered into Stashbox.
    }
	
    void OnRegistration(IContainerContext containerContext, IServiceRegistration serviceRegistration)
    {
        //will be called when a service is being registered into Stashbox.
    }
	
    public void CleanUp()
    {
        //will be called when Stashbox is going to be disposed.
    }
	
    public IContainerExtension CreateCopy()
    {
        //will be called when a child container is being created from the container which holds the extension.
    }
}
```
## PostBuildExtension
With this type of extension you can write custom operations to extend an object produced by the container.
To create a `PostBuildExtension` you should implement the `IPostBuildExtension` interface:
```c#
public class ContainerExtension : IPostBuildExtension
{
    public void Initialize(IContainerContext containerContext)
    {
        //will be called when the extension is being registered into Stashbox.
    }
	
    object PostBuild(object instance, IContainerContext containerContext, ResolutionInfo resolutionInfo,
            IServiceRegistration serviceRegistration, Type requestedType);
    {
        //will be called when a service is constructed by the container.
    }
	
    public void CleanUp()
    {
        //will be called when Stashbox is going to be disposed.
    }
	
    public IContainerExtension CreateCopy()
    {
        //will be called when a child container is being created from the container which holds the extension.
    }
}
```
## Extension registration
```c#
container.RegisterExtension(new ContainerExtension());
```
> For a complete example you can check the [decorator extension](https://github.com/z4kn4fein/stashbox-decoratorextension) or the [auto configuration extension](https://github.com/z4kn4fein/stashbox-configuration-extension) for Stashbox.