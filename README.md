# YouTube Notes App

A full-stack application designed to help users organize and manage notes associated with YouTube videos.

The project consists of a web application and a REST API, providing an integrated environment for managing video-related notes.

## Repositories

| Repository | Description |
|---|---|
| [youtube-notes-web](https://github.com/WesFreire/youtube-notes-web) | Frontend application |
| [youtube-notes-api](https://github.com/WesFreire/youtube-notes-api) | Backend REST API |

## Architecture

The application is divided into two independent repositories:

- **Frontend:** Responsible for the user interface and interaction with the application.
- **Backend:** Responsible for business logic, API endpoints, authentication, and data management.

```text
                  YouTube Notes App
                         |
              +----------+----------+
              |                     |
          Frontend               Backend
       (Web Application)       (REST API)
              |                     |
              +------ HTTP ---------+
                                    |
                                Database
```

## Technologies

See each repository for its respective technologies and implementation details:

- [Frontend technologies](https://github.com/WesFreire/youtube-notes-web)
- [Backend technologies](https://github.com/WesFreire/youtube-notes-api)

## Getting Started

To explore or run the application, visit the repositories below for installation instructions and setup requirements.

1. Clone the frontend repository.
2. Clone the backend repository.
3. Follow the setup instructions provided in each repository.
4. Configure the required environment variables.
5. Start the backend and frontend applications.

## Project Structure

```text
youtube-notes-app/
├── README.md
│
├── youtube-notes-web/  → Frontend repository
│
└── youtube-notes-api/  → Backend repository
```

*The frontend and backend are maintained in separate GitHub repositories.*

## Author

**Wellyson Freire**

---

<p align="center">
  Developed as a full-stack project.
</p>
