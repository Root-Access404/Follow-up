# Follow-Up Manager

Follow-Up Manager is a full-stack web application for recording and tracking people (called “followers” or “guests” in the interface) and their follow-up activities. It provides account-based authentication, a dashboard, guest details and editing, follow-up status tracking, search, and Excel export.

## Tech Stack

### Frontend

- JavaScript and JSX
- React 19
- Vite 8
- Tailwind CSS 4 with `@tailwindcss/vite`
- Axios
- SheetJS (`xlsx`) for Excel export
- ESLint

### Backend

- Node.js
- Express 5
- MongoDB
- Mongoose 9
- JSON Web Tokens (`jsonwebtoken`)
- `bcryptjs` password hashing
- `cors`
- `dotenv`

## Project Structure

```text
.
├── backend/
│   ├── package.json             # Backend dependencies and npm scripts
│   ├── package-lock.json        # Locked backend dependency versions
│   └── src/
│       ├── server.js            # Loads environment variables and starts the API
│       ├── app.js               # Express app, middleware, and route mounting
│       ├── config/db.js         # MongoDB connection setup
│       ├── controllers/         # Authentication and person/follow-up handlers
│       ├── middleware/          # JWT bearer-token authentication
│       ├── models/              # Mongoose User and Person schemas
│       └── routes/              # /api/auth and /api/people routes
└── frontend/
    ├── package.json             # Frontend dependencies and npm scripts
    ├── package-lock.json        # Locked frontend dependency versions
    ├── index.html               # Vite HTML entry document
    ├── vite.config.js           # Vite and React plugin configuration
    ├── tailwind.config.js       # Tailwind CSS configuration
    ├── eslint.config.js         # ESLint configuration
    ├── public/                  # Static favicon and icon assets
    └── src/
        ├── main.jsx             # React entry point
        ├── App.jsx              # Application state and page navigation
        ├── components/          # Guest form and details UI
        ├── context/             # Authentication context and hook
        ├── pages/               # Login, registration, dashboard, and guest pages
        ├── services/api.js      # Axios client and Bearer-token interceptor
        └── assets/              # Frontend image and SVG assets
```

## Prerequisites

- Node.js with npm
- A running MongoDB instance, or a MongoDB connection URI
- The backend and frontend must be able to communicate over HTTP

The backend has a built-in local MongoDB fallback:

```text
mongodb://127.0.0.1:27017/followup-manager
```

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Root-Access404/Follow-up.git
cd Follow-up
```

### 2. Install backend dependencies

```bash
cd backend
npm install
```

Configure the backend environment in `backend/.env`. No `.env.example` file is included, so create the file yourself using the variables referenced by the source:

```dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/followup-manager
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1d
FRONTEND_URL=http://localhost:5173
```

- `PORT` is optional and defaults to `5000`.
- `MONGO_URI` is optional and defaults to `mongodb://127.0.0.1:27017/followup-manager`.
- `JWT_SECRET` is required for signing and verifying login tokens.
- `JWT_EXPIRES_IN` is optional and defaults to `1d`.
- `FRONTEND_URL` accepts a comma-separated list of allowed browser origins. If omitted or empty, the CORS configuration allows all origins.

Start MongoDB separately, then start the API:

```bash
npm run dev
```

For production-style local execution without Nodemon:

```bash
npm start
```

The API will listen on `http://localhost:5000` by default.

### 3. Install frontend dependencies

From the repository root:

```bash
cd frontend
npm install
```

Create `frontend/.env` if you need to override the API URL:

```dotenv
VITE_API_URL=http://localhost:5000/api
```

`VITE_API_URL` is optional. If omitted, the Axios client uses `http://localhost:5000/api`.

## Usage

Run the backend from `backend/`:

```bash
npm run dev
```

Run the frontend from `frontend/` in another terminal:

```bash
npm run dev
```

Open the Vite URL printed by the terminal, normally `http://localhost:5173`.

Register a user, log in, and use the application to:

- View dashboard statistics
- Add, search, view, edit, and delete guests
- Add, edit, and delete follow-ups for each guest
- Export the visible guest/follow-up data to an Excel workbook

### Frontend commands

```bash
npm run dev      # Start Vite development server
npm run build    # Build the frontend for production
npm run preview  # Preview the production build locally
npm run lint     # Run ESLint
```

### Backend API endpoints

All `/api/people` routes require `Authorization: Bearer <token>`.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Health-check message |
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Log in and receive a JWT |
| `POST` | `/api/people` | Create a guest/person |
| `GET` | `/api/people` | Get guests created by the authenticated user |
| `PUT` | `/api/people/:id` | Update a guest/person |
| `DELETE` | `/api/people/:id` | Delete a guest/person |
| `POST` | `/api/people/:id/followups` | Add a follow-up |
| `PUT` | `/api/people/:id/followups/:followUpId` | Update a follow-up |
| `DELETE` | `/api/people/:id/followups/:followUpId` | Delete a follow-up |

## Architecture

The Express application in `backend/src/app.js` mounts authentication routes under `/api/auth` and protected person routes under `/api/people`. Mongoose models persist users and their associated guest records in MongoDB. `createdBy` links each guest and follow-up workflow to the authenticated account, and the person controller filters reads and writes by the JWT user ID.

The React application stores the login token and user in browser `localStorage` through `AuthContext`. `frontend/src/services/api.js` attaches the token as a Bearer header to every Axios request. `frontend/src/App.jsx` controls the main dashboard/list/detail/edit navigation and loads people from the API after authentication.

## Testing

No automated test files or test scripts are present in the package manifests for either application. The backend and frontend currently provide no configured test command.

Available validation commands are:

```bash
cd frontend
npm run lint
npm run build
```
