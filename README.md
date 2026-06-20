# LinkForge

A simple distributed URL-shortening app where a user submits a long URL, receives a short URL, and anyone visiting the short URL is redirected to the original address.

## Tech Stack

- C#
- .NET 10
- ASP.NET Core Minimal APIs
- Blazor WebAssembly
- Entity Framework Core (mixed with Dapper?)
- PostgreSQL
- Redis?
- xUnit
- K6 or Bombardier for performance testing

## Solution Structure

```
LinkForge/
    LinkForge.sln
    src/
        LinkForge.Api/
        LinkForge.Web/
        LinkForge.Application/
        LinkForge.Domain/
        LinkForge.Infrastructure/
        LinkForge.Contracts/
tests/
    LinkForge.UnitTests/
    LinkForge.IntegrationTests/
docs/
    prd.md
    roadmap.md
    adrs/
        01_adr.md

```
