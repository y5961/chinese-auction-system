# Chinese Auction Management System

A full-stack system for running a charity Chinese auction end to end: donors and gifts, ticket packages, a shopping cart, orders, a random prize draw, and an income report for the organizers.

<!-- Add 2–3 screenshots here: home page, cart, admin dashboard -->
<!-- ![Home page](docs/home.png) -->

## Features

**For participants**
- Browse gifts by category, search and sort them
- Buy ticket packages and add gifts to a cart (saved as a draft until checkout)
- Register, log in and see your order history

**For managers** (role-based access)
- Manage gifts, categories, donors and packages
- View the participants for each gift
- Run the draw: a random winner is picked from the ticket pool for each gift, and winners are emailed
- Income report and winners list

## Tech stack

| Layer | Technologies |
|---|---|
| Client | Angular 19, TypeScript, PrimeNG, RxJS, HTTP interceptor for JWT |
| Server | ASP.NET Core 8 Web API, C# |
| Data | SQL Server with Entity Framework Core, MongoDB for orders |
| Infrastructure | Redis caching, rate-limiting middleware, Serilog logging, Docker |
| Security | JWT authentication, role-based authorization, BCrypt password hashing |
| Testing | xUnit, Moq, FluentAssertions, EF Core InMemory (84 tests) |

## Architecture

The server uses a layered architecture with dependency injection throughout:

```
Controllers  →  Services  →  Repositories  →  SQL Server / MongoDB
                    ↓
              Redis cache
```

- **Controllers** handle HTTP and authorization only
- **Services** hold the business logic (orders, draw, email)
- **Repositories** sit behind interfaces, so the order store could move from SQL Server to MongoDB without touching the services
- DTOs keep the API contract separate from the database models

`server/.github/microservices-architecture-plan.md` describes how the monolith could be split into microservices.

## Getting started

**Requirements:** .NET 8 SDK, Node.js 20+, SQL Server, MongoDB, Docker (for Redis)

```bash
# 1. Start Redis
cd server
docker compose up -d

# 2. Configure the API
#    Copy appsettings.example.json to appsettings.json and fill in:
#    connection strings, JWT key, SMTP settings

# 3. Create the database and run the API
cd ChineseAuctionAPI
dotnet ef database update
dotnet run          # Swagger: https://localhost:7273/swagger

# 4. Run the client (proxies /api to the server)
cd ../../client/ChineseAuctionAngular
npm install
npm start
```

## Running the tests

```bash
cd server
dotnet test
```
