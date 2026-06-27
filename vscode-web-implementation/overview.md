# VSCode Web Implementation - Software Architecture

> **Version:** 0.1
> **Status:** Draft
> **Last Updated:** June 2026

---

# 1. Introduction

## Purpose

The **VSCode Web Implementation** project aims to provide students with a fully browser-based Visual Studio Code environment that is accessible from any device.

Each student is assigned a dedicated Docker container running `code-server`. All user data is stored in a persistent Docker volume, allowing students to continue their work between sessions.

The platform also includes a secure Teacher Portal that allows teachers to manage student workspaces and monitor the overall system.

---

# 2. Goals

The system should:

* Provide every student with an isolated VSCode environment.
* Allow students to access their environment through a web browser.
* Persist all user data between sessions.
* Automatically start and stop workspaces based on activity.
* Minimize resource usage.
* Provide a secure administration portal for teachers.
* Support future scaling from a local development machine to a dedicated server.

---

# 3. High-Level Architecture

```text
                     Internet
                         │
                  Reverse Proxy
                     (Traefik)
                         │
               Authentication Service
                     (ASP.NET)
                         │
          ┌──────────────┴──────────────┐
          │                             │
    Teacher Portal                Student Portal
          │                             │
          └──────────────┬──────────────┘
                         │
                    Backend API
                     (ASP.NET)
                         │
        ┌────────────────┴────────────────┐
        │                                 │
    PostgreSQL                      Docker API
                                          │
      ┌──────────────┬──────────────┬──────────────┐
      │              │              │              │
 Student A      Student B      Student C      Student ...
 code-server    code-server    code-server
      │              │              │
   Docker         Docker         Docker
   Volume         Volume         Volume
```

---

# 4. Core Components

## Reverse Proxy

The reverse proxy is responsible for exposing the platform to the internet.

Responsibilities include:

* HTTPS termination
* Request routing
* WebSocket support
* Forwarding authenticated users to the correct services

Possible implementations:

* Traefik

---

## Authentication Service

Authentication is centralized and independent from the individual `code-server` instances.

Every request to the platform must first pass through the authentication layer.

The authentication service is responsible for:

* User login
* Password verification
* Session management
* Role assignment
* Authorization

### User Roles

The platform currently defines two roles.

### Student

Students are allowed to:

* Access their own workspace
* Create and modify files
* Resume previous sessions

Students cannot:

* Access Docker
* Access other student workspaces
* Access administrative features

### Teacher

Teachers have access to the Teacher Portal.

Teachers can:

* Create student workspaces
* Delete workspaces
* Start and stop workspaces
* Reset student passwords
* View workspace status
* Access student workspaces for support
* View system information

Future versions may include multiple teacher roles with different permission levels.

---

## Student Portal

The Student Portal is the primary entry point for students.

Responsibilities:

* Authenticate the student
* Verify permissions
* Start the student's workspace if necessary
* Redirect the student to their running `code-server` instance

Students should never need to know which container or server is hosting their workspace.

---

## Teacher Portal

The Teacher Portal provides a web-based administration interface.

Initial functionality includes:

* Dashboard
* Workspace overview
* User management
* Workspace lifecycle management
* Password management
* Student support

Future functionality:

* Bulk user creation
* Resource monitoring
* Usage statistics

---

## Backend API

The Backend API acts as the central controller of the platform.

Responsibilities include:

* Workspace lifecycle management
* Docker communication
* Database communication
* Teacher Portal operations
* Student Portal operations

---

## Database

The database stores all application metadata.

### Users

| Field         | Description                            |
| ------------- | -------------------------------------- |
| Id            | Unique identifier                      |
| Username      | Login username                         |
| Password Hash | Securely stored password hash          |
| Role          | Student or Teacher                     |
| Active        | Whether the account is enabled         |
| Last Login    | Timestamp of the last successful login |

### Workspaces

| Field          | Description            |
| -------------- | ---------------------- |
| Workspace Id   | Unique identifier      |
| Owner          | User ID                |
| Container Name | Docker container name  |
| Volume Name    | Docker volume name     |
| Status         | Running / Stopped      |
| Last Activity  | Last recorded activity |

---

## Docker Engine

Each student receives:

* One dedicated Docker container
* One persistent Docker volume

The container contains:

* code-server
* Installed programming languages
* Development tools
* Git
* Required extensions

The Docker volume stores:

* Source code
* User configuration
* Installed extensions
* Projects

Containers are disposable.

Volumes are persistent.

---

# 5. Authentication Flow

## Student Login

```text
Student opens website

↓

Login

↓

Authentication Service

↓

Credentials valid?

↓

Yes

↓

Backend API

↓

Workspace running?

↓

No

↓

Start container

↓

Wait until available

↓

Redirect to code-server
```

---

## Teacher Login

```text
Teacher opens website

↓

Login

↓

Authentication Service

↓

Credentials valid?

↓

Yes

↓

Role = Teacher

↓

Teacher Portal Dashboard
```

---

# 6. Workspace Lifecycle

## First Login

```text
Student logs in

↓

Workspace exists?

↓

No

↓

Create Docker volume

↓

Create Docker container

↓

Start container

↓

Redirect to workspace
```

---

## Returning User

```text
Student logs in

↓

Workspace exists

↓

Container running?

↓

No

↓

Start container

↓

Workspace ready

↓

Redirect
```

---

## Automatic Idle Shutdown

To reduce resource usage, inactive workspaces are automatically stopped.

```text
Every 5 minutes

↓

Check Last Activity

↓

Inactive for 30 minutes?

↓

Yes

↓

docker stop
```

Only the container is stopped.

The Docker volume remains intact.

---

# 7. Security Considerations

Security is a core design principle.

The platform should implement:

* HTTPS everywhere
* Secure password hashing
* Role-based authorization
* Non-root Docker containers
* CPU limits
* Memory limits
* Network isolation
* Container isolation
* Secure session management

Future improvements:

* Multi-factor authentication
* Audit logging
* Automatic backups
* OAuth integration

---

# 8. Deployment Strategy

## Development

The complete platform should initially run on a single development machine.

Components include:

* Reverse Proxy
* Authentication Service
* Backend API
* PostgreSQL
* Docker Engine
* Frontend
* code-server containers

---

## Production

The architecture should support deployment on:

* VPS
* Dedicated server
* Home server
* Kubernetes cluster (future)

Application logic should remain unchanged regardless of the deployment target.

---

# 9. Future Improvements

Potential future enhancements include:

* Live collaboration
* Git integration
* Automatic backups
* Multiple workspace templates
* Monitoring dashboard
* Resource usage analytics
* Multiple environments per user

# 11. Planned Technology Stack

| Component            | Planned Technology            |
| -------------------- | ----------------------------- |
| Editor               | code-server                   |
| Container Runtime    | Docker                        |
| Reverse Proxy        | Traefik                       |
| Authentication       | .NET Authentication Service   |
| Backend API          | .NET Back-end API             |
| Database             | PostgreSQL                    |
| Frontend             | Vue                           |
| Container Management | Docker API                    |
| Persistent Storage   | Docker Volumes                |

---

# 12. Project Status

Current development phase:

* [x] Initial architecture design
* [ ] Backend API
* [ ] Code-server docker implementation
* [ ] Teacher Portal
* [ ] Student Portal
* [ ] Authentication Service
* [ ] Workspace lifecycle automation
* [ ] CI/CD For Deployment
* [ ] Version 1.0
