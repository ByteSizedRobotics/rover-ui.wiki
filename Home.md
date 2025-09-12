# Rover UI Wiki

This is the wiki page for the Rover UI.

## Introduction

The Rover UI uses sveltekit to create a frontend and a backend for the Rover application.

### Technologies Used

- SvelteKit
- Tailwind CSS
- Drizzle ORM
- ros2
- PostgreSQL
- Docker
- GitHub Actions

## Installation and Setup

Need to have `node` and `npm` installed.

1. Clone the repository
2. Run `npm install` to install dependencies
3. Run `npm run dev` to start the development server
4. Open `http://localhost:5173` in your browser to view the application

You will also need to have the database running. You can use the `docker-compose.yml` file in the root of the repository to start the database, however be sure to comment out the `rover-ui` service in the `docker-compose.yml` if you are running the project locally.

1. Run `docker-compose up -d` to start the database
2. The database will be running on `localhost:5432`

You can change the database connection settings in the `.env` file. Also, you can stop and delete the database by running `docker-compose down` and then you can restart it again with `docker-compose up -d`. It should load the schema and sample data from `drizzle/schema.sql`.

## GitHub Actions

### docker-build-push

This action creates a Docker image and pushes it to Docker Hub. It is triggered by a release being published.

## Routes

Routes require authentication. Non-authenticated users will be redirected to the login page.

### Page Routes

[Page Reference](Pages.md)

- `/` - Home page
- `/login` - Login page
- `/account` - Account settings page
- `/rover/[id]` - Rover details page
- `/launch-rover/[id]` - Launch rover page
- `/manual-control` - Manual control page
- `/map/[id]` - Map page

### API Routes

[API Reference](API.md)

- `POST /api/images` - Upload an image.
- `GET /api/images` - Get a list of all uploaded images.
- `POST /api/detections` - Upload a detection.
- `PATCH /api/detections/:id` - Update a detection.