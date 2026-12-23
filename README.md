# TeamSync

## 🚀 Live Demo

[**Open TeamSync Application**](https://walrus-app-xw4vh.ondigitalocean.app/)

## 🔐 Demo Login Credentials

You can use the following credentials to log in and explore the application:

- **Email:** `swaraj@gmail.com`
- **Password:** `12345678`

After logging in, you can explore the dashboard, assigned tasks, task status updates, employee management, and other features according to the account's role.

**Note:** These are demo credentials. Please avoid using them for personal or sensitive information.

---

TeamSync is a full-stack employee and task management platform with role-based dashboards for administrators and employees. It provides authentication, employee management, department organization, task tracking, dashboards, attendance, profile, settings, chat, and document pages.

## Features

### Administrator
- Manage employees and employee profiles
- Create and manage departments
- Create, assign, filter, and track tasks
- View team and task dashboard data
- Manage documents and settings

### Employee
- View personal profile and attendance
- View assigned tasks
- Update task status
- Access employee-specific dashboard areas

### General
- Secure login and registration
- Role-based protected routes
- JWT authentication using HTTP-only cookies
- REST API documentation with Swagger
- Responsive React interface

## Tech Stack

### Frontend
- React 19
- Vite 7
- React Router
- Redux Toolkit
- TanStack React Query
- Axios
- Tailwind CSS 4
- React Hook Form
- Lucide React

### Backend
- Node.js
- Express 5
- MongoDB
- Mongoose
- JWT
- bcrypt
- Cookie Parser
- CORS
- ImageKit
- Multer
- Swagger UI

## Project Structure

```text
team-synch/
|-- final_project_Frontend-main/    # React frontend
|   |-- src/
|   |   |-- app/                    # Routes, layouts, store, protected routes
|   |   |-- features/               # Authentication and feature modules
|   |   |-- config/                 # Axios configuration
|   |   `-- shared/                 # Shared application state
|   `-- package.json
|
|-- team-sync-backend-main/         # Express REST API
|   |-- src/
|   |   |-- config/                 # Database, ImageKit, Swagger
|   |   |-- controllers/
|   |   |-- middlewares/
|   |   |-- models/
|   |   |-- routes/
|   |   |-- services/
|   |   `-- utils/
|   |-- docs/                       # OpenAPI and API reference
|   `-- package.json
|
`-- README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB local instance or MongoDB Atlas
- ImageKit account for profile/document uploads

## Backend Setup

1. Open the backend directory:

```bash
cd team-sync-backend-main
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file in `team-sync-backend-main/`:

```env
PORT=4000
MONGO_URL=mongodb://127.0.0.1:27017/teamsync
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_END=your_imagekit_url_endpoint
```

Use long, random values for both JWT secrets. For MongoDB Atlas, replace `MONGO_URL` with your Atlas connection string.

4. Start the backend:

```bash
node server.js
```

The API will run at `http://localhost:4000`.

> The current `npm start` script contains a typo. Use `node server.js` until the script in `package.json` is corrected.

## Frontend Setup

1. Open the frontend directory:

```bash
cd final_project_Frontend-main
```

2. Install dependencies:

```bash
npm install
```

3. Configure the API URL.

The Axios base URL is set in `src/config/axiosInstance.jsx`. For local development, change it to:

```js
baseURL: "http://localhost:4000/api",
```

For deployment, use the deployed backend URL instead.

4. Start the frontend:

```bash
npm run dev
```

Vite will normally start the application at `http://localhost:5173`.

## Running the Full Application

Use two terminals:

**Terminal 1 - Backend**

```bash
cd team-sync-backend-main
node server.js
```

**Terminal 2 - Frontend**

```bash
cd final_project_Frontend-main
npm run dev
```

## API Documentation

When the backend is running, Swagger UI is available at:

- `http://localhost:4000/api-docs`
- `http://localhost:4000/api-reference`
- `http://localhost:4000/api-docs/openapi.json`

Main API route groups:

| Route | Purpose |
|---|---|
| `/api/auth` | Registration, login, logout, token refresh, and current user |
| `/api/employee` | Employee records and employee operations |
| `/api/tasks` | Task creation, assignment, status, and analytics |
| `/api/dashboard` | Dashboard summary data |
| `/api/departments` | Department management |

## Available Frontend Scripts

Run these inside `final_project_Frontend-main/`:

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Authentication

The backend uses access and refresh JWT cookies. Frontend requests must include credentials:

```js
axiosInstance.defaults.withCredentials = true;
```

The frontend uses protected and role-based routes so administrator and employee areas are restricted by role.

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | Backend port; defaults to `4000` |
| `MONGO_URL` | Yes | MongoDB connection string |
| `ACCESS_TOKEN_SECRET` | Yes | Secret used to sign access tokens |
| `REFRESH_TOKEN_SECRET` | Yes | Secret used to sign refresh tokens |
| `IMAGEKIT_PUBLIC_KEY` | For uploads | ImageKit public key |
| `IMAGEKIT_PRIVATE_KEY` | For uploads | ImageKit private key |
| `IMAGEKIT_URL_END` | For uploads | ImageKit URL endpoint |

Do not commit `.env` files or real secrets to Git.

## Production Build

```bash
cd final_project_Frontend-main
npm run build
```

The generated frontend files will be placed in the `dist/` directory.

## License

This project currently uses the ISC license in the backend package configuration.
