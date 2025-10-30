# BookWormHub – Project Documentation

## 1. Overview

BookWormHub is a full‑stack library and ebook discovery SPA that fetches books by genre from the Google Books API, caches results in a PostgreSQL database via Drizzle ORM, and provides authentication, profile management, notifications, and a contact form. The client is a Vite + React (TypeScript) SPA using Wouter for routing and TanStack Query for data fetching and caching. The server is an Express app serving a JSON API and the client (in production), with session-based auth persisted in Postgres.

### Key Features
- User registration, login, logout, and session-based authentication
- User profile viewing, updating, and avatar upload
- Genre listing, details, and on-demand book search by genre (with caching)
- Book detail, preview metadata, and download URL passthrough when available
- Contact form with optional user association and success notifications
- Client-side routing and optimistic UX via React Query

### Tech Stack
- Frontend: React + TypeScript, Wouter, TanStack Query, Tailwind CSS, shadcn/ui components
- Backend: Node.js, Express, express-session w/ connect-pg-simple, Drizzle ORM
- Database: PostgreSQL (users, genres, books cache, notifications, contact messages, password reset tokens)
- External APIs: Google Books REST API
- Build/Dev: Vite, dotenv


## 2. Architecture

### High-Level Diagram
- Client (Vite + React)
  - Pages: Home, Genre, BookDetail, NotFound
  - Components: Header, SearchBar, BookGrid, GenreGrid, AuthModal, ProfileModal, etc.
  - Data fetching via React Query against `/api/*`
- Server (Express)
  - Routes registered in `server/routes.ts`
  - Session management with Postgres-backed store
  - Book caching and Google Books API integration
  - Serves client in production; Vite dev middleware in development
- Database (Postgres)
  - Schema defined in `shared/schema.ts` using Drizzle ORM

### Request Flow
1. Browser requests SPA routes via Vite dev server (development) or static files (production)
2. Client components call `/api/*` endpoints
3. Express validates input with Zod (via shared schemas), touches DB via storage layer, and returns JSON
4. React Query caches and updates UI


## 3. Setup & Local Development

### Prerequisites
- Node.js 18+
- PostgreSQL 14+

### Environment
Create `.env` at project root with:
```
NODE_ENV=development
PORT=5000
SESSION_SECRET=your-64+char-random-string
DATABASE_URL=postgres://user:password@localhost:5432/bookwormhub
```

Generate a strong secret:
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

### Install
```bash
npm install
```

### Database
- Ensure Postgres is running and `DATABASE_URL` points to a valid database
- Apply schema/migrations according to your Drizzle setup (see `drizzle.config.ts` and `server/db.ts`)

### Run (development)
```bash
npm run dev
```
- Server logs API calls; Vite serves the client with HMR

### Build (production)
```bash
npm run build
npm run start
```
- Server serves `server/public` build output; ensure client is built there per `vite.config.ts`

### Useful Scripts
- See `package.json` for available scripts


## 4. Backend API

Base URL: `/api`

### Auth
- POST `/api/auth/register`
  - Body: `{ email, password, confirmPassword, name?, country }`
  - Response: `{ message, userId }`
- POST `/api/auth/login`
  - Body: `{ email, password }`
  - Response: `{ message, user }` (passwordHash omitted)
- GET `/api/auth/me`
  - Returns current user; 401 if not authenticated
- POST `/api/auth/logout`
  - Destroys session
- POST `/api/auth/forgot-password`
  - Body: `{ email }`
  - Response: static success message; logs a reset link in dev
- POST `/api/auth/reset-password`
  - Body: `{ token, password, confirmPassword }`
  - Response: `{ message }`

### Profile
- GET `/api/profile` (auth required)
  - Returns current user data
- PUT `/api/profile` (auth required)
  - Body: subset of `{ name, bio, country }`
  - Returns updated user
- POST `/api/profile/avatar` (auth required, multipart `avatar`)
  - Uploads image; returns `{ avatarUrl }` (data URL in dev)

### Genres
- GET `/api/genres`
  - Returns all genres (seeded on startup if empty)
- GET `/api/genres/:id`
  - Returns a single genre
- GET `/api/genres/:id/books`
  - Returns cached books for genre; if empty, fetches from Google Books, caches, then returns

### Books
- GET `/api/books/:id`
  - Returns a single book from cache
- GET `/api/books/:id/preview`
  - Returns preview metadata: `{ bookId, previewPages, content, previewLink }`
- GET `/api/books/:id/download`
  - Returns `{ downloadUrl }` if available or 404

### Contact
- POST `/api/contact`
  - Body: `{ name?, email, phone, country, message?, bookId? }`
  - Creates contact message and sends a success notification to the user if logged in

### Notifications
- GET `/api/notifications` (auth required)
  - Returns user notifications
- PUT `/api/notifications/:id/read` (auth required)
  - Marks a notification as read


## 5. Data Models (Drizzle ORM)

Tables (see `shared/schema.ts`):
- `users`: `{ id, email, passwordHash, name?, bio?, avatarUrl?, country, createdAt }`
- `genres`: `{ id, name, imageUrl?, description? }`
- `books_cache`: `{ id, genreId, title, authors?, overview?, imageUrl?, downloadUrl?, previewLink?, publishedDate?, pageCount?, cachedAt }`
- `notifications`: `{ id, userId, type, message, read, createdAt }`
- `contact_messages`: `{ id, userId?, name?, email, phone, country, message?, bookId?, createdAt }`
- `password_reset_tokens`: `{ id, userId, token, expiresAt, used, createdAt }`

Validation schemas (Zod):
- `registerUserSchema`, `loginUserSchema`, `forgotPasswordSchema`, `resetPasswordSchema`, `updateProfileSchema`
- `insertGenreSchema`, `insertBookCacheSchema`, `insertNotificationSchema`, `insertContactMessageSchema`, `contactFormSchema`


## 6. Frontend Structure

- Routing (`client/src/App.tsx`):
  - `/` → `pages/Home`
  - `/genre/:id` → `pages/Genre`
  - `/book/:id` → `pages/BookDetail`
  - Fallback → `pages/not-found`
- UI Components (`client/src/components`):
  - Feature modules: `HomeModule`, `OverviewModule`, `AboutModule`, `ContactModule`
  - Layout: `Header`, `NotificationBar`
  - Interactions: `AuthModal`, `ProfileModal`, `SearchBar`
  - Grids: `BookGrid`, `GenreGrid`
  - shadcn/ui primitives under `components/ui/*`
- State/Data: TanStack Query client in `client/src/lib/queryClient.ts`
- Utilities: `client/src/lib/utils.ts`, hooks in `client/src/hooks/*`


## 7. Configuration & Runtime

- Sessions: `express-session` with `connect-pg-simple`; cookie `secure` depends on `NODE_ENV === "dev"`
- Logging: Compact API access logs via custom middleware in `server/index.ts`
- Dev Server: Vite middleware with HMR (`server/vite.ts`) in development
- Static Serving: `server/public` in production with catch‑all to `index.html`


## 8. Error Handling & Validation

- Input validation with Zod using shared schemas
- Consistent error JSON: `{ error: string }` or `{ message: string }`
- 401 for unauthenticated routes requiring session
- 404 for missing resources (genres, books)


## 9. Security Notes

- Use a strong `SESSION_SECRET` and HTTPS in production
- Limit avatar uploads to image mimetypes and size ≤ 5MB
- Do not expose `passwordHash` in responses
- Password reset tokens expire in 1 hour and are one‑time use


## 10. Troubleshooting

- 401 on `/api/*` protected routes: ensure session cookie present; login first
- No genres returned: check seed runs and DB connectivity
- No books for genre: verify Google Books API availability and network
- Avatar upload fails: ensure multipart form field name is `avatar` and file ≤ 5MB
- Static serving error in production: ensure client build output exists in `server/public`


## 11. Future Improvements

- Replace data URL avatar storage with object storage (S3/GCS) and signed URLs
- Add pagination and filtering for books
- Add user favorites and reading lists
- Implement email delivery for password resets and contact confirmations
- Rate limit contact and auth endpoints

