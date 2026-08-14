# TokTickIT — IT Service Desk Starter

TokTickIT is a full-stack IT service desk web application for managing Account and Access, Hardware, Software, and Network requests.

## Tech Stack

- **Frontend:** React, TypeScript, Vite, Bootstrap 5
- **Backend:** Node.js, Express, TypeScript
- **Database & ORM:** PostgreSQL, Prisma ORM
- **Testing:** Vitest, Supertest, React Testing Library

---

## Project Structure

```text
toktickit/
├── client/          # React + Vite frontend
│   ├── src/         # UI components and API client
│   └── tests/       # Frontend Vitest unit/integration tests
├── server/          # Express REST API backend
│   ├── prisma/      # Prisma schema and seed scripts
│   ├── src/         # API routes and server logic
│   └── tests/       # Backend Supertest integration tests
├── docs/            # Lab documentation and reports
│   └── lab-01/
│       ├── ai_use.md
│       ├── reviewer.md
│       └── tests.md
├── .gitignore
└── README.md
```

---

## Getting Started & Setup Instructions

### Prerequisites
- [Node.js](https://nodejs.org/) (v20+ recommended)
- [PostgreSQL](https://www.postgresql.org/) (Running on localhost:5432)

### 1. Configure Environment Variables

Create `.env` files from the provided `.env.example` templates:

**Server:**
Copy `server/.env.example` to `server/.env`:
```env
DATABASE_URL="postgresql://toktickit:toktickit@localhost:5432/toktickit?schema=public"
PORT=3000
```

**Client:**
Copy `client/.env.example` to `client/.env`:
```env
VITE_API_URL="http://localhost:3000"
```

---

### 2. Install Dependencies

Install dependencies for both client and server:

```bash
# Server
cd server
npm install

# Client
cd ../client
npm install
```

---

### 3. Database Migration & Seed

From the `server` directory, run Prisma migrations and seed the database:

```bash
cd server
npx prisma migrate dev --name init
npm run prisma:seed
```

---

### 4. Running the Application Locally

Start both the backend server and frontend development server:

**Start Backend Server (Port 3000):**
```bash
cd server
npm run dev
```

**Start Frontend Development Server (Vite):**
```bash
cd client
npm run dev
```

Open your browser and navigate to `http://localhost:5173` (or the URL printed by Vite).

---

### 5. Running Automated Tests

**Run Server Tests (Supertest):**
```bash
cd server
npm test
```

**Run Client Tests (Vitest):**
```bash
cd client
npm test
```