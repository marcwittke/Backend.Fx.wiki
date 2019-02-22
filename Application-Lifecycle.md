## Assumptions
You have a custom application class, that derives either from `BackendFxApplication` or more specifically from `BackendFxDbApplication`. The latter implies, that there is a kind of database managed by the application itself.

## Application Creation
First of all, you have to create an instance of your custom application class. There are some dependencies, that are considered as application wide singletons by design:

1. a `ICompositionRoot`: The starting point for the application to create an injected object graph. You can read more about it in [Marc Seemans excellent article](http://blog.ploeh.dk/2011/07/28/CompositionRoot/). In the package `Backend.Fx.SimpleInjectorDependencyInjection` you will find a useful `SimpleInjectorCompositionRoot`. However, you are free to bring your own dependency injection framework.

2. a `IScopeManager`: Also very related to dependency injection, the instance that takes care of opening and closing scopes, that define the lifetime of injected object graphs. The already mentioned `SimpleInjectorCompositionRoot` implements this interface, too.

3. a `ITenantManager`: The tenant manager is used to run data generators on every application start, and also allows tenant creation and initialization.

4. a `IDatabaseBootstrapper` (applies to `BackendFxDbApplication` only): as the name says, the responability of this instance is to create and/or migrate the owned database on application start.

> Don't use the composition root in your `ITenantManager` or `IDatabaseBootstrapper`. Follow the principle "separate use from construction", well imaginated as "You don't build and use a hotel at the same time".