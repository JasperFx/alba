---
description: Upgrade an Alba 8 test suite to Alba 9. Covers the .NET 10 requirement, asynchronous bootstrapping with the awaitable AlbaHostBuilder, the new BeforeEachAsync signature, the 2xx default status code check, and what's new in 9.0.
---

# Migrating from Alba 8 to Alba 9

If you've got a test suite running on Alba 8 and you're moving it up to Alba 9, this page is the list of what changed
underneath you and what to do about each change. Alba 9 is the biggest Alba release in years. <!-- Jeremy to review -->
Bootstrapping was reworked around an awaitable builder, everything Alba does around a request is now properly
asynchronous, and there's a whole lot of new functionality on top, starting with
[host pooling for parallel tests](#what-s-new-in-9-0).

The good news is that most of the breaking changes only bite if you were using synchronous bootstrapping, wrote your own
Alba extension, or reached into some of the less traveled corners of the API. A test suite that already bootstraps
with `await AlbaHost.For<Program>(...)` from an asynchronous fixture should compile with very few changes. <!-- Jeremy to review -->

::: tip
Alba 9 only supports .NET 10 and later. If the application you're testing has to stay on .NET 8 or .NET 9 for now,
stay on Alba 8 until that application moves.
:::

## At a glance

| Change | What you have to do |
|---|---|
| [.NET 10 is required](#net-10-is-required) | Move the test project and the application to `net10.0` or `net11.0` |
| [Synchronous bootstrapping is gone](#bootstrapping-is-asynchronous-only) | Replace `new AlbaHost(...)`, `StartAlba()` and `AlbaHost.For(Action<IWebHostBuilder>)` with the awaited versions, and start the host from an asynchronous fixture |
| [Bootstrapping returns an `AlbaHostBuilder`](#bootstrapping-returns-an-awaitable-albahostbuilder) | Nothing when you `await` it. Call `StartAsync()` where you need a `Task<IAlbaHost>` |
| [`ConfigurationOverride` is removed](#configurationoverride-is-removed) | Chain `WithConfiguration(...)` onto the builder |
| [`AlbaHost.For<T>` on .NET 11 needs a `WebApplicationBuilder` application](#startup-cs-applications-on-net-11) | Bootstrap `Startup.cs`-style applications through their `IHostBuilder` |
| [`BeforeEachAsync` takes the `Scenario`](#beforeeachasync-takes-the-scenario) | Change the lambda to work on the `Scenario` instead of the `HttpContext` |
| [Any 2xx status code passes by default](#any-2xx-status-code-passes-by-default) | Add `StatusCodeShouldBeOk()` where a test really means "exactly 200" |
| [Exceptions moved to `Alba.Exceptions`](#exceptions-moved-to-alba-exceptions) | Add `using Alba.Exceptions;` |
| [`IAlbaExtension.Configure` takes an `IAlbaHostBuilder`](#custom-extensions-configure-against-ialbahostbuilder) | Rewrite `Configure` in your own extensions |
| [`IJsonStrategy.Write` is now `WriteAsync`](#ijsonstrategy-write-is-now-writeasync) | Only custom `IJsonStrategy` implementations change |
| [`IdentityModel` became `Duende.IdentityModel`](#identitymodel-became-duende-identitymodel) | Change the `using` in code that touches the OpenID Connect token types |
| [`AllowSynchronousIO` is no longer forced on](#allowsynchronousio-is-no-longer-forced-on) | Opt back in if your application does synchronous I/O on the request or response |
| [`HttpResponse.Write` is removed](#httpresponse-write-is-removed) | Use ASP.NET Core's `WriteAsync` |
| [`Dispose()` does a full shutdown](#dispose-does-a-full-awaited-shutdown) | Nothing, but prefer `await using` |
| [The application starts without the test's async context](#the-application-starts-without-the-test-s-async-context) | Read `AsyncLocal<T>` values before you start the host |
| [`ReadAsXml` only returns null for invalid XML](#readasxml-only-returns-null-for-invalid-xml) | Check any test that depended on the old "Error" matching |

## .NET 10 is required

Alba 9 targets `net10.0` and `net11.0`. Support for .NET 8 and .NET 9 was dropped, so both your test project and the
application under test have to be on .NET 10 or later.

```xml
<!-- Alba 8 -->
<TargetFramework>net8.0</TargetFramework>
<PackageReference Include="Alba" Version="8.5.3" />

<!-- Alba 9 -->
<TargetFramework>net10.0</TargetFramework>
<PackageReference Include="Alba" Version="9.0.0" />
```

::: tip
Alba 8.5.3 already targets .NET 10, so you can move the application and its tests to .NET 10 first and take the
Alba 9 upgrade as its own step afterward. <!-- Jeremy to review -->
:::

## Bootstrapping is asynchronous only

Alba 8 still carried a handful of ways to start a host synchronously. Those all blocked a thread while your application
started, and they're gone in Alba 9:

- the `new AlbaHost(IHostBuilder)` constructor
- the `StartAlba()` extension method on `IHostBuilder`
- the `AlbaHost.For(Action<IWebHostBuilder>)` overload

The first two have direct asynchronous replacements that already existed in Alba 8:

```cs
// Alba 8
var host = new AlbaHost(hostBuilder);
// or
var host = hostBuilder.StartAlba();

// Alba 9
await using var host = await AlbaHost.For(hostBuilder);
// or
await using var host = await hostBuilder.StartAlbaAsync();
```

`AlbaHost.For(Action<IWebHostBuilder>)` quietly created a `Host.CreateDefaultBuilder()` host for you and had no way
to accept Alba extensions. Build that host builder yourself instead:

```cs
// Alba 8
var host = AlbaHost.For(web => web.UseStartup<Startup>());

// Alba 9
await using var host = await AlbaHost.For(Host.CreateDefaultBuilder()
    .ConfigureWebHostDefaults(web => web.UseStartup<Startup>()));
```

Where this usually hurts is a test fixture that started the host in a constructor or a field initializer: <!-- Jeremy to review -->

```cs
// Alba 8
public class WebAppFixture : IDisposable
{
    public IAlbaHost AlbaHost { get; } = Program
        .CreateHostBuilder(Array.Empty<string>())
        .StartAlba();

    public void Dispose() => AlbaHost.Dispose();
}
```

Move that work into your test framework's asynchronous initialization. Here's the xUnit version with `IAsyncLifetime`:

<!-- snippet: sample_xUnit_Fixture_net6 -->
<a id='snippet-sample_xUnit_Fixture_net6'></a>
```cs
public class WebAppFixture : IAsyncLifetime
{
    public IAlbaHost AlbaHost = null!;

    public async ValueTask InitializeAsync()
    {
        AlbaHost = await Alba.AlbaHost.For<WebApp.Program>(builder =>
            {
                // ASP.NET Core host setup such as service registrations
            })
            // Alba specific setup such as configuration overrides and extensions
            .WithConfiguration("Alba:Fixture", "xUnit");
    }

    public async ValueTask DisposeAsync()
    {
        await AlbaHost.DisposeAsync();
    }
}
```
<sup><a href='https://github.com/JasperFx/alba/blob/master/src/Alba.Testing/Samples/ContractTestWithAlba.cs#L6-L27' title='Snippet source file'>snippet source</a> | <a href='#snippet-sample_xUnit_Fixture_net6' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

See the guides for [xUnit](xunit.md), [NUnit](nunit.md) and [TUnit](tunit.md) for the fixture shape in each framework.

## Bootstrapping returns an awaitable AlbaHostBuilder

`AlbaHost.For(...)`, `AlbaHost.For<T>(...)` and the `StartAlbaAsync()` extension methods now return an
`AlbaHostBuilder` instead of a `Task<IAlbaHost>`. The builder is awaitable, so every `await AlbaHost.For<Program>(...)`
you already have keeps working with no changes. What you get in return is a place to chain configuration values and
extensions before the application starts:

<!-- snippet: sample_fluent_configuration -->
<a id='snippet-sample_fluent_configuration'></a>
```cs
await using var host = await AlbaHost.For<WebAppSecuredWithJwt.Program>(x =>
    {
        // Service registrations and other ASP.NET Core host
        // customization belong in this action
        x.ConfigureServices(services =>
        {
            // services.AddSingleton<IExternalService, StubbedExternalService>();
        });
    })
    // Override configuration values. These are visible to the
    // application's own startup code
    .WithConfiguration("ConnectionStrings:Postgres", "MyOverriddenValue")
    // Apply Alba extensions
    .WithExtension(new AuthenticationStub().WithName("jeremy"));
```
<sup><a href='https://github.com/JasperFx/alba/blob/master/src/Alba.Testing/Samples/Extensions.cs#L11-L28' title='Snippet source file'>snippet source</a> | <a href='#snippet-sample_fluent_configuration' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

There are two places where the new return type does break existing code. Anything that holds onto the result as a
`Task<IAlbaHost>`, or passes it where a `Func<Task>` is expected, has to start the builder explicitly:

```cs
// Alba 8
Task<IAlbaHost> starting = AlbaHost.For<Program>();
await Should.ThrowAsync<Exception>(() => AlbaHost.For<Program>(badExtension));

// Alba 9
Task<IAlbaHost> starting = AlbaHost.For<Program>().StartAsync();
await Should.ThrowAsync<Exception>(async () => await AlbaHost.For<Program>(badExtension));
```

::: warning
In Alba 8 the application started as soon as you called `AlbaHost.For(...)`. In Alba 9 it starts when the builder is
awaited or when you call `StartAsync()`, so a builder that is never awaited never starts anything. Every `await` of the
same builder returns the same running host, and the builder throws an `InvalidOperationException` if you try to
configure it after it has started.
:::

## ConfigurationOverride is removed

The `ConfigurationOverride` extension existed only to push configuration values into the application. That job moved
onto the builder:

```cs
// Alba 8
var host = await AlbaHost.For<Program>(ConfigurationOverride.Create(values));

// Alba 9
var host = await AlbaHost.For<Program>().WithConfiguration(values);
// or one value at a time
var host = await AlbaHost.For<Program>().WithConfiguration("ConnectionStrings:Postgres", "value");
```

Values set with `WithConfiguration(...)` take precedence over the application's own configuration files. See
[Configuring the Host Fluently](gettingstarted.md#configuring-the-host-fluently) for the details, including what's
different between .NET 10 and .NET 11.

## Startup.cs applications on .NET 11

This one only matters if your test project targets `net11.0` **and** the application is an older `Startup.cs`-style
application that isn't built with `WebApplicationBuilder`.

The `net11.0` build of Alba uses a new hook in `WebApplicationFactory` to apply your configuration before the
application's own startup code runs, and `WebApplicationFactory` only supports that hook for `WebApplicationBuilder`
applications. On .NET 11, bootstrapping a `Startup.cs`-style application through `AlbaHost.For<T>` fails with an
`InvalidOperationException` from `WebApplicationFactory`. Go through the application's `IHostBuilder` instead, which
works on every target:

```cs
// Alba 8, or Alba 9 on .NET 10
await using var host = await AlbaHost.For<Startup>();

// Alba 9 on .NET 11
await using var host = await Program
    .CreateHostBuilder(Array.Empty<string>())
    .StartAlbaAsync();
```

The `net10.0` build of Alba 9 still supports both hosting models through `AlbaHost.For<T>`. There's more on this in
[Alternative Bootstrapping Methods](bootstrapping.md).

## BeforeEachAsync takes the Scenario

`IAlbaHost.BeforeEachAsync` changed from `Func<HttpContext, Task>` to `Func<Scenario, Task>`. In Alba 8 the hook was
handed the `HttpContext` and was run by blocking a thread inside the test server. In Alba 9 it is awaited *before* the
HTTP request is even created, so there's no `HttpContext` yet to hand you.

If your hook touched the `HttpContext`, do the asynchronous work first and then apply the result to the outgoing request
through the `Scenario`:

```cs
// Alba 8
host.BeforeEachAsync(async context =>
{
    var token = await FetchTokenAsync();
    context.SetBearerToken(token);
});

// Alba 9
host.BeforeEachAsync(async scenario =>
{
    var token = await FetchTokenAsync();
    scenario.WithBearerToken(token);
});
```

The `Scenario` helpers like `WithBearerToken(...)` and `WithRequestHeader(...)` cover the common cases. For anything
else, register a callback against the `HttpContext` with `ConfigureHttpContext(...)`:

```cs
host.BeforeEachAsync(async scenario =>
{
    var tenant = await LookUpTenantAsync();
    scenario.ConfigureHttpContext(context => context.Request.Headers["x-tenant"] = tenant);
});
```

The synchronous `BeforeEach(Action<HttpContext>)`, `AfterEach` and `AfterEachAsync` signatures did not change.

::: warning
The ordering changed too. In Alba 8, `BeforeEach` and `BeforeEachAsync` actions ran interleaved in the order you
registered them. In Alba 9 every `BeforeEachAsync` action runs first, then every `BeforeEach` action, each group in
registration order. If a synchronous action depended on running ahead of an asynchronous one, that no longer holds.
:::

See [Before and After Actions](../scenarios/setup.md) for the current behavior.

## Any 2xx status code passes by default

In Alba 8, a scenario that didn't say anything about the status code required exactly `200 OK`. That made every
endpoint returning `201 Created` or `204 No Content` fail until you added a `StatusCodeShouldBe(...)` call. In Alba 9
a scenario with no status code expectation passes for any status code from 200 through 299.

A scenario that passed in Alba 8 still passes in Alba 9, but your tests did get a little more forgiving. If a
test really means "exactly 200", say so:

```cs
// Alba 8: implicitly required exactly 200
await host.Scenario(x =>
{
    x.Get.Url("/");
});

// Alba 9: any 2xx passes, so ask for 200 when that's what you mean
await host.Scenario(x =>
{
    x.Get.Url("/");
    x.StatusCodeShouldBeOk();
});
```

A few related details:

- The default failure message is now "Expected a status code between 200 and 299, but was ...". Tests that assert on
  the old message text need to be updated.
- `StatusCodeShouldBeSuccess()` moved from an extension method to an instance method on `Scenario`, and it now puts the
  default 2xx expectation back after a `StatusCodeShouldBe(...)` or `IgnoreStatusCode()` call. In Alba 8 it ran
  alongside the default exact 200 check, so it failed 201, 202 and 204 responses unless you also called
  `IgnoreStatusCode()`. You can delete that workaround now.
- The last status code call wins. `IgnoreStatusCode()` followed by `StatusCodeShouldBe(404)` checks for a 404 in
  Alba 9, where Alba 8 kept ignoring the status code.

See [HTTP Status Codes](../scenarios/statuscode.md) for all of the status code assertions.

## Exceptions moved to Alba.Exceptions

`ScenarioAssertionException`, `EmptyResponseException` and `AlbaJsonFormatterException` moved from the `Alba`
namespace to `Alba.Exceptions`. Any file that catches or asserts on one of them needs the new `using`:

```cs
// Alba 8
using Alba;

// Alba 9
using Alba;
using Alba.Exceptions;

await Should.ThrowAsync<ScenarioAssertionException>(() => host.Scenario(x =>
{
    x.Get.Url("/missing");
}));
```

## Custom extensions configure against IAlbaHostBuilder

If you wrote your own `IAlbaExtension`, its `Configure` method changed from
`IHostBuilder Configure(IHostBuilder builder)` to `void Configure(IAlbaHostBuilder builder)`:

```cs
// Alba 8
public IHostBuilder Configure(IHostBuilder builder)
{
    return builder.ConfigureServices(services => services.AddSingleton<MyStub>());
}

// Alba 9
public void Configure(IAlbaHostBuilder builder)
{
    builder.ConfigureServices(services => services.AddSingleton<MyStub>());
}
```

The reason for the change is that the old signature never worked the same way everywhere. In Alba 8 the
`WebApplicationBuilder` path only gave your extension a partial `IHostBuilder` facade, and the `WebApplicationFactory`
path ignored the builder you returned. `IAlbaHostBuilder` is a smaller surface that behaves identically for every
bootstrapping style.

- Configuration overrides go through `builder.ConfigureConfiguration(c => c.AddInMemoryCollection(...))`, which takes
  precedence over the application's own configuration.
- `Configure` now has a default no-op implementation, so an extension that only needs to do something after the
  application starts can implement `Start` alone and delete its empty `Configure` method.

See [Extension Model](extensions.md) for the full interface.

## IJsonStrategy.Write is now WriteAsync

This only affects you if you implemented your own `IJsonStrategy`. `Write<T>` became asynchronous because request
bodies are now serialized in an awaited step before the request executes, instead of inside the test server's setup
callback:

```cs
// Alba 8
Stream Write<T>(T body);

// Alba 9
Task<Stream> WriteAsync<T>(T body);
```

## IdentityModel became Duende.IdentityModel

Alba's OpenID Connect extensions now depend on the `Duende.IdentityModel` package, the renamed successor of
`IdentityModel`. It shows up in the public API of `OpenConnectExtension` and its subclasses, because types like
`TokenResponse` and `DiscoveryDocumentResponse` now come from the `Duende.IdentityModel.Client` namespace. If you
override `FetchToken` or use those token types directly, change the `using`:

```cs
// Alba 8
using IdentityModel.Client;

// Alba 9
using Duende.IdentityModel.Client;
```

## AllowSynchronousIO is no longer forced on

Alba 8 set `AllowSynchronousIO = true` on the `TestServer` because Alba itself did synchronous reads and writes against
the server streams. Alba 9 doesn't do any synchronous I/O, so it leaves that setting alone. If the application you're
testing does synchronous reads or writes against the request or response streams in its own pipeline, opt back in
after starting the host:

```cs
// Alba 8: always on, nothing to do

// Alba 9
await using var host = await AlbaHost.For<Program>();
host.Server.AllowSynchronousIO = true;
```

## HttpResponse.Write is removed

The `Write(this HttpResponse, string)` extension method in Alba's `HttpContextExtensions` wrote to the response stream
synchronously. Use ASP.NET Core's own `WriteAsync` instead:

```cs
// Alba 8
context.Response.Write("Hello, World!");

// Alba 9
await context.Response.WriteAsync("Hello, World!");
```

## Dispose() does a full, awaited shutdown

In Alba 8, `IAlbaHost.Dispose()` kicked off the host's `StopAsync()` without waiting for it. In Alba 9 it does the
complete teardown, the same work as `DisposeAsync()`, including disposing extensions through their `DisposeAsync()`
methods. Your code doesn't have to change, but `Dispose()` now blocks until the application has really stopped.

```cs
// Compiles on both, but blocks for the whole shutdown in Alba 9
host.Dispose();

// Preferred
await host.DisposeAsync();
// or
await using var host = await AlbaHost.For<Program>();
```

## The application starts without the test's async context

Awaiting an `AlbaHostBuilder` starts the application *without* the async context of the code that awaited it. That
keeps hosted services and other background work from carrying around the test that happened to start a shared or pooled
host -- its current `Activity`, the test framework's current test, the current culture -- for the rest of the test run.

The catch is that your configuration actions run during startup, so `AsyncLocal<T>` values set by the test, such as
xUnit's `TestContext.Current`, are not visible inside them anymore. Read the value before you start the host and
capture it in the action:

```cs
// Alba 8: read inside the configuration action
await using var host = await AlbaHost.For<Program>(x =>
    x.ConfigureServices(services => services.AddSingleton(TestContext.Current.TestOutputHelper)));

// Alba 9: read first, then capture
var output = TestContext.Current.TestOutputHelper;
await using var host = await AlbaHost.For<Program>(x =>
    x.ConfigureServices(services => services.AddSingleton(output)));
```

::: tip
If what you actually want is for the application to see the current test while it handles each request, that's what
the new [`WithTestContextFlow()`](gettingstarted.md#seeing-the-test-from-the-application) is for.
:::

## ReadAsXml only returns null for invalid XML

In Alba 8, `IScenarioResult.ReadAsXml()` and `ReadAsXmlAsync()` returned `null` whenever the response body merely
*contained* the text "Error", and threw on any other body that wasn't XML. In Alba 9 they try to parse the body and
return `null` only when it is not valid XML.

```cs
var result = await host.Scenario(x => x.Get.Url("/report.xml"));
var document = result.ReadAsXml();

// Alba 8: null if the body contained "Error", an exception if it wasn't XML
// Alba 9: null only if the body isn't valid XML
```

## Fixes that can change a passing test

These aren't listed as breaking changes in the release notes, but each one is a bug fix that changes what a test
sees, so they're worth a look if something behaves differently after the upgrade. <!-- Jeremy to review -->

- **JSON formatter selection.** Alba's MVC JSON strategy now prefers the framework's System.Text.Json or
  Newtonsoft.Json formatters regardless of registration order. If you deliberately put a custom JSON formatter in
  front of the framework one and relied on Alba picking it, Alba 9 uses the framework formatter. Remove the framework
  JSON formatters if the custom one should win.
- **Configuration overrides through `IHostBuilder`.** Overrides on `AlbaHost.For(IHostBuilder)` and `StartAlbaAsync()`
  now take precedence over the application's own configuration sources. In Alba 8 they were added as host
  configuration, which `appsettings.json` and the other application sources overrode.
- **Command line `args` on .NET 11.** `AlbaHost.For<T>` applies configuration values straight to the
  `WebApplicationBuilder` on .NET 11, so they no longer show up in the application's command line `args`.

## What's new in 9.0

### Host pooling for parallel tests

This is the big one. <!-- Jeremy to review --> Sharing a single `AlbaHost` across a test suite has always been the
recommended way to use Alba, but it also meant that tests which change data couldn't safely run at the same time.
`AlbaHostPool` runs several hosts of your application and lends each one to a single test at a time, so your tests can
run in parallel while every test still has a host all to itself.

The pool builds each host from a factory that knows which slot it's filling, so each host can have its own database or
other infrastructure:

<!-- snippet: sample_host_pool_fixture -->
<a id='snippet-sample_host_pool_fixture'></a>
```cs
// Registered once per test assembly with [assembly: AssemblyFixture<ApiHosts>]
public class ApiHosts : IAsyncLifetime
{
    public AlbaHostPool Pool { get; } = new(slot => AlbaHost.For<global::Program>()
            // Each host gets its own database
            .WithConfiguration("ConnectionStrings:Db", $"Host=localhost;Database=app_{slot.Index}"),
        new AlbaHostPoolOptions
        {
            // Hosts start as tests need them, up to this many
            MaxHosts = 4
        });

    public ValueTask InitializeAsync() => ValueTask.CompletedTask;

    public ValueTask DisposeAsync() => Pool.DisposeAsync();
}
```
<sup><a href='https://github.com/JasperFx/alba/blob/master/src/Alba.Testing/Samples/HostPooling.cs#L7-L24' title='Snippet source file'>snippet source</a> | <a href='#snippet-sample_host_pool_fixture' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

A test rents a host, uses it alone, and gives it back by disposing the lease. The pool resets the host before the next
test gets it:

<!-- snippet: sample_renting_a_pooled_host -->
<a id='snippet-sample_renting_a_pooled_host'></a>
```cs
public class PooledHostTests(ApiHosts hosts)
{
    [Fact]
    public async Task say_hello()
    {
        // Disposing the lease resets the host and returns it to the pool
        await using var host = await hosts.Pool.RentAsync(TestContext.Current.CancellationToken);

        await host.Scenario(x =>
        {
            x.Get.Url("/");
            x.ContentShouldBe("Hello World!");
        });
    }
}
```
<sup><a href='https://github.com/JasperFx/alba/blob/master/src/Alba.Testing/Samples/HostPooling.cs#L26-L42' title='Snippet source file'>snippet source</a> | <a href='#snippet-sample_renting_a_pooled_host' title='Start of snippet'>anchor</a></sup>
<!-- endSnippet -->

See [Pooling Hosts for Parallel Tests](pooling.md) for everything else: resetting between tests, keeping state with
each host, and separating infrastructure per host.

### Everything else

- **Fluent host configuration.** Every bootstrapping method returns an awaitable `AlbaHostBuilder` with
  `WithConfiguration(...)` and `WithExtension(...)`. See
  [Configuring the Host Fluently](gettingstarted.md#configuring-the-host-fluently).
- **Server-sent events.** See [Server-Sent Events](../scenarios/sse.md).
- **JSON structure assertions.** `x.JsonPath("$.lines[0].sku").ShouldBe("A-1")` asserts on one value in a JSON
  response without deserializing it. See [Asserting on JSON Structure](../scenarios/json.md#asserting-on-json-structure).
- **Problem details assertions.** `x.ShouldReturnProblemDetails(409)` and `x.ShouldReturnValidationProblem()` assert on
  RFC 9457 responses. See [Problem Details](../scenarios/problemdetails.md).
- **Endpoint coverage and authorization audits.** The `EndpointCoverage` extension lists the endpoints no test has
  reached, and `EndpointsAllowingAnonymous()` lists the endpoints a request without credentials can reach. See
  [Endpoint Coverage and Authorization](endpoints.md).
- **Scenarios by route name.** `x.Get.RouteNamed("GetAccount", new { accountId })` addresses an endpoint by its
  ASP.NET Core route name instead of a literal url. See [Route names](../scenarios/urls.md#route-names).
- **Multipart form builder.** `x.Post.MultipartFormData(...)` builds file uploads and form fields for you. See
  [Multipart Form Data & File Uploads](../scenarios/formdata.md#multipart-form-data-file-uploads).
- **Time travel with `TimeProviderOverride`.** A `FakeTimeProvider`-based extension that replaces the application's
  `TimeProvider` so the test controls the clock. See
  [Time Travel with TimeProviderOverride](extensions.md#time-travel-with-timeprovideroverride).
- **Requests in the test's context.** `WithTestContextFlow()` runs each request in the test's async context. See
  [Seeing the test from the application](gettingstarted.md#seeing-the-test-from-the-application).
- **Binary response reads.** `IScenarioResult.ReadAsBytes()` and `ReadAsBytesAsync()` return the response body as a
  `byte[]`.
- **HTTP QUERY and OPTIONS.** `x.Query.Url(...)` and `x.Options.Url(...)` sit alongside the existing verbs.

For the longer story behind the release, see [Alba 9 Is Nearly Here](https://jasperfx.net/news/alba-9) on the JasperFx
site and [Everything new in Alba v9](https://hawx.dev/blog/everything-new-in-alba-v9/) on hawx.dev, and the
[v9.0.0 release notes](https://github.com/JasperFx/alba/releases/tag/v9.0.0) for the complete list of changes.
