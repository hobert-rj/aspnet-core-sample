# ASP.NET Core Sample Project

A sample ASP.NET Core 6 MVC application built as a learning exercise to explore layered architecture and a set of framework features: Identity authentication, custom filters, exception handling, structured logging, file exports, and automated tests.

This is an educational/sample project rather than production software, and it targets .NET 6 (out of support).

## What's inside

- `AspNetCoreTestProject.Core` — domain entities (`Person`, `Country`), Identity entities, DTOs, enums, service contracts, and service implementations.
- `AspNetCoreTestProject.Infrastructure` — EF Core `ApplicationDbContext`, repositories, and migrations.
- `AspNetCoreTestProject.UI` — MVC controllers, Razor views, custom filters, middleware, `wwwroot` assets, and application configuration.
- `AspNetCoreTestProject.ServiceTests` — unit tests for the services.
- `AspNetCoreTestProject.ControllerTests` — unit tests for `PersonsController`.
- `AspNetCoreTestProject.IntegrationTests` — integration tests using `WebApplicationFactory`.

## Features

- **Persons management** — list, search, and sort persons; create, edit, and delete records. Person data includes name, email, date of birth, gender, country, address, and newsletter preference.
- **Countries** — countries are used as options in person forms and can be bulk-imported from an `.xlsx` file (expects a worksheet named `Countries` with country names in column A starting at row 2).
- **Authentication and authorization** — ASP.NET Core Identity registration, login, and logout. Users choose a `User` or `Admin` role when registering; a fallback policy requires authentication by default, and the Admin area (`/Admin/Home/Index`) requires the `Admin` role.
- **Exports** — persons can be downloaded as PDF (Rotativa / wkhtmltopdf), CSV (CsvHelper), and Excel (EPPlus).
- **Filters and middleware** — custom action, result, resource, authorization, and exception filters, plus `ExceptionHandlingMiddleware` and Serilog request logging.
- **Validation** — DataAnnotations on DTOs and ModelState validation in controllers, with service-level validation helpers.
- **Logging** — Serilog configured in `appsettings.json` with console, rolling file, SQL Server, and Seq sinks.

## Tech stack

- C#, .NET 6 (`net6.0`), ASP.NET Core MVC with Razor views
- Entity Framework Core 6 with the SQL Server provider and code-first migrations
- ASP.NET Core Identity
- Rotativa.AspNetCore (PDF), EPPlus (Excel), CsvHelper (CSV)
- Serilog (Console, File, MSSqlServer, Seq)
- xUnit, Moq, FluentAssertions, AutoFixture, and `Microsoft.AspNetCore.Mvc.Testing` for tests

## Getting started

### Prerequisites

- .NET 6 SDK
- SQL Server: the checked-in configuration uses `(localdb)\MSSQLLocalDB` (available on Windows with Visual Studio). Update `ConnectionStrings:DefaultConnection` in `AspNetCoreTestProject.UI/appsettings.json` for another SQL Server instance.
- Optional: a Seq server at `http://localhost:5341` (a Seq sink is configured in `appsettings.json`).
- PDF export uses the bundled Windows executable `AspNetCoreTestProject.UI/wwwroot/Rotativa/wkhtmltopdf.exe`.

### Database setup

The application does not create the database or apply migrations at startup. Apply the two included migrations (`Initial` and `IdentityTables`) before the first run. This requires the `dotnet-ef` tool matching EF Core 6:

```bash
dotnet tool install --global dotnet-ef --version 6.*
dotnet ef database update --project AspNetCoreTestProject.Infrastructure --startup-project AspNetCoreTestProject.UI
```

### Run the application

```bash
dotnet restore
dotnet run --project AspNetCoreTestProject.UI
```

The launch profile listens at `https://localhost:5153` (see `AspNetCoreTestProject.UI/Properties/launchSettings.json`).

## Tests

```bash
dotnet test
```

- `AspNetCoreTestProject.ServiceTests` checks person and country services with mocked repositories.
- `AspNetCoreTestProject.ControllerTests` checks `PersonsController` actions with mocked services.
- `AspNetCoreTestProject.IntegrationTests` uses `CustomWebApplicationFactory`, which replaces SQL Server with an EF Core InMemory database and runs with the `Test` environment.

## Notes and limitations

- Learning/sample project; not maintained as production software.
- Targets .NET 6, which is out of support.
- The default configuration is Windows-oriented (LocalDB connection string and bundled `wkhtmltopdf.exe`).
- Database schema changes are handled with EF Core migrations; there is no automatic migration at startup.
