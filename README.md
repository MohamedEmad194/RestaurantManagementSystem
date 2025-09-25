<<<<<<< HEAD
# RestaurantManagementSystem
The Restaurants Management System is a web-based application designed to streamline and automate the operations of restaurants. The system allows administrators and managers to efficiently handle menu items, manage staff, track customer orders, monitor inventory, and generate sales reports. 
=======
## Restaurants Management System

An API-first Restaurants Management System built with .NET 8 and a clean, modular architecture. It supports managing restaurants, categories, dishes, orders, customers, ratings, and authentication/authorization.

### Features
- **Authentication & Authorization**: JWT-based auth, role-based access control.
- **Restaurant Management**: CRUD for restaurants, categories, dishes.
- **Orders & Ratings**: Place and manage orders, rate restaurants and dishes.
- **Pagination & Sorting**: Common patterns for listing endpoints.
- **OpenAPI/Swagger**: API documentation and testing UI.

### Tech Stack
- **Backend**: .NET 8 (ASP.NET Core Web API)
- **Data**: Entity Framework Core
- **Architecture**: Domain-Driven structure with Application, Domain, Infrastructure, and API layers

### Repository Structure
```
RestaurantsManagementSystem/
  Restaurants.sln
  Restaurants.API/               // ASP.NET Core Web API (entrypoint)
  Restaurants.Application/       // Application layer (CQRS: Commands/Queries, DTOs, Services)
  Restaurants.Domain/            // Domain entities, interfaces, constants, exceptions
  Restaurants.Infrastructure/    // EF Core, DbContext, Repositories, Migrations, Services
```

### Prerequisites
- .NET SDK 8.0+
- SQL Server (LocalDB or full instance)
- Optional: EF Core CLI tools (`dotnet tool install --global dotnet-ef`)

### Quick Start
1) Restore dependencies
```
dotnet restore
```

2) Configure connection string and JWT
- Open `Restaurants.API/appsettings.json` (or `appsettings.Development.json`).
- Set your database connection string under `ConnectionStrings` (e.g. `DefaultConnection`).
- Ensure JWT settings exist and match your environment (issuer, audience, secret, expiry).

3) Apply database migrations
```
dotnet ef database update --project Restaurants.Infrastructure --startup-project Restaurants.API
```

4) Run the API
```
dotnet run --project Restaurants.API
```

The API will start (by default) on `http://localhost:5000` and `https://localhost:7000`. Visit the Swagger UI at `/swagger`.

### Configuration
- `Restaurants.API/appsettings.json`: API settings, `ConnectionStrings`, JWT options.
- `Restaurants.Domain/Constants/JwtOptions.cs`: Default JWT options contract.
- `Restaurants.Infrastructure/Persistence/RestaurantsDbContext.cs`: EF Core DbContext.

Typical `appsettings.json` keys:
```
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=RestaurantsDb;Trusted_Connection=True;TrustServerCertificate=True"
  },
  "Jwt": {
    "Issuer": "your-issuer",
    "Audience": "your-audience",
    "Key": "your-very-strong-secret-key",
    "ExpiryMinutes": 60
  }
}
```

### Common Commands
- Restore packages: `dotnet restore`
- Build solution: `dotnet build`
- Run API: `dotnet run --project Restaurants.API`
- Apply migrations: `dotnet ef database update --project Restaurants.Infrastructure --startup-project Restaurants.API`

### Notable Folders
- `Restaurants.API/Controllers/`: Public HTTP endpoints.
- `Restaurants.Application/*/Commands` and `Queries`: CQRS handlers.
- `Restaurants.Domain/Entities/`: Core domain models (e.g., `Restaurant`, `Dish`, `Order`).
- `Restaurants.Infrastructure/Migrations/`: EF Core migrations and model snapshot.
- `Restaurants.Infrastructure/Repositories/`: Data access implementations.

### Modules Overview
- **Restaurants**: Manage restaurants and related data.
- **Categories**: Organize dishes and restaurants.
- **Dishes**: CRUD and lookup.
- **Customers**: Profiles, contact details.
- **Orders**: Place, track, and manage order items.
- **Ratings**: Feedback on restaurants and dishes.
- **Identity**: Login, token generation, refresh tokens.

### Troubleshooting
- If PowerShell shows errors with piped commands, run commands without `|` piping.
- Ensure the .NET SDK 8 is installed: `dotnet --info`.
- Verify the database is reachable and the connection string is correct.
- If migrations are out of sync, rebuild and re-run `dotnet ef database update`.

### Contributing
Contributions are welcome. Please:
- Open an issue describing the change or bug.
- Submit a PR with a clear description and minimal, focused edits.

### License
This project is provided as-is for educational and demonstration purposes. Add a license file if you plan to distribute.


"# RestaurantsManagementSystem"
>>>>>>> 91a0aa0 (first commit)
