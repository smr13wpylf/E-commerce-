# CLAUDE.md — E-commerce Project Guide

This file provides guidance for AI assistants (and human developers) working on this repository. It covers project structure, development conventions, and workflows.

---

## Project Overview

**Name:** E-commerce-
**Description:** An online store application
**Status:** Early-stage — no source code implemented yet
**Repository:** Initialized with a single placeholder README

This is a greenfield e-commerce platform. When implementing features, follow the conventions in this file to maintain consistency.

---

## Recommended Technology Stack

Since no stack has been chosen yet, the following is recommended for this project. Update this section once decisions are finalized.

### Backend
- **Runtime:** Node.js (LTS) with TypeScript
- **Framework:** Express.js or Fastify
- **ORM:** Prisma (with PostgreSQL)
- **Auth:** JWT + refresh tokens (or NextAuth if using Next.js)
- **Validation:** Zod

### Frontend
- **Framework:** Next.js (App Router) with TypeScript
- **Styling:** Tailwind CSS
- **State:** Zustand (client state) + React Query / SWR (server state)
- **UI Components:** shadcn/ui

### Database
- **Primary:** PostgreSQL
- **Cache:** Redis (for sessions, cart, rate limiting)

### DevOps
- **Containerization:** Docker + Docker Compose
- **Environment management:** dotenv (`.env` files, never committed)
- **CI/CD:** GitHub Actions

---

## Directory Structure (Target Layout)

Once implemented, the project should follow this structure:

```
E-commerce-/
├── CLAUDE.md                  # This file
├── README.md                  # User-facing documentation
├── .env.example               # Template for environment variables
├── .gitignore
├── docker-compose.yml         # Local dev services (DB, Redis, etc.)
│
├── apps/
│   ├── web/                   # Next.js frontend
│   │   ├── app/               # App Router pages
│   │   │   ├── (shop)/        # Public storefront routes
│   │   │   ├── (auth)/        # Login, register, reset
│   │   │   ├── account/       # User dashboard
│   │   │   ├── admin/         # Admin panel
│   │   │   └── api/           # Next.js API routes (BFF layer)
│   │   ├── components/        # Shared UI components
│   │   ├── lib/               # Utilities, hooks, API clients
│   │   └── public/            # Static assets
│   │
│   └── api/                   # Standalone REST/GraphQL API (if separate)
│       ├── src/
│       │   ├── routes/        # Route handlers
│       │   ├── controllers/   # Business logic
│       │   ├── services/      # Domain services
│       │   ├── middleware/     # Auth, validation, error handling
│       │   └── utils/
│       └── prisma/
│           ├── schema.prisma  # DB schema
│           └── migrations/    # Prisma migrations
│
├── packages/                  # Shared packages (monorepo)
│   ├── types/                 # Shared TypeScript types
│   └── config/                # Shared ESLint, TS config
│
└── tests/
    ├── unit/
    ├── integration/
    └── e2e/                   # Playwright or Cypress
```

---

## Core Domain Models

The following models are expected for a standard e-commerce platform. Define these in `prisma/schema.prisma` when implementing:

- **User** — id, email, passwordHash, role (CUSTOMER | ADMIN), createdAt
- **Product** — id, name, description, price, stock, images, categoryId, slug
- **Category** — id, name, slug, parentId (self-relation for nesting)
- **Order** — id, userId, status, total, shippingAddress, createdAt
- **OrderItem** — id, orderId, productId, quantity, priceAtPurchase
- **Cart** — userId or sessionId, items (Redis-backed or DB-backed)
- **Review** — id, userId, productId, rating, body, createdAt
- **Address** — id, userId, street, city, country, zip, isDefault

---

## Key Conventions

### Code Style
- Use **TypeScript** with strict mode enabled (`"strict": true` in tsconfig)
- Use **ESLint + Prettier** for formatting; do not disable linting rules without a comment explaining why
- Name files using **kebab-case** (`product-card.tsx`, `user-service.ts`)
- Name components using **PascalCase** (`ProductCard`, `UserService`)
- Name functions and variables using **camelCase**
- Prefer named exports over default exports (easier to refactor)

### API Design
- Follow **RESTful conventions**:
  - `GET /products` — list products
  - `GET /products/:id` — get one product
  - `POST /products` — create product (admin)
  - `PATCH /products/:id` — update product (admin)
  - `DELETE /products/:id` — delete product (admin)
- Use consistent response shapes:
  ```json
  { "data": { ... }, "meta": { "page": 1, "total": 100 } }
  ```
- Return appropriate HTTP status codes (200, 201, 400, 401, 403, 404, 422, 500)
- Validate all inputs at the API boundary using Zod schemas

### Error Handling
- Never expose raw stack traces or DB errors to clients
- Use a centralized error handler middleware
- Log errors server-side with context (user id, route, timestamp)

### Security
- Hash passwords with **bcrypt** (cost factor ≥ 12)
- Never store plain-text credentials or secrets in code or committed files
- Sanitize all user inputs before DB writes
- Use parameterized queries / ORM methods — never raw string SQL with user input
- Implement rate limiting on auth endpoints
- Set security headers (use `helmet` for Express)
- CSRF protection for cookie-based auth

### Git & Commits
- Branch naming: `feature/<description>`, `fix/<description>`, `chore/<description>`
- Commit messages: Use [Conventional Commits](https://www.conventionalcommits.org/)
  - `feat: add product search endpoint`
  - `fix: correct cart quantity update logic`
  - `chore: update dependencies`
- Never commit `.env` files, secrets, or generated build artifacts
- Open a PR for all changes; require at least one review before merging to `main`/`master`

### Testing
- **Unit tests** for pure functions, services, and utilities (Jest / Vitest)
- **Integration tests** for API routes (test against a real test DB)
- **E2E tests** for critical user flows: checkout, login, product browsing (Playwright)
- Minimum coverage target: 70% for business logic
- Tests live alongside source (`*.test.ts`) or in a top-level `tests/` directory

---

## Development Workflow

### Local Setup (once implemented)

```bash
# 1. Clone and install
git clone <repo-url>
cd E-commerce-
npm install        # or pnpm install

# 2. Copy and fill environment variables
cp .env.example .env

# 3. Start backing services
docker-compose up -d

# 4. Run DB migrations
npx prisma migrate dev

# 5. Seed the database
npx prisma db seed

# 6. Start dev server
npm run dev
```

### Environment Variables (expected)

Document all required variables in `.env.example`. Common ones for this project:

```env
# App
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/ecommerce

# Redis
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=<strong-random-secret>
JWT_EXPIRES_IN=15m
REFRESH_TOKEN_SECRET=<strong-random-secret>
REFRESH_TOKEN_EXPIRES_IN=7d

# Payments (e.g. Stripe)
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Storage (e.g. S3 or Cloudinary for product images)
STORAGE_PROVIDER=s3
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_S3_BUCKET=...
```

### Common Commands

```bash
npm run dev          # Start development server with hot reload
npm run build        # Production build
npm run start        # Start production server
npm run test         # Run unit + integration tests
npm run test:e2e     # Run end-to-end tests
npm run lint         # Lint source files
npm run typecheck    # TypeScript type checking
npx prisma studio    # Open DB GUI
npx prisma migrate dev  # Apply pending migrations
```

---

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Read before editing** — Always read the relevant file(s) before making changes.
2. **Minimal changes** — Only modify what is necessary for the task. Do not refactor unrelated code.
3. **Security first** — Never introduce SQL injection, XSS, or credential leaks. Validate inputs at boundaries.
4. **No secrets in code** — If a secret or credential is needed, reference it via an environment variable.
5. **Follow existing patterns** — Match the naming, structure, and style already present in the codebase.
6. **Test coverage** — When adding business logic, add corresponding tests.
7. **Commit cleanly** — Use Conventional Commit messages; keep commits focused on one concern.
8. **Branch discipline** — Work on the branch specified in the task; never push to `main`/`master` directly.
9. **Update this file** — If you establish a pattern, install a dependency, or make an architectural decision, update this CLAUDE.md so future sessions have accurate context.

---

## Current Status & Next Steps

This repository was initialized on 2026-03-13 with only a README placeholder.

**Immediate next steps to begin development:**

- [ ] Decide on tech stack (confirm or update recommendations above)
- [ ] Initialize the project (Next.js scaffold, or separate frontend/backend)
- [ ] Add `.gitignore` appropriate for the chosen stack
- [ ] Create `.env.example` with all required variables
- [ ] Set up ESLint, Prettier, and TypeScript config
- [ ] Set up Docker Compose for local PostgreSQL and Redis
- [ ] Define Prisma schema with core models
- [ ] Implement authentication (register, login, JWT refresh)
- [ ] Implement product catalog (CRUD, search, categories)
- [ ] Implement shopping cart
- [ ] Implement checkout and payment integration
- [ ] Implement order history and user account
- [ ] Set up CI/CD pipeline
