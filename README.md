# Coal Dispatch System

## Project Overview
This project is a JavaFX-based desktop application designed for managing **Coal Inventory and Vehicle Dispatching**. It simplifies the process of tracking coal stock, managing vehicle assignments, and generating dispatch reports.

## Folder Structure
The project is organized into the following packages under `src/`:

*   **app**: Contains the main application entry point (`Main.java`) and navigation logic.
*   **ui**: Contains JavaFX UI views (e.g., `LoginView`, `DashboardView`, `InventoryView`).
*   **model**: Data models representing core entities (User, Vehicle, Inventory).
*   **service**: Business logic and controllers.
*   **repository**: Data access layer (File I/O or Database).
*   **util**: Utility classes and constants.

## Application Flow
1.  **Main Entry**: The application starts in `app.Main`, initializing the primary stage and the central scene manager.
2.  **Login Screen**: The first screen displayed is `ui.LoginView`.
3.  **Dashboard**: Upon successful login, the user is navigated to a role-based `DashboardView`.
4.  **Navigation**: All screen transitions are handled centrally by `app.Main.showView()`, preventing stage creation overhead.

## Development Workflow (Git)
*   **Branching**: Each member works on a dedicated feature branch (e.g., `feature/login`, `feature/inventory`).
*   **Commits**: Do not commit directly to `main`.
*   **Pull Requests**: Submit a generic Pull Request (PR) for code review before merging into `main`.

## Prerequisites
*   **Java**: JDK 17 or higher.
*   **JavaFX**: JavaFX SDK 17 or higher (configured in your IDE or build tool).

## How to Run
1.  Open the project in your IDE (IntelliJ/Eclipse/VS Code).
2.  Navigate to `src/app/Main.java`.
3.  Run the `main` method.
