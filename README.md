# Patient Appointment API

This project is a simple RESTful API for managing patients and their appointments, built using ASP.NET Core and Entity Framework Core with a SQLite database. It was created as a hands-on exploration of C#, .NET backend development, and working with databases—driven by a passion for programming and building robust REST APIs.

## Features

- **Patient Management:** Add and list patients with details like name, age, contact, and condition
- **Appointment Management:** Create, view, update, and delete appointments linked to patients
- **Database Integration:** Uses Entity Framework Core with SQLite for persistent storage
- **API Documentation:** Integrated Swagger UI for easy API exploration and testing 
## Technologies Used

- C#
- ASP.NET Core Web API
- Entity Framework Core (EF Core)
- SQLite
- Swagger (OpenAPI)

## Project Structure

- `Models/Patient.cs` - Defines the Patient entity
- `Models/Appointment.cs` - Defines the Appointment entity
- `Data/AppDbContext.cs` - EF Core DbContext for database access
- `Controllers/PatientsController.cs` - API endpoints for patients
- `Controllers/AppointmentsController.cs` - API endpoints for appointments
- `Program.cs` - Application startup configuration

## How to Run

1. Clone the repository and open in Visual Studio Code
2. Restore dependencies and build:
   ```bash
   dotnet restore
   dotnet build
   ```
3. Run database migrations or let EF Core create the database
4. Start the API:
   ```bash
   dotnet run
   ```
5. Explore API at `https://localhost:<port>/swagger`

## API Testing

- Test endpoints directly from Swagger UI
- Supports standard REST operations (GET, POST, PUT, DELETE)

## Motivation
As a developer passionate about C-style languages, I find immense joy in working with C/C++, Java, JavaScript, and now C#. The strong, structured syntax of these languages provides both the power and elegance I appreciate in programming. This project represents my exploration of C# and .NET's capabilities, combining my love for type-safe languages with practical backend development.

Built to learn C# and .NET backend development:
- ASP.NET Core models and controllers
- EF Core with SQLite
- Building RESTful APIs
- Swagger documentation