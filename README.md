# RentACar

An early-stage full-stack car rental application exploring a Java/Spring Boot backend and an Angular frontend. The repository provides a foundation for a customer-facing rental workflow and an administrative interface.

**Project status:** Work in progress — application scaffold. The complete rental workflow and API are not implemented yet.

## Technology stack

| Backend | Frontend | Data and tooling |
| --- | --- | --- |
| Java 17 | Angular 17 | MySQL |
| Spring Boot 3.2.2 | TypeScript 5.3 | Maven Wrapper |
| Spring Data JPA | RxJS 7.8 | npm |
| Spring Web | Angular Router, SCSS | JUnit, Jasmine, Karma |

## Repository structure

```text
RentACar/
├── src/main/java/com/rentcarachref/  # Spring Boot entry point
├── src/main/resources/             # Application configuration
├── src/test/                       # Backend test scaffold
├── pom.xml                         # Maven dependencies
├── mvnw / mvnw.cmd                 # Maven Wrapper
└── rent_app-angular/               # Angular frontend
    └── src/app/
        ├── auth/                   # Login and signup scaffolds
        └── modules/
            ├── admin/              # Administration scaffold
            └── customer/           # Customer dashboard scaffold
```

## Current implementation

- Spring Boot application entry point and Maven build configuration.
- MySQL driver and JPA dependencies, with database settings supplied through environment variables.
- Angular application scaffold with login, signup, customer and admin components and services.
- Initial frontend and backend test scaffolds.

The frontend routes and service integrations are not yet implemented. Authentication, vehicle inventory, reservations and payment processing are planned features, not completed functionality.

## Local development

### Backend

Prerequisites: JDK 17, a local MySQL server and a database named `car_rental_db`. Create a database user with appropriate development permissions. Set `DB_USERNAME` and `DB_PASSWORD` in your shell; optionally set `DB_URL` (defaults to `jdbc:mysql://localhost:3306/car_rental_db`). Do not commit credentials.

Run from the repository root:

```bash
./mvnw spring-boot:run
```

On Windows PowerShell, use `.\mvnw.cmd spring-boot:run`. The backend is configured to listen on port 9000. Database schema updates are enabled for local development; review this configuration before any production deployment.

### Frontend

Use a Node.js and npm version compatible with Angular 17. From the repository root:

```bash
cd rent_app-angular
npm ci
npm start
```

Open `http://localhost:4200` for the frontend development server.

### Tests and builds

- Backend: `./mvnw test` (Windows: `.\mvnw.cmd test`). The current context test requires a suitable database configuration.
- Frontend: run `npm test` and `npm run build` in `rent_app-angular/`.

These commands are provided for local verification; a successful build or test run is not asserted here. Dependencies reflect the existing project and should be reviewed before deployment.

## Roadmap

- Implement domain models and REST endpoints for vehicles and reservations.
- Connect Angular routes and services to the backend.
- Implement authentication and role-based access controls.
- Add rental availability, booking validation and integration tests.
- Improve the user interface and deployment documentation.
