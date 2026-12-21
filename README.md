# Patota API

A modular REST API for managing sports groups, players, events and tournaments.

## Overview

The API gives clients such as [Patota Web](https://github.com/andredalsochio/sistema-de-patota) a common way to work with sports data. Each domain has its own NestJS module so developers can extend business rules and endpoints independently.

## Features

- Separate modules for groups, players, events and tournaments
- MongoDB persistence through Mongoose
- Environment-specific configuration and CORS support
- Unit and integration tests with Jest and Supertest
- A `docker-compose.yml` file for local development

## Tech stack

- Node.js, NestJS 11 and TypeScript
- MongoDB and Mongoose
- Jest and Supertest

## Getting started

Set up MongoDB and configure the application’s environment variables before starting the API.

```bash
npm install
npm run start:dev
```

### Other commands

```bash
# Start the API in standard mode
npm run start

# Build and run in production mode
npm run build
npm run start:prod

# Run unit tests, end-to-end tests and coverage checks
npm run test
npm run test:e2e
npm run test:cov
```

## Project structure

```text
src/
├── events/         # Events
├── patotas/        # Sports groups
├── players/        # Players
├── tournaments/    # Tournaments
├── app.module.ts   # Root module
└── main.ts         # API entry point
```

## Design notes

The backend keeps domain logic separate from the client interface so web and mobile clients can share the same business rules.
