# AspBlackCore

A lightweight web framework built from scratch in **C# (.NET 9)** to explore and replicate the internal architecture of **ASP.NET Core** — including a custom TCP HTTP server, request parser, dependency injection container, middleware pipeline, and dual routing styles.

## Key Features

- **Custom HTTP Server over TCP ()** — Raw TCP socket listener (), custom HTTP request parsing, content-type handler dispatch, and validation exceptions (, , ).
- **Custom Dependency Injection Container ( & )** — Supports , , and  service lifetimes (, , ), plus attribute-based auto-registration (, , , ).
- **Middleware Pipeline ()** — Composable  pipeline (, , ).
- **Dual Routing Styles** — Supports both **Minimal API** (, ) and **Controller-based** (, , ) routing.

## Solution Structure

-  — Raw TCP HTTP server, request parser, and stream helpers
-  — Custom DI container with root and scoped providers
-  — Attribute-driven service discovery and registration
-  — Application builder, middleware pipeline, dispatchers, and HTTP results
-  — Sample executable demonstrating framework configuration and endpoints

## Tech Stack

- C#, .NET 9, raw TCP Sockets (zero external web framework dependencies)

## Getting Started

```bash
dotnet build AspBlackCore.sln
dotnet run --project Test
```
