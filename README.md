# Student Management REST API

A REST API built with **ASP.NET Core (.NET 8)** to manage student records. It demonstrates a clean project structure, a custom **request-logging middleware**, and full **CRUD** operations over **SQL Server** using ADO.NET (`Microsoft.Data.SqlClient`). The API is documented and testable through **Swagger UI**.

## Features

- Create, read, update and delete student records through REST endpoints
- Custom middleware that logs every incoming request and outgoing response with its execution time
- Parameterized SQL queries (protection against SQL injection)
- Proper HTTP responses (`200 OK`, `404 Not Found`)
- Interactive API documentation with Swagger (Swashbuckle)

## Tech Stack

| Component        | Technology                          |
| ---------------- | ----------------------------------- |
| Framework        | ASP.NET Core Web API (.NET 8)       |
| Database         | SQL Server LocalDB                  |
| Data access      | ADO.NET (`Microsoft.Data.SqlClient`) |
| API docs         | Swashbuckle.AspNetCore (Swagger)    |

## Project Structure

```
Practical10/
|-- Controllers/
|   |-- StudentController.cs          # StudentsController - REST endpoints
|-- Middleware/
|   |-- RequestLoggingMiddleware.cs   # Custom request/response logging
|-- Models/
|   |-- Student.cs                    # Student model
|-- Properties/
|   |-- launchSettings.json
|-- appsettings.json                  # Connection string and logging
|-- Program.cs                        # Services and middleware pipeline
|-- Practical10.csproj                # NuGet packages
```

## How the Middleware Pipeline Works

Each request passes through the middleware components in the order they are registered in `Program.cs`:

```
Request -> Swagger (Development) -> RequestLoggingMiddleware -> HTTPS Redirection
        -> Authorization -> Controllers -> Response
```

`RequestLoggingMiddleware` logs the HTTP method and path before passing the request on, then logs the status code and time taken once the response is ready.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server LocalDB (installed with Visual Studio) or any SQL Server instance
- Visual Studio 2022 or VS Code

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Practical10
```

### 2. Create the database

Run this script in SQL Server Management Studio, Visual Studio's SQL Server Object Explorer, or `sqlcmd`:

```sql
CREATE DATABASE StudentAPI;
GO

USE StudentAPI;
GO

CREATE TABLE Students (
    StudentId INT PRIMARY KEY,
    EnrollmentNo NVARCHAR(20) NOT NULL,
    StudentName NVARCHAR(100) NOT NULL,
    Department NVARCHAR(50) NOT NULL,
    PassingYear INT NOT NULL,
    IsPlaced BIT NOT NULL
);
```

### 3. Configure the connection string

In `appsettings.json`, update `DefaultConnection` if you are not using LocalDB:

```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=(localdb)\\MSSQLLocalDB;Initial Catalog=StudentAPI;Integrated Security=True;TrustServerCertificate=True"
}
```

### 4. Run the project

```bash
dotnet restore
dotnet run
```

Swagger UI opens at `https://localhost:7259/swagger` (or `http://localhost:5251/swagger`).

## API Endpoints

| Method | Endpoint             | Description                              |
| ------ | -------------------- | ---------------------------------------- |
| GET    | `/api/Students`      | Get all students                         |
| GET    | `/api/Students/{id}` | Get a student by ID                      |
| POST   | `/api/Students`      | Add a new student                        |
| PUT    | `/api/Students/{id}` | Update an existing student               |
| DELETE | `/api/Students/{id}` | Delete a student                         |

`GET`, `PUT` and `DELETE` by ID return `404 Not Found` when the student does not exist.

### Sample request body (POST / PUT)

```json
{
  "studentId": 1,
  "enrollmentNo": "2201CE001",
  "studentName": "Amit Shah",
  "department": "Computer Engineering",
  "passingYear": 2026,
  "isPlaced": true
}
```

## Student Model

| Property       | Type     | Description                  |
| -------------- | -------- | ---------------------------- |
| `StudentId`    | `int`    | Primary key (set by client)  |
| `EnrollmentNo` | `string` | Enrollment number            |
| `StudentName`  | `string` | Full name                    |
| `Department`   | `string` | Department                   |
| `PassingYear`  | `int`    | Year of passing              |
| `IsPlaced`     | `bool`   | Placement status             |

## Testing

Use **Swagger UI**, **Postman**, or the Visual Studio `.http` file to call the endpoints. With the middleware active, every call is logged in the console, for example:

```
Incoming Request : GET /api/Students
Outgoing Response: 200 (12 ms)
```

## Learning Outcomes

- Structuring an ASP.NET Core Web API project (Controllers, Models, Middleware)
- Writing and registering custom middleware in the request pipeline
- Building RESTful CRUD endpoints with ADO.NET
- Documenting and testing an API with Swagger
