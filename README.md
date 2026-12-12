# taskhub-backend
TaskHub Node.js Backend API with PostgreSQL
# TaskHub Backend

TaskHub is a Node.js REST API for managing tasks. It uses Express.js and PostgreSQL.

## Features

- Get all tasks
- Create a new task
- Mark a task as completed or incomplete
- Delete a task
- Health check with backend instance hostname

## Technologies

- Node.js
- Express.js
- PostgreSQL
- Docker
- Docker Compose

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Check API health |
| GET | `/api/tasks` | Get all tasks |
| POST | `/api/tasks` | Create a task |
| PATCH | `/api/tasks/:id` | Update task status |
| DELETE | `/api/tasks/:id` | Delete a task |

## Environment Variables

Copy `.env.example` to `.env` and configure:

- `PORT`
- `DB_HOST`
- `DB_PORT`
- `DB_NAME`
- `DB_USER`
- `DB_PASSWORD`
- `ALLOWED_ORIGINS`

Never commit real credentials or `.env` files.

## Run Locally

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

Docker Compose setup will be added for running the API and PostgreSQL together.

## Project

TaskHub Full-Stack Deployment on Microsoft Azure.
