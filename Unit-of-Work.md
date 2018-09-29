From [Patterns of Enterprise Architecture](https://martinfowler.com/eaaCatalog/unitOfWork.html)

> Maintains a list of objects affected by a business transaction and coordinates the writing out of changes and the resolution of concurrency problems.

The basic interface `IUnitOfWork` omits the `registerXxxx()` methods, since in most cases a suited O/R Mapper like Entity Framework does the job. Therefore the unit of work in Backend.Fx concentrates in the "business transaction" aspect and also tracks the acting user.

```csharp
public interface IUnitOfWork : IDisposable
{
    void Begin();
    void Complete();
    ICurrentTHolder<IIdentity> IdentityHolder { get; }
}
```

An additional `IReadonlyUnitOfWork` that should be rolled back in all cases might boost performance by disabling change tracking in such cases. For instance, the REST design principles advise for "Safe methods" (`GET`, `HEAD`, `OPTIONS`) that could result in readonly unit of works.

`ICanFlush` allows explicitly flushing the tracked state to the database. Might be usefule, when no 2nd level cache is in place, or performance is affected by lots of tracked objects.
