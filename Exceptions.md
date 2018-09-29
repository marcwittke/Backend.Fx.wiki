Backend.Fx provides a `ClientException` that is intended - well - for the client. A `ClientException` strives to comply with the following design principles:

- provides one or more errors describing problem to the end user
- the error(s) does not contain technical details that might be irrelevant to the end user, or disclosing internal details to malicious clients
- the exception's message can contain technical details, since it is not provided to the end user
- when possible, contains localized errors

The specializations of `ClientException` were designed with HTTP 4xx error codes in mind:

Exception | HTTP Status Code | HTTP Status
---|---|---
`ClientException`|400|Bad Request
`ConflictedException`|409|Conflicted
`NotFoundException`|404|Not Found
`UnauthorizedException`|401|Unauthorized
`UnprocessableException`|422|Unprocessable Entity

Some convenience for validation is provided by Exception Builders:

```csharp
using (var builder = UnprocessableException.UseBuilder())
{
    builder.AddIf(!param.SomeReference.HasValue, new Error("SomeReferenceMissing", "Message for the end user"));
    builder.AddIf(param.Date < DateTime.Today, new Error("InThePast", "Message for the end user"));
}
```

If one or more errors have been added to the builder, `Dispose()` will throw the `UnprocessableException` containing the error(s).