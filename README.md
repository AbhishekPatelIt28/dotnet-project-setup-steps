# Dotnet Solution Setup Guide | DOTNET CLI | CQRS Pattern

This document contains the step-by-step commands to create a scalable multi-project .NET solution using the .NET CLI.

---

# Solution Architecture

```text
EMS/
│
├── EMS.sln
│
├── EMS.Controller/
├── EMS.AppServices/
├── EMS.Commands/
├── EMS.DTO/
├── EMS.Infrastructure/
├── EMS.Queries/
```

---

# Step 1 — Create Root Folder

```bash
mkdir EMS
cd EMS
```

---

# Step 2 — Create Solution File

```bash
dotnet new sln -n EMS
```

This creates:

```text
EMS.sln
```

---

# Step 3 — Create Projects

## Create API Project

```bash
dotnet new webapi -n EMS.Controller
```

---

## Create Service Layer

```bash
dotnet new classlib -n EMS.AppServices
```

---

## Create Commands Layer

```bash
dotnet new classlib -n EMS.Commands
```

---

## Create Queries Layer

```bash
dotnet new classlib -n EMS.Queries
```

---

## Create DTO Layer

```bash
dotnet new classlib -n EMS.DTO
```

---

## Create Infrastructure Layer

```bash
dotnet new classlib -n EMS.Infrastructure
```

---

# Step 4 — Add Projects to Solution

```bash
dotnet sln add EMS.Controller/EMS.Controller.csproj

dotnet sln add EMS.AppService/EMS.AppService.csproj

dotnet sln add EMS.Commands/EMS.Commands.csproj

dotnet sln add EMS.DTO/EMS.DTO.csproj

dotnet sln add EMS.Infrastructure/EMS.Infrastructure.csproj

dotnet sln add EMS.Queries/EMS.Queries.csproj
```

---

# Step 5 — Add Project References

## API References

```bash
dotnet add EMS.API reference EMS.AppService

dotnet add EMS.API reference EMS.Commands

dotnet add EMS.API reference EMS.DTO

dotnet add EMS.API reference EMS.Queries
```

---

## AppService References

```bash
dotnet add EMS.AppService reference EMS.DTO
```

---

## Infrastructure References

```bash
dotnet add EMS.Infrastructure reference EMS.AppService
```

---

## Commands References

```bash
dotnet add EMS.Commands reference EMS.DTO
```

---

## Queries References

```bash
dotnet add EMS.Queries reference EMS.DTO
```

---

# Step 6 — Restore NuGet Packages

```bash
dotnet restore
```

---

# Step 7 — Build Solution

```bash
dotnet build
```

---

# Step 8 — Run API Project

```bash
dotnet run --project EMS.Controller
```

---

# Open Project in VS Code

```bash
code .
```

---

# Open Project in Visual Studio

```bash
start EMS.sln
```

---

# Common Useful Commands

## Add NuGet Package

Example:

```bash
dotnet add package Microsoft.EntityFrameworkCore
```

Specific project:

```bash
dotnet add EMS.Infrastructure package Microsoft.EntityFrameworkCore
```

---

## Clean Solution

```bash
dotnet clean
```

---

## Remove Build Files

```bash
rd /s /q bin
rd /s /q obj
```

For Linux/macOS:

```bash
rm -rf bin obj
```

---

# Recommended Learning Flow

Start with:

- Controllers
- Services
- DTOs
- Entity Framework

Then learn:

- Repository Pattern
- Dependency Injection
- CQRS
- Clean Architecture
- MediatR

---

# Recommended Enterprise Naming Convention

Avoid spaces in project names.

Use:

```text
EMS.Controller
EMS.AppService
EMS.Commands
EMS.DTO
EMS.Infrastructure
EMS.Queries
```

instead of:

```text
EMS App-service
EMS Controllers
```

---

# Notes

- `bin/` and `obj/` folders are auto-generated.
- Do not commit them to Git.
- `.gitignore` should include:

```gitignore
bin/
obj/
.vs/
```

---

# Final Folder Structure

```text
EMS/
│
├── EMS.sln
│
├── EMS.Controller/
│   ├── Controllers/
│   ├── Program.cs
│   └── EMS.Controller.csproj
│
├── EMS.AppService/
│
├── EMS.Commands/
│
├── EMS.DTO/
│
├── EMS.Infrastructure/
│
├── EMS.Queries/
│
├── .gitignore
└── README.md
```