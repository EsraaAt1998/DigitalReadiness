Digital Readiness Project


The system consists of two main parts:

- Frontend: Flutter mobile application
- Backend: ASP.NET Core Web API

The mobile application communicates with the backend API to perform the required operations.
---


Development Environment

- Visual Studio Code

Project Structure

digital_readiness/
              ├── frontend/        # Flutter mobile application
              │
              ├── backend/         # ASP.NET Core Web API
              │
              └── README.md


Requirements

Before running the project make sure the following tools are installed:

- Flutter SDK
- .NET SDK
- Visual Studio Code
- Android Studio (for emulator or device drivers)
- Git

---

Running the Backend (ASP.NET Core)

1. Open the backend folder
cd backend


2. Restore dependencies
dotnet restore


3. Run the API
dotnet run


Running the Frontend (Flutter)

1. Open the frontend folder

cd frontend

2. Get packages

flutter pub get

3. Run the application

flutter run

Make sure that:

- An Android emulator is running
  or
- A physical device is connected
---

Running the Project in VS Code

1. Open the project folder in VS Code

2. Open two terminals:

Terminal 1 (Backend)

cd backend
dotnet run

Terminal 2 (Frontend)

cd frontend
flutter run

---

Notes

- Make sure the backend API is running before starting the Flutter application.
- If the mobile app cannot connect to the API, check the API URL inside the Flutter project.

