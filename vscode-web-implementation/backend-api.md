# VSCode Web Implementation - Backend API

> **Version:** 0.1  
> **Status:** Draft  
> **Last Updated:** June 2026  

---

# 1. Functions Overview

Functions that should be implemented for V1.0:

## User Management

* [ ] Create user accounts
* [ ] Update user accounts (username / metadata)
* [ ] Delete user accounts
* [ ] Enable / disable user accounts
* [ ] Change user roles (Student / Teacher)
* [ ] Get user details
* [ ] List all users (Teacher only)

---

## Workspace / VSCode Instance Management

* [ ] Create workspace (1 per user initially)
* [ ] Start workspace (Docker container start)
* [ ] Stop workspace (Docker container stop)
* [ ] Restart workspace
* [ ] Delete workspace (container + volume)
* [ ] Get workspace status
* [ ] List workspaces (Teacher only)
* [ ] Get workspace by user ID

---

## Workspace Lifecycle Automation

* [ ] Track last activity per workspace
* [ ] Idle detection system
* [ ] Automatic workspace shutdown (idle timeout)
* [ ] Automatic workspace restart on login
* [ ] Background scheduler/worker service

---

## Authentication & Authorization (integration only)

* [ ] Validate authentication tokens via Auth Service
* [ ] Extract user identity from auth context
* [ ] Role-based authorization (Student / Teacher)
* [ ] Protect all backend endpoints
* [ ] Enforce “1 workspace per user” rule (initial version)

---

## Docker Management Layer

* [ ] Create Docker containers from template image 
* [ ] Attach persistent Docker volumes 
* [ ] Remove containers safely
* [ ] Remove volumes safely
* [ ] Inspect container state
* [ ] Health check for running containers
* [ ] Network isolation per workspace

---

## Teacher Features (Backend Support)

* [ ] Teacher access to all users
* [ ] Teacher access to all workspaces
* [ ] Force start/stop any workspace
* [ ] Reset user workspace
* [ ] View system overview data

---

## Monitoring & System Health

* [ ] Health check endpoint (/health)
* [ ] Docker daemon status check
* [ ] Database health check
* [ ] Active vs inactive workspace overview

---

## System & Infrastructure

* [ ] Logging system (structured logs)
* [ ] Error handling middleware
* [ ] Configuration management (.env support)
* [ ] Rate limiting (basic protection)
* [ ] CORS setup for frontend access

---

## Version 1.0 Release Checklist

* [ ] All core API endpoints functional
* [ ] Workspace lifecycle stable
* [ ] Docker integration stable
* [ ] Authentication service integrated
* [ ] Teacher portal supported via API
* [ ] Student portal supported via API
* [ ] Idle shutdown working
* [ ] System runs locally on single machine