# AspBlackCore

A lightweight web framework built from scratch in **C# (.NET 9)** to explore and replicate the internal architecture of **ASP.NET Core** — including a custom TCP HTTP server, request parser, dependency injection container, middleware pipeline, and dual routing styles.

## Key Features

- **Custom HTTP Server over TCP (`WebServer`)** — Raw TCP socket listener (`BlackWebServer`), custom HTTP request parsing, content-type handler dispatch, and validation exceptions (`BadContentLengthException`, `BodyTooLargeException`, `ParseRequestException`).
- **Custom Dependency Injection Container (`BlackDependencyInjection` & `DIAutoRegistration`)** — Supports `Singleton`, `Scoped`, and `Transient` service lifetimes (`RootBlackServiceProvider`, `ScopedBlackServiceProvider`, `BlackServiceScope`), plus attribute-based auto-registration (`[SingletonService]`, `[ScopedService]`, `[TransientService]`, `[FactoryMethod]`).
- **Middleware Pipeline (`AspBlackCore`)** — Composable `RequestDelegate` pipeline (`MiddlewarePipelineBuilder`, `HttpContext`, `HttpResponseBuilder`).
- **Dual Routing Styles** — Supports both **Minimal API** (`MinimalApiMiddleware`, `MinimalApiDispatcher`) and **Controller-based** (`ControllerMiddleware`, `ControllerDispatcher`, `ControllerBase`) routing.

## Solution Structure

- `WebServer/` — Raw TCP HTTP server, request parser, and stream helpers
- `BlackDependencyInjection/` — Custom DI container with root and scoped providers
- `DIAutoRegistration/` — Attribute-driven service discovery and registration
- `AspBlackCore/` — Application builder, middleware pipeline, dispatchers, and HTTP results
- `Test/` — Sample executable demonstrating framework configuration and endpoints

## Tech Stack

- C#, .NET 9, raw TCP Sockets (zero external web framework dependencies)

## Getting Started

```bash
dotnet build AspBlackCore.sln
dotnet run --project Test
```
