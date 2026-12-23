# SkillStack LMS

**A full-stack Learning Management System engineered with React 19, Express 5, MongoDB, Stripe, and Cloudinary — featuring role-based access control, idempotent payment fulfillment, server-graded assessments, QR-verifiable PDF certificates, and gamified learning streaks.**

[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5.2-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_9.10-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-2.12-764ABC?style=flat-square&logo=redux&logoColor=white)](https://redux-toolkit.js.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Stripe](https://img.shields.io/badge/Stripe-22.6-635BFF?style=flat-square&logo=stripe&logoColor=white)](https://stripe.com/)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-2.11-3448C5?style=flat-square&logo=cloudinary&logoColor=white)](https://cloudinary.com/)
[![CodeQL](https://github.com/SandeepCodes31/SkillStack/actions/workflows/codeql.yml/badge.svg)](https://github.com/SandeepCodes31/SkillStack/actions/workflows/codeql.yml)
[![Tests](https://img.shields.io/badge/Integration_Tests-41%2F41_Passing-22C55E?style=flat-square)](#testing)
[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg?style=flat-square)](#license-and-author)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Application Workflows](#application-workflows)
- [Installation and Setup](#installation-and-setup)
- [Environment Variables](#environment-variables)
- [API Documentation](#api-documentation)
- [Database Design](#database-design)
- [Security Implementation](#security-implementation)
- [Screenshots and Demo](#screenshots-and-demo)
- [Testing](#testing)
- [Deployment](#deployment)
- [Performance and Engineering Decisions](#performance-and-engineering-decisions)
- [Future Improvements](#future-improvements)
- [Learning Outcomes and Technical Highlights](#learning-outcomes-and-technical-highlights)
- [Contributing](#contributing)
- [License and Author](#license-and-author)

---

## Project Overview

### Problem Statement
Self-hosted educational platforms often suffer from fragmented user journeys, insecure client-side progress or quiz evaluation, duplicate payment fulfillment under webhook retries, and unverified completion credentials that employers cannot independently validate.

### Motivation & Solution
SkillStack LMS provides an end-to-end learning platform built as a cohesive monorepo (`client/`, `server/`, `api/`). It unifies public course discovery, Stripe-backed enrollment, video lesson progress tracking, timed server-graded final assessments, vector PDF invoice/certificate generation, and timezone-aware daily learning streaks behind strict server-side authorization.

### Target Users
- **Students**: Browse and filter courses, preview free lectures, enroll via Stripe Checkout (or instant free enrollment), track lecture completion, take final assessments, earn QR-verifiable certificates, and track daily streaks.
- **Instructors & Administrators**: Create and publish courses, upload thumbnail and lecture videos to Cloudinary, author randomized assessments, monitor revenue/enrollment charts, inspect contact inquiries, and audit issued certificates and transactions.

### Major Technical Highlights
- **Idempotent Dual-Path Payment Fulfillment**: Reconciles both raw-buffer Stripe webhooks (`checkout.session.completed`) and post-redirect session verification (`GET /api/v1/purchase/verify-session/:sessionId`) via shared `finalizePurchase` logic without duplicate enrollments or invoices.
- **Server-Enforced Assessment & Certification Pipeline**: Certificates are issued atomically only after verifying 100% lecture completion and a passing score on server-evaluated quiz attempts (`verifyCourseCompletion`).
- **Defense-in-Depth Auth & Express 5 Hardening**: Combines AES-256-GCM encrypted `httpOnly` JWT cookies, Bearer token fallback, `tokenVersion` session revocation, CSRF origin/token checks, Express 5 in-place NoSQL sanitization, and tiered `express-rate-limit` protections.
- **Serverless-Ready Deployment**: Exposes the Express 5 app through `api/index.js` with cached MongoDB connections (`global._mongoConn`) and `os.tmpdir()` Multer uploads for Vercel compatibility.

---

## Key Features

### Student Features
- **Adaptive Home & Dashboard Experience**: Context-aware hero section (`HeroSection.jsx`) that displays platform highlights for guests and live course progress, active streak, and earned certificates for authenticated students; dedicated `StudentDashboard.jsx` and `MyLearning.jsx` views.
- **Public Course Discovery & Filtering**: Unauthenticated visitors and students can search and filter published courses by keyword, category, difficulty level (`Beginner`, `Medium`, `Advance`), price (`free` / `paid`), and sort order (`newest`, `oldest`, `price-low`, `price-high`) via `SearchPage.jsx`.
- **Course Details & Free Lecture Previews**: `CourseDetail.jsx` renders sanitized HTML descriptions (`DOMPurify`), instructor metadata, syllabus structure, and playable previews for lectures marked `isPreviewFree`, while masking paid video URLs (`null`) on the backend for un-enrolled users.
- **Course Classroom & Progress Tracking**: `CourseProgress.jsx` tracks individual lecture views and overall completion percentage, supporting manual completion toggles and synchronized progress bars.
- **Timed Final Assessments**: `QuizPage.jsx` enforces 100% lecture completion prior to unlocking, supports attempt resumption within the allowed duration window plus a 30–60s grace period, randomizes question/option order when configured, tracks countdown timers, and evaluates answers strictly on the server.
- **Verifiable PDF Certificates & Public Verification**: Upon passing, students receive unique `SKILL-YYYY-XXXXXXXX` certificates with downloadable landscape A4 PDFs (`pdfkit`) containing an embedded QR code (`qrcode`) linked to `/verify-certificate/:certificateId`. Anyone can verify credentials publicly at `/verify-certificate`.
- **Learning Streaks, Heatmap & Milestone Badges**: Timezone-aware (`Asia/Kolkata` default or `x-timezone` header) daily activity logging tracks `currentStreak`, `longestStreak`, weekly progress, 112-day activity heatmaps, monthly stats, and tiered badges (`3`, `7`, `14`, `30`, `50`, `100` consecutive days).
- **Receipts & Support**: Students can inspect purchase receipts in-app (`ReceiptModal.jsx`), download itemized PDF receipts, and submit inquiries through `ContactModal.jsx`.

### Instructor & Admin Features
- **Analytics Dashboard**: `Dashboard.jsx` visualizes course sales and revenue trends with `recharts` alongside student streak/engagement analytics.
- **Course & Curriculum Management**: Full CRUD workflow (`AddCourse.jsx`, `CourseTable.jsx`, `EditCourse.jsx`, `CourseTab.jsx`) with rich-text editing (`JoditEditor`), Cloudinary thumbnail upload, and draft/publish state toggling.
- **Lecture Builder**: `CreateLecture.jsx`, `EditLecture.jsx`, and `LectureTab.jsx` support uploading video lectures to Cloudinary, toggling free previews, and deleting lectures with automated Cloudinary asset cleanup.
- **Assessment & Question Bank Manager**: `AdminQuizzes.jsx` and `QuestionModal.jsx` let instructors create quizzes per course, configure duration/pass marks/attempt limits/randomization, manage questions, and inspect per-quiz analytics.
- **Audit Consoles**: Dedicated views for inspecting platform-wide Stripe transactions (`AdminPayments.jsx`) and issued certificates (`AdminCertificates.jsx`).

### Backend & Integration Features
- **Course Seeding & Data Validation**: Idempotent database seeders for 24 multi-domain courses with 192 lectures (`seedCourses.js`), 24 local course thumbnails (`client/public/images/courses/`), default streak milestone badges (`seedBadges.js`), and course quizzes (`seedQuizzes.js`).
- **Automated Support Mailer**: `contact.controller.js` persists every contact submission in MongoDB (`Contact` collection) and sends email notifications via `nodemailer` SMTP when configured (with FormSubmit fallback).

---

## Technology Stack

Only technologies verified as actively imported and used in `client/package.json`, `server/package.json`, `package.json`, `.github/`, and `vercel.json` are listed below.

| Category | Technology | Purpose in the Project |
| :--- | :--- | :--- |
| **Language** | JavaScript (ES Modules) | Unified module syntax (`"type": "module"`) across React client, Express server, and scripts |
| **Frontend Framework** | React (`^19.2.0`), React DOM (`^19.2.0`) | Component-based SPA rendering and hooks-driven UI state |
| **Build Tool** | Vite (`^8.3.1`), `@vitejs/plugin-react` (`^6.1.1`) | Fast HMR development server and production bundling into `client/dist` |
| **Styling & UI** | Tailwind CSS (`^4.1.18`), Radix UI Primitives, `lucide-react` (`^1.48.0`), `next-themes` (`^0.4.6`), `sonner` (`^2.0.7`) | Utility-first styling, accessible modals/tabs/dropdowns, icons, dark/light theming, toast alerts |
| **State & Data Fetching** | Redux Toolkit (`^2.12.0`), React Redux (`^9.3.0`), RTK Query | Global `auth` slice and 7 normalized API slices with tag-based cache invalidation |
| **Routing** | React Router DOM (`^7.11.0`) | Client-side routing with `ProtectedRoute`, `AdminRoute`, `StudentRoute`, and enrollment guards |
| **Rich Text & Charts** | `jodit-react` (`^5.2.38`), `recharts` (`^3.10.1`), `dompurify` (`^3.4.16`) | Course description editor, admin revenue charts, and client-side HTML XSS sanitization |
| **Backend Runtime** | Node.js (v20+ / tested on v22.16.0), Express (`^5.2.1`) | REST API routing, middleware pipeline, and serverless request handling |
| **Database & ODM** | MongoDB, Mongoose (`^9.10.2`) | Document persistence across 13 schemas with unique/compound indexes |
| **Auth & Security** | `jsonwebtoken` (`^9.0.3`), `bcryptjs` (`^3.0.3`), `express-rate-limit` (`^8.7.0`), `cookie-parser` (`^1.4.7`), `cors` (`^2.8.6`), Node `crypto` | JWT signing, password hashing, tiered rate limiting, AES-256-GCM cookie encryption, CSRF, NoSQL sanitizer |
| **Payments** | Stripe (`^22.6.2`) | Hosted Checkout Sessions, raw-body HMAC webhook verification, and session lookup |
| **Media & Uploads** | Cloudinary (`^2.11.0`), Multer (`^2.0.2`) | Image/video uploads via `os.tmpdir()`, CDN delivery, and asset deletion |
| **Documents & Email** | PDFKit (`^0.20.2`), QRCode (`^1.5.4`), Nodemailer (`^10.0.10`) | Vector A4 certificates with embedded QR codes, PDF purchase receipts, and SMTP contact emails |
| **DevOps & Quality** | ESLint (`^9.39.1`), Vercel (`vercel.json`), GitHub Actions (CodeQL v3), Dependabot v2 | Linting, SPA + serverless deployment routing, weekly SAST security scans, automated dependency PRs |
| **Testing** | Native Node.js (`fetch`, `assert`-style test runners in `server/scripts/`) | Automated seed quality, auth/RBAC isolation, and full student lifecycle integration tests |

---

## System Architecture

### A. High-Level System Architecture

```mermaid
flowchart LR
    User["Student / Instructor Browser"]

    subgraph Client["Frontend SPA (React 19 + Vite)"]
        UI["Pages & Components"]
        Guard["Route Guards (RBAC)"]
        RTK["Redux Store & 7 RTK Query Slices"]
    end

    subgraph Edge["Vercel / Express 5 Entry"]
        Serverless["Vercel Function (api/index.js) / Node Server"]
        MW["Security, CORS, CSRF, Rate Limit, NoSQL Sanitizer"]
    end

    subgraph Backend["Express 5 Modular API (/api/v1)"]
        AuthMW["Auth Middleware (JWT + tokenVersion)"]
        Controllers["Controllers & Completion/Streak Services"]
        Multer["Multer (os.tmpdir)"]
        PDF["PDFKit & QRCode Engine"]
    end

    subgraph External["Persistence & Cloud Services"]
        DB[("MongoDB Atlas (13 Collections)")]
        Cloud["Cloudinary CDN"]
        Stripe["Stripe Checkout & Webhooks"]
        SMTP["SMTP / Nodemailer"]
    end

    User --> UI
    UI --> Guard --> RTK
    RTK -->|"HTTPS + Cookie / Bearer JWT + XSRF-TOKEN"| Serverless
    Serverless --> MW --> AuthMW --> Controllers
    Controllers --> DB
    Controllers --> Multer --> Cloud
    Controllers --> PDF
    Controllers --> Stripe
    Stripe -->|"POST /api/v1/purchase/webhook (Raw Buffer HMAC)"| MW
    Controllers --> SMTP
```

### B. Application Workflow (Student Enrollment to Certification)

```mermaid
sequenceDiagram
    autonumber
    actor Student
    participant UI as React Client
    participant API as Express 5 API
    participant Stripe as Stripe API
    participant DB as MongoDB

    Student->>UI: Search & open course (/course-detail/:courseId)
    UI->>API: GET /api/v1/purchase/course/:id/detail-with-status
    API->>DB: Fetch course & check enrollment
    API-->>UI: Return course (non-preview videoUrl masked if unenrolled)

    Student->>UI: Click Purchase / Enroll
    UI->>API: POST /api/v1/purchase/checkout/create-checkout-session
    alt Free Course (price <= 0)
        API->>DB: Create completed CoursePurchase & enroll student
        API-->>UI: Return isFree: true & /course-progress/:id
    else Paid Course
        API->>Stripe: Create Checkout Session (INR)
        API->>DB: Store pending CoursePurchase
        API-->>UI: Return Stripe Checkout URL
        Student->>Stripe: Complete card payment
        Stripe->>API: POST /api/v1/purchase/webhook (HMAC verified)
        API->>DB: finalizePurchase() -> mark completed & enroll user
        UI->>API: GET /api/v1/purchase/verify-session/:sessionId (fallback sync)
    end

    Student->>UI: Watch lectures (/course-progress/:courseId)
    UI->>API: POST /api/v1/progress/:id/lecture/:lecId/view
    API->>DB: Mark lecture viewed, update progressPercentage & LearningStreak

    Student->>UI: Take Final Assessment (/course/:id/quiz)
    UI->>API: POST /api/v1/quiz/:quizId/start
    API-->>UI: Sanitized questions (no correctOptionId)
    Student->>UI: Submit answers
    UI->>API: POST /api/v1/quiz/:quizId/submit
    API->>DB: Grade server-side & call verifyCourseCompletion()
    API-->>UI: Return score, pass status & issued Certificate ID
```

### C. Request & Data Processing Flow

```mermaid
flowchart TD
    Req["Incoming HTTP Request"] --> Headers["securityHeaders (HSTS, NoSniff, FrameGuard)"]
    Headers --> CORS["CORS Origin & Credentials Validation"]
    CORS --> RawCheck{"Route is /api/v1/purchase/webhook?"}
    RawCheck -->|"Yes"| WebhookLim["webhookLimiter + express.raw()"]
    WebhookLim --> StripeSig["stripe.webhooks.constructEvent()"]
    StripeSig --> DBWrite["Idempotent finalizePurchase() -> MongoDB"]

    RawCheck -->|"No"| Parsers["express.json (10MB) + cookieParser"]
    Parsers --> CSRF["csrfProtection (Origin + XSRF-TOKEN check)"]
    CSRF --> NoSQL["noSqlInjectionGuard (In-Place '$' & '.' Strip)"]
    NoSQL --> Rate["generalApiLimiter / authLimiter / sensitiveLimiter"]
    Rate --> DBConn["connectDB() Readiness Middleware"]
    DBConn --> RouteAuth["isAuthenticated / optionalAuth / authorizeAdmin"]
    RouteAuth --> Ctrl["Controller Business Logic"]
    Ctrl --> Resp["JSON Response or Streaming PDF Binary"]
```

### D. Database Document Relationships

```mermaid
erDiagram
    User ||--o{ Course : "creates"
    User ||--o{ CoursePurchase : "purchases"
    User ||--o{ CourseProgress : "tracks"
    User ||--o{ QuizAttempt : "takes"
    User ||--o{ Certificate : "earns"
    User ||--o| LearningStreak : "maintains"
    User ||--o{ LearningActivity : "logs"
    User ||--o{ StudentBadge : "unlocks"

    Course ||--o{ Lecture : "contains"
    Course ||--o| Quiz : "has final"
    Course ||--o{ CoursePurchase : "sold via"
    Course ||--o{ CourseProgress : "tracked in"
    Course ||--o{ Certificate : "certifies"

    Quiz ||--o{ QuizAttempt : "evaluates"
    QuizAttempt ||--o| Certificate : "qualifies"
    Badge ||--o{ StudentBadge : "awarded as"
```

### E. Authentication & Token Lifecycle Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Client as React / RTK Query
    participant Server as Auth Controller & Middleware
    participant DB as MongoDB User Collection

    User->>Client: Submit email & password
    Client->>Server: POST /api/v1/user/login
    Server->>DB: Find user by normalized email
    Server->>Server: bcrypt.compare(password, hash)
    Server->>Server: Sign JWT { userId, role, tokenVersion } (7d)
    Server->>Server: Encrypt JWT with AES-256-GCM for httpOnly cookie
    Server-->>Client: Set-Cookie: token + XSRF-TOKEN + JSON { user, token }
    Client->>Client: Store token & dispatch userLoggedIn

    User->>Client: Request protected resource
    Client->>Server: Request with Cookie + Authorization Bearer + X-CSRF-Token
    Server->>Server: Extract & verify JWT signature
    Server->>DB: Fetch user & check decoded.tokenVersion === user.tokenVersion
    alt Valid & Version Matches
        Server-->>Client: HTTP 200 Authorized Resource
    else Revoked or Mismatched
        Server-->>Client: HTTP 401 Session Expired
    end

    User->>Client: Click Logout
    Client->>Server: POST /api/v1/user/logout
    Server->>DB: Increment user.tokenVersion ($inc: { tokenVersion: 1 })
    Server-->>Client: Clear token cookie + reset RTK Query cache
```

### F. Deployment Architecture

```mermaid
flowchart TB
    Dev["Developer Push to main"] --> GH["GitHub Repository"]
    GH --> CodeQL["GitHub Actions: CodeQL SAST Analysis"]
    GH --> Dep["Dependabot Weekly Dependency Audits"]
    GH --> Vercel["Vercel Deployment (vercel.json)"]

    subgraph VercelRuntime["Vercel Edge & Compute"]
        Static["Static Vite SPA (client/dist)"]
        Func["Serverless Function (/api/index.js -> server/index.js)"]
    end

    Vercel --> Static
    Vercel --> Func
    Static -->|"Rewrites /api/* -> /api/index.js"| Func
    Func -->|"Cached global._mongoConn"| Atlas[("MongoDB Atlas")]
    Func -->|"os.tmpdir() -> Upload"| Cloud["Cloudinary"]
    Func -->|"Checkout & Webhooks"| Stripe["Stripe API"]
```

---

## Project Structure

```text
lms/
├── api/
│   └── index.js                      # Vercel serverless entry wrapping server/index.js + connectDB()
├── client/                           # React 19 + Vite frontend application
│   ├── public/
│   │   └── images/courses/           # 24 locally hosted course thumbnails (.jpg)
│   ├── src/
│   │   ├── app/                      # Redux store (store.js) and combined rootReducer.js
│   │   ├── assets/                   # Static images and partner brand logos
│   │   ├── components/               # Navbar, Footer, Modals, SecurityShield, ProtectedRoutes, UI primitives
│   │   │   ├── landing/              # Landing sections (Categories, Search, Stats, CTA, Testimonials)
│   │   │   ├── streak/               # LearningStreakCard, WeeklyStreakView, ActivityHeatmap, BadgesSection
│   │   │   └── ui/                   # Radix-backed UI primitives (Button, Dialog, Card, Table, etc.)
│   │   ├── config/api.config.js      # Centralized API URL builder & auth/CSRF header injector
│   │   ├── features/
│   │   │   ├── authSlice.js          # Redux auth state (user, isAuthenticated)
│   │   │   └── api/                  # 7 RTK Query slices (auth, course, purchase, progress, quiz, certificate, streak)
│   │   ├── layout/MainLayout.jsx     # Shared layout wrapper with Navbar, Footer, ContactModal, SecurityShield
│   │   ├── pages/
│   │   │   ├── admin/                # Admin/Instructor dashboard, course/lecture editors, quiz/cert/payment consoles
│   │   │   ├── student/              # Hero, Courses, SearchPage, CourseDetail, CourseProgress, QuizPage, Dashboard
│   │   │   └── login.jsx             # Combined Login & Registration views
│   │   ├── App.jsx                   # React Router DOM v7 route tree
│   │   └── main.jsx                  # Entry point with initial session hydration & timeout fallback
│   ├── eslint.config.js              # ESLint 9 flat configuration
│   ├── package.json
│   ├── vercel.json                   # Client SPA fallback rewrite
│   └── vite.config.js                # Vite + Tailwind v4 + "@" alias config
├── server/                           # Express 5 backend application
│   ├── controllers/                  # Business logic for user, course, progress, purchase, quiz, cert, streak, contact
│   ├── database/db.js                # Cached MongoDB connection helper with IPv4 DNS preference
│   ├── middlewares/                  # isAuthenticated/optionalAuth/authorizeAdmin, csrf, rateLimiter, security
│   ├── models/                       # 13 Mongoose schemas
│   ├── routes/                       # 9 Express route modules
│   ├── scripts/                      # Seeders (seedCourses, seedQuizzes, seedBadges) & test suites
│   ├── services/streak.service.js    # Timezone-aware daily streak, heatmap & badge awarding logic
│   ├── utils/                        # cloudinary, multer (os.tmpdir), generateToken, certificatePdf, completionService
│   └── index.js                      # Express app setup, security pipeline, route mounting, health endpoints
├── .github/
│   ├── workflows/codeql.yml          # Automated JavaScript/TypeScript CodeQL scanning
│   ├── dependabot.yml                # Weekly dependency updates across root, client, server
│   └── SECURITY.md                   # Vulnerability disclosure policy
├── .env.example                      # Unified environment template
├── package.json                      # Root scripts (client, server, build, lint, seed:courses, test)
└── vercel.json                       # Monorepo Vercel build & /api/* rewrite configuration
```

---

## Application Workflows

### 1. User Registration & Session Hydration
1. Registration (`POST /api/v1/user/register`) normalizes email, enforces role restrictions (`admin`/`instructor` only allowed for authorized administrator emails), hashes passwords with 10 rounds of `bcryptjs`, and sets an encrypted `httpOnly` JWT cookie (`token`).
2. On browser reload (`client/src/main.jsx`), `useLoadUserQuery` calls `GET /api/v1/user/profile` with a 3.5-second spinner timeout guard so public pages never stall indefinitely if the backend is cold-starting.

### 2. Course Authoring, Media Upload & Publishing
1. Authorized instructors/admins create draft courses (`POST /api/v1/course`), edit details and upload thumbnails (`PUT /api/v1/course/:courseId`), add video lectures (`POST /api/v1/course/:courseId/lecture` + `POST /api/v1/media/upload-video`), and toggle visibility (`PATCH /api/v1/course/:courseId`).
2. Multer writes uploaded files temporarily to `os.tmpdir()/skillstack_uploads`, uploads them to Cloudinary (`resource_type: "auto"`), and deletes the temporary local file via path-traversal-guarded `safeUnlink()`.

### 3. Course Enrollment & Stripe Payment Reconciliation
1. Free courses (`coursePrice <= 0`) enroll the user immediately without invoking Stripe.
2. Paid courses create a Stripe Checkout Session (INR currency) and a `pending` `CoursePurchase` record.
3. Completion is finalized idempotently by `finalizePurchase()` via either the signed Stripe webhook (`POST /api/v1/purchase/webhook`) or `GET /api/v1/purchase/verify-session/:sessionId` when the client lands on `/payment-success` (polled every 3 seconds until confirmed).

### 4. Progress Tracking, Final Assessment & Certification
1. Viewing lectures invokes `POST /api/v1/progress/:courseId/lecture/:lectureId/view`, recalculating `progressPercentage` and recording a `LESSON_COMPLETED` activity in `LearningStreak` / `LearningActivity`.
2. Reaching 100% lecture completion unlocks the course's `Quiz`. Starting an attempt returns sanitized questions (omitting `correctOptionId` and `explanation`).
3. Submitting answers (`POST /api/v1/quiz/:quizId/submit`) grades them server-side, checks elapsed time against `duration * 60 + 60s`, updates `LearningStreak`, and calls `verifyCourseCompletion()`. If passed, a unique `Certificate` (`SKILL-YYYY-XXXXXXXX`, `VCD-XXXXXXXXXXXX`) is issued atomically.

---

## Installation and Setup

### Prerequisites
- **Node.js**: v20+ recommended (verified on Node.js v22.16.0)
- **npm**: v10+
- **MongoDB**: MongoDB Atlas cluster or local MongoDB instance
- **External Accounts** (for media & paid checkout features): Cloudinary account and Stripe test account
- *Note: Docker / `docker-compose` is not configured in this repository.*

### 1. Clone the Repository
```bash
git clone https://github.com/SandeepCodes31/SkillStack.git
cd SkillStack
```

### 2. Install Dependencies
Install dependencies for the root workspace, frontend client, and backend server:
```bash
npm install
npm install --prefix client
npm install --prefix server
```

### 3. Configure Environment Variables
Copy the provided examples and fill in your credentials (see [Environment Variables](#environment-variables)):
- Root / server: `.env` or `server/.env` (from `.env.example` / `server/.env.example`)
- Client: `client/.env` (from `client/.env.example`)

### 4. Database Seeding (Optional Development Data)
Populate the development database with 24 realistic sample courses (192 lectures), streak badges, and course quizzes:
```bash
npm run seed:courses
node server/scripts/seedBadges.js
node server/scripts/seedQuizzes.js
```
*Safety note: `seedCourses.js` checks `NODE_ENV` and aborts in `production` unless `ALLOW_PROD_SEED` is explicitly set.*

### 5. Start the Application Locally
Open two terminals from the repository root:

```bash
# Terminal 1: Start Express 5 backend (default port 8080)
npm run server

# Terminal 2: Start Vite React dev server (default port 5173)
npm run client
```

Visit `http://localhost:5173` in your browser. Backend health can be checked at `http://localhost:8080/health`.

### 6. Optional: Local Stripe Webhook Forwarding
```bash
stripe listen --forward-to localhost:8080/api/v1/purchase/webhook
```

---

## Environment Variables

Only variables actually referenced in `server/`, `api/`, and `client/src/` are listed below.

### Server Variables (`server/.env` or root `.env`)

| Variable | Description | Example |
| :--- | :--- | :--- |
| `PORT` | Express HTTP server port | `8080` |
| `NODE_ENV` | Runtime environment (`development`, `production`, `test`) | `development` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://<user>:<password>@cluster.mongodb.net/lms` |
| `SECRET_KEY` | JWT signing secret and AES-256-GCM cookie key derivation secret | `<64-char-random-hex-secret>` |
| `FRONTEND_URL` | Primary frontend origin allowed by CORS and CSRF middleware | `http://localhost:5173` |
| `ADMIN_EMAIL` | Optional additional email allowed to register as `admin` | `admin@yourdomain.com` |
| `CLOUD_NAME` | Cloudinary cloud name for media uploads | `your_cloud_name` |
| `API_KEY` | Cloudinary API key | `123456789012345` |
| `API_SECRET` | Cloudinary API secret | `<your_cloudinary_api_secret>` |
| `STRIPE_SECRET_KEY` | Stripe server-side secret key | `sk_test_...` |
| `STRIPE_PUBLISHABLE_KEY` | Stripe publishable key (referenced in env examples) | `pk_test_...` |
| `STRIPE_WEBHOOK_SECRET` | Stripe webhook signing secret (primary env name checked) | `whsec_...` |
| `WEBHOOK_ENDPOINT_SECRET` | Stripe webhook signing secret fallback alias | `whsec_...` |
| `CONTACT_EMAIL` | Recipient email for stored contact form inquiries | `support@yourdomain.com` |
| `SMTP_SERVICE` | Nodemailer transport service name (defaults to `gmail`) | `gmail` |
| `SMTP_USER` / `GMAIL_USER` | SMTP account username for outgoing contact emails | `notifications@yourdomain.com` |
| `SMTP_PASS` / `GMAIL_APP_PASSWORD` | SMTP password / app password | `<your_app_password>` |
| `ALLOW_PROD_SEED` | Explicit override flag required to run `seedCourses.js` in production | `false` |

### Client Variables (`client/.env`)

| Variable | Description | Example |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | Backend API base URL (falls back to `window.location.origin` in prod or `http://localhost:8080` in dev) | `http://localhost:8080` |

---

## API Documentation

All API routes are mounted under `/api/v1/*` in `server/index.js`, alongside root health check endpoints (`/health`, `/api/health`, `/api/v1/health`).

### Authentication & Users (`/api/v1/user`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/user/register` | Register a new student account (admin role restricted) | Public |
| `POST` | `/api/v1/user/login` | Authenticate credentials, issue encrypted JWT cookie & token | Public |
| `GET` / `POST` | `/api/v1/user/logout` | Clear session cookie & increment `tokenVersion` if authenticated | Optional / Authenticated |
| `GET` | `/api/v1/user/profile` | Retrieve authenticated user's profile and enrolled courses | Authenticated |
| `PUT` | `/api/v1/user/profile/update` | Update name and upload avatar (`profilePhoto`) via Multer/Cloudinary | Authenticated |

### Courses & Lectures (`/api/v1/course`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/course/published-courses` | List all published courses sorted by newest | Public |
| `GET` | `/api/v1/course/search` | Search & filter published courses (`query`, `categories`, `levels`, `price`, `sort`) | Public (`optionalAuth`) |
| `GET` | `/api/v1/course` | List courses created by the logged-in instructor/admin | Instructor / Admin |
| `POST` | `/api/v1/course` | Create a new draft course | Instructor / Admin |
| `GET` | `/api/v1/course/:courseId` | Get course details by ID | Authenticated |
| `PUT` | `/api/v1/course/:courseId` | Update course metadata and optional `courseThumbnail` | Instructor / Admin (Owner or Admin) |
| `PATCH` | `/api/v1/course/:courseId` | Publish or unpublish a course | Instructor / Admin |
| `POST` | `/api/v1/course/:courseId/lecture` | Create a lecture and attach to course | Instructor / Admin |
| `GET` | `/api/v1/course/:courseId/lecture` | List lectures belonging to a course | Authenticated |
| `POST` | `/api/v1/course/:courseId/lecture/:lectureId` | Edit lecture title, video metadata, or `isPreviewFree` | Instructor / Admin |
| `GET` | `/api/v1/course/lecture/:lectureId` | Get single lecture by ID | Authenticated |
| `DELETE` | `/api/v1/course/lecture/:lectureId` | Delete lecture and remove reference from course | Instructor / Admin |

### Media Upload (`/api/v1/media`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/media/upload-video` | Upload video/media file (`file`) to Cloudinary and unlink temp file | Instructor / Admin |

### Purchases & Receipts (`/api/v1/purchase`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/purchase/checkout/create-checkout-session` | Enroll in free course or create Stripe Checkout Session | Authenticated |
| `POST` | `/api/v1/purchase/webhook` | Raw-buffer Stripe webhook handler (`checkout.session.completed`, `expired`, `payment_failed`) | Stripe HMAC Signature |
| `GET` | `/api/v1/purchase/verify-session/:sessionId` | Verify Stripe Checkout session status and finalize enrollment | Public (`optionalAuth`) |
| `GET` | `/api/v1/purchase/course/:courseId/detail-with-status` | Fetch course detail with `purchased` flag; masks paid `videoUrl` if false | Public (`optionalAuth`) |
| `GET` | `/api/v1/purchase/my-purchases` | List completed purchases for the current user | Authenticated |
| `GET` | `/api/v1/purchase/all-purchases` | List all platform purchases for analytics/audit | Instructor / Admin |
| `GET` | `/api/v1/purchase/` | Legacy alias returning completed purchases | Instructor / Admin |
| `GET` | `/api/v1/purchase/receipt/:purchaseId` | Fetch structured receipt JSON (owner, admin, or matching `session_id`) | Public (`optionalAuth` + ownership check) |
| `GET` | `/api/v1/purchase/receipt/:purchaseId/pdf` | Stream downloadable itemized PDF receipt (`pdfkit`) | Public (`optionalAuth` + ownership check) |

### Course Progress (`/api/v1/progress`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/progress/:courseId` | Retrieve lecture completion array, percentage, and assessment status | Authenticated (Enrolled / Creator / Admin) |
| `POST` | `/api/v1/progress/:courseId/lecture/:lectureId/view` | Mark a lecture as viewed and record learning streak activity | Authenticated (Enrolled / Creator / Admin) |
| `POST` | `/api/v1/progress/:courseId/complete` | Mark all lectures in a course as viewed | Authenticated (Enrolled / Creator / Admin) |
| `POST` | `/api/v1/progress/:courseId/incomplete` | Reset course lecture progress to incomplete | Authenticated (Enrolled / Creator / Admin) |

### Quizzes & Assessments (`/api/v1/quiz`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/quiz/course/:courseId` | Fetch quiz metadata, eligibility (100% progress check), and past attempts | Authenticated |
| `POST` | `/api/v1/quiz/:quizId/start` | Start or resume a timed attempt; returns sanitized questions | Authenticated |
| `POST` | `/api/v1/quiz/:quizId/submit` | Evaluate answers server-side, update streak, and issue certificate on pass | Authenticated |
| `GET` | `/api/v1/quiz/attempt/:attemptId` | Review submitted attempt with correct answers and explanations | Authenticated (Owner / Admin) |
| `GET` | `/api/v1/quiz/my-attempts/:courseId` | List current student's attempts for a course | Authenticated |
| `GET` | `/api/v1/quiz/admin/all` | List all quizzes | Instructor / Admin |
| `GET` | `/api/v1/quiz/admin/analytics/:quizId` | Get attempt analytics for a quiz | Instructor / Admin |
| `POST` | `/api/v1/quiz/admin` | Create a new quiz | Instructor / Admin |
| `PUT` / `DELETE` | `/api/v1/quiz/admin/:quizId` | Update or delete a quiz | Instructor / Admin |
| `POST` | `/api/v1/quiz/admin/:quizId/question` | Add a multiple-choice question to a quiz | Instructor / Admin |
| `PUT` / `DELETE` | `/api/v1/quiz/admin/:quizId/question/:questionId` | Edit or delete a quiz question | Instructor / Admin |

### Certificates (`/api/v1/certificate`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/certificate/verify/:identifier` | Publicly verify a credential by `certificateId` or `verificationCode` | Public |
| `GET` | `/api/v1/certificate/my-certificates` | List all certificates earned by the authenticated student | Authenticated |
| `GET` | `/api/v1/certificate/:id` | Fetch certificate metadata | Authenticated (Owner / Admin) |
| `GET` | `/api/v1/certificate/:id/pdf` | Generate and stream landscape A4 PDF certificate with QR code | Authenticated |
| `GET` | `/api/v1/certificate/admin/all` | List all issued certificates platform-wide | Instructor / Admin |

### Learning Streaks & Contact (`/api/v1/streak`, `/api/v1/contact`)

| Method | Endpoint | Description | Authentication |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/streak/my` | Get current/longest streak, weekly tracker, and next badge milestone | Authenticated |
| `GET` | `/api/v1/streak/badges` | Get all badges with earned/locked status and progress | Authenticated |
| `GET` | `/api/v1/streak/activity` | Get calendar heatmap activity data | Authenticated |
| `GET` | `/api/v1/streak/stats` | Get monthly learning activity statistics | Authenticated |
| `GET` | `/api/v1/streak/admin/analytics` | Get platform-wide student streak analytics | Instructor / Admin |
| `POST` | `/api/v1/contact/send` | Save support inquiry to MongoDB and send email notification | Public (`contactLimiter`) |
| `GET` | `/api/v1/contact/all` | View all submitted contact inquiries | Instructor / Admin |

#### Representative Request & Response Examples

**Login (`POST /api/v1/user/login`)**
```json
// Request
{
  "email": "student@example.com",
  "password": "Password123!"
}

// Response (200 OK + Set-Cookie: token=<AES-256-GCM encrypted JWT>)
{
  "success": true,
  "message": "Welcome back, Student!",
  "user": {
    "_id": "67...",
    "name": "Student",
    "email": "student@example.com",
    "role": "student",
    "isVerified": true,
    "photoURL": "",
    "enrolledCourses": []
  },
  "token": "<jwt_token>"
}
```

**Public Certificate Verification (`GET /api/v1/certificate/verify/SKILL-2026-085C227B`)**
```json
{
  "success": true,
  "valid": true,
  "message": "Official SkillStack Verified Credential",
  "certificate": {
    "certificateId": "SKILL-2026-085C227B",
    "verificationCode": "VCD-...",
    "studentName": "Student Name",
    "courseName": "HTML5 – Complete Web Structure & Semantics",
    "instructorName": "Instructor Name",
    "finalScore": 100,
    "issueDate": "2026-10-25T14:20:00.000Z"
  }
}
```

---

## Database Design

SkillStack uses **MongoDB** with **Mongoose 9.10.2** across 13 collections:

| Collection / Model | Key Fields | Constraints & Indexes |
| :--- | :--- | :--- |
| `User` | `name`, `email`, `password`, `role` (`student` \| `instructor` \| `admin`), `tokenVersion`, `enrolledCourses[]`, `photoURL` | References `Course` via `enrolledCourses` |
| `Course` | `courseTitle`, `subTitle`, `description`, `category`, `courseLevel` (`Beginner` \| `Medium` \| `Advance`), `coursePrice`, `courseThumbnail`, `lectures[]`, `enrolledStudents[]`, `creator`, `isPublished` | References `User` (`creator`, `enrolledStudents`) and `Lecture` (`lectures`) |
| `Lecture` | `lectureTitle`, `courseId`, `videoUrl`, `publicId`, `isPreviewFree` | `courseId` required ref to `Course` |
| `CoursePurchase` | `courseId`, `userId`, `amount`, `status` (`pending` \| `completed` \| `failed` \| `cancelled` \| `refunded`), `currency`, `paymentId`, `stripePaymentIntentId`, `stripeEventId`, `transactionId`, `receiptNumber`, `paidAt` | `unique` + `sparse` indexes on `transactionId` and `receiptNumber`; indexed `status`, `paymentId`, `stripePaymentIntentId`, `stripeEventId` |
| `CourseProgress` | `userId`, `courseId`, `completed`, `progressPercentage`, `courseCompleted`, `finalAssessmentPassed`, `finalAssessmentScore`, `certificateId`, `lectureProgress[]` | Compound unique index `{ userId: 1, courseId: 1 }` |
| `Quiz` | `courseId`, `title`, `type`, `duration`, `passingPercentage`, `maxAttempts`, `randomizeQuestions`, `randomizeOptions`, `questions[]`, `createdBy` | Indexed `courseId`; embedded `questionSchema` with `options[]` and `correctOptionId` |
| `QuizAttempt` | `quizId`, `courseId`, `studentId`, `attemptNumber`, `selectedQuestionIds[]`, `answers[]`, `obtainedMarks`, `percentage`, `result` (`passed` \| `failed`), `status` (`in-progress` \| `submitted` \| `auto-submitted`), `timeTaken` | Indexed `quizId`, `courseId`, `studentId` |
| `Certificate` | `certificateId`, `studentId`, `courseId`, `quizAttemptId`, `studentName`, `courseName`, `instructorName`, `finalScore`, `verificationCode`, `issueDate`, `completionDate` | Unique indexes on `certificateId` and `verificationCode`; compound unique index `{ studentId: 1, courseId: 1 }` |
| `LearningStreak` | `studentId`, `currentStreak`, `longestStreak`, `lastActivityDate` (`YYYY-MM-DD`), `streakStartDate`, `totalLearningDays` | Unique index on `studentId` |
| `LearningActivity` | `studentId`, `activityType`, `courseId`, `lessonId`, `quizId`, `date` (`YYYY-MM-DD`), `metadata` | Compound index `{ studentId: 1, date: 1 }` for calendar/heatmap queries |
| `Badge` | `badgeId`, `name`, `description`, `icon`, `category`, `requirementType`, `requirementValue`, `tier` | Unique index on `badgeId` |
| `StudentBadge` | `studentId`, `badgeId`, `badge`, `earnedAt`, `currentStreakWhenEarned` | Compound unique index `{ studentId: 1, badgeId: 1 }` |
| `Contact` | `name`, `email`, `subject`, `message`, `recipient`, `status` (`received` \| `delivered` \| `pending`) | Stores every inquiry prior to SMTP dispatch |

---

## Security Implementation

Security is implemented primarily on the backend, complemented by client-side sanitization and route guards:

- **Password Hashing**: `bcryptjs` hashes passwords with 10 salt rounds before persistence (`user.controllers.js`).
- **Encrypted Cookie & Dual-Channel JWT Auth**: `generateToken.js` signs JWTs containing `{ userId, role, tokenVersion }` (7-day expiry) and encrypts the cookie payload using **AES-256-GCM** (`httpOnly: true`, `sameSite: isProduction ? "none" : "lax"`, `secure: isProduction`). `extractAndVerifyToken` accepts both `Authorization: Bearer <token>` and decrypted `token` cookies.
- **Server-Side Session Revocation**: `logout` increments `user.tokenVersion` in MongoDB; `isAuthenticated` and `optionalAuth` reject any token whose `tokenVersion` no longer matches the database value.
- **Role-Based Access Control (RBAC) & Escalation Guard**: Public registration forces `student` role and returns `403` for unauthorized `admin`/`instructor` registration attempts unless the email matches an authorized admin address. Creator/admin routes enforce `authorizeAdmin` server-side.
- **CSRF Protection (`server/middlewares/csrf.js`)**: Sets `XSRF-TOKEN` and `httpOnly` `csrfToken` cookies, validates `Origin`/`Referer` against allowed domains for cookie-authenticated mutations, and uses `crypto.timingSafeEqual` when `X-CSRF-Token` headers are supplied.
- **Express 5 NoSQL Injection Guard (`server/middlewares/security.js`)**: `sanitizeInPlace` strips keys starting with `$`, containing `.`, or matching prototype-pollution keys (`__proto__`, `constructor`, `prototype`) directly inside `req.body`, `req.query`, and `req.params`.
- **Rate Limiting (`server/middlewares/rateLimiter.js`)**: Configures dedicated `express-rate-limit` instances across general APIs (500/15m), auth routes (250/15m), sensitive checkout/certificate routes (300/15m), media uploads (30/15m), contact forms (10/15m), and webhooks (1000/15m).
- **HTTP Security Headers**: Sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 1; mode=block`, `Referrer-Policy: strict-origin-when-cross-origin`, production `Strict-Transport-Security`, and removes `X-Powered-By`.
- **XSS Sanitization & Media Protection**: Renders course HTML descriptions through `DOMPurify.sanitize()` in `CourseDetail.jsx`. Paid lecture `videoUrl` and `publicId` fields are stripped server-side for non-enrolled users. Multer enforces an allowlist of image/video MIME types and a 50MB limit, and `safeUnlink()` guards against path traversal.
- **Automated Static Security Analysis**: `.github/workflows/codeql.yml` runs GitHub CodeQL scans on pushes/PRs to `main` and on a weekly schedule, paired with Dependabot (`dependabot.yml`).
- **Client UI Deterrence Note**: `SecurityShield.jsx` implements optional browser-level deterrence (disabling context menus, clipboard copy/cut, image dragging, and certain keystrokes outside search/form inputs). In line with standard web security engineering, these are documented strictly as UI deterrence controls rather than cryptographic or access-control boundaries.

---

## Screenshots and Demo

- **Screenshots**: UI screenshots are not currently committed in the repository. To include them, capture desktop and mobile views of the landing page, course catalog, video player, quiz runner, certificate verifier, and admin analytics dashboard, save them under `docs/screenshots/`, and reference them here.
- **Live Demo**: A production Vercel configuration (`vercel.json`) is included, and `https://skill-stack-project.vercel.app` appears in the backend CORS allowlist; however, live deployment availability has not been verified in the current local audit. Run the application locally using the [Installation and Setup](#installation-and-setup) instructions to evaluate all workflows interactively.

---

## Testing

The project uses custom Node.js integration/validation test scripts under `server/scripts/` plus ESLint and Vite build verification. All commands below were executed directly in this environment against the configured development MongoDB database and ephemeral HTTP servers.

### Running Tests and Checks

```bash
# Run the full automated validation + integration suite (41 checks)
npm test

# Run individual test suites
npm run test:seed        # Catalog schema, thumbnail files, & search validation (23 checks)
npm run test:auth        # Password hashing, JWT, RBAC, tokenVersion & receipt isolation (9 checks)
npm run test:lifecycle   # Guest search, masking, enrollment, progress, quiz, cert, streak (9 checks)

# Frontend lint & production bundle verification
npm run lint
npm run build
```

*Additional standalone scripts available for targeted manual runs*: `node server/scripts/testLifecycle.js` and `node server/scripts/testStreak.js`.

### Verified Execution Summary

| Check / Suite | Command | Verified Result | Scope Covered |
| :--- | :--- | :--- | :--- |
| **Seed Data Validation** | `npm run test:seed` | **23 / 23 Passed** | 6 categories, 34 courses (30 published / 4 draft), pricing, instructor refs, 24 local thumbnails, draft isolation |
| **Auth & Role Isolation** | `npm run test:auth` | **9 / 9 Passed** | `bcryptjs` hash check, HTTP 403 role escalation rejection, JWT issuance, `tokenVersion` logout revocation, cross-user receipt isolation, security headers |
| **Full Student Lifecycle** | `npm run test:lifecycle` | **9 / 9 Passed** | Public guest search, non-preview video URL masking, enrollment, progress tracking, server-side quiz grading, certificate issuance, public QR verify, receipt JSON, daily streak |
| **Frontend Linting** | `npm run lint` | **Passed (Exit 0)** | 0 errors, 24 warnings (mostly `react-refresh/only-export-components` and unused variable warnings) |
| **Frontend Build** | `npm run build` | **Passed (Exit 0)** | Vite production bundle built into `client/dist` in ~5s (`2,736` modules transformed) |

*Note on Test Scope*: `testFullLifecycle.js` tests enrollment via a `CoursePurchase` record in MongoDB rather than live Stripe card checkout; Stripe hosted checkout and signed webhook delivery require Stripe test-mode keys and `stripe listen` CLI forwarding to test end-to-end locally.

---

## Deployment

- **Platform Target**: **Vercel** (configured via root [`vercel.json`](vercel.json) and [`client/vercel.json`](client/vercel.json)).
- **Routing**:
  - `buildCommand`: `npm run build --prefix client` (outputs to `client/dist`).
  - `/api/(.*)` rewrites to `/api/index.js`, which connects to MongoDB via `connectDB()` and delegates to the Express 5 `App`.
  - All other paths rewrite to `/index.html` for React Router SPA navigation.
- **Serverless Adaptations**:
  - `server/index.js` skips calling `App.listen()` when `process.env.VERCEL`, `process.env.AWS_LAMBDA_FUNCTION_NAME`, or `NODE_ENV === "test"` is set.
  - `server/utils/multer.js` stores temporary uploads inside `path.join(os.tmpdir(), "skillstack_uploads")` to respect read-only serverless filesystems.
  - `server/database/db.js` caches the Mongoose connection in `global._mongoConn` across warm invocations.

---

## Performance and Engineering Decisions

1. **Global Mongoose Connection Caching & IPv4 DNS Ordering (`server/database/db.js`)**: Reuses `global._mongoConn` across serverless invocations and calls `dns.setDefaultResultOrder("ipv4first")` to avoid MongoDB Atlas replica monitor timeouts on Windows networks.
2. **Webhook Raw-Buffer Ordering (`server/index.js`)**: Mounts `POST /api/v1/purchase/webhook` with `express.raw({ type: "application/json" })` **before** `express.json()` so Stripe HMAC signature verification receives the exact unparsed byte buffer.
3. **Express 5 In-Place Request Sanitization (`server/middlewares/security.js`)**: Rewrites object properties in place (`sanitizeInPlace`) instead of reassigning `req.query`, maintaining compatibility with Express 5 read-only getters.
4. **RTK Query Tag Invalidation & Loading Timeout Guard**: `store.js` isolates 7 API slices with automatic cross-slice invalidation (e.g., completing a lecture or submitting a quiz invalidates `streakApi` tags), while `main.jsx` caps initial `useLoadUserQuery` splash blocking at 3.5 seconds so cold starts do not trap visitors on a loader.
5. **Dual Payment Reconciliation (`finalizePurchase`)**: Combines asynchronous Stripe webhooks with active client session verification using unique/sparse indexes on `transactionId` and `receiptNumber` to guarantee idempotency.

---

## Future Improvements

Based on direct inspection of the codebase, realistic next engineering steps include:

1. **Strict Production Secrets Validation**: Remove hardcoded fallback strings in `server/database/db.js`, `server/utils/generateToken.js`, and `server/controllers/coursePurchase.controller.js`, failing fast at startup when `NODE_ENV=production` lacks required env variables.
2. **Distributed Rate-Limit Store**: Replace `express-rate-limit`'s default in-memory store with Redis (or Upstash) so rate limits remain consistent across stateless Vercel serverless instances.
3. **Frontend & Browser E2E Test Coverage**: Add Vitest + React Testing Library component tests and Playwright browser E2E tests to complement the backend Node integration suite.
4. **Dependency & Bundle Optimization**: Audit and prune unused client packages (`axios`, `quill`, `react-player`, `video.js`) and split routes via `React.lazy()` / Vite manual chunks to bring the `2.5 MB` main JS bundle below Vite's 500 kB chunk warning threshold.
5. **Instructor Onboarding Approval Workflow**: Add an admin approval queue (`pending` vs `approved` instructors) so external instructors can register and await verification rather than blocking all non-whitelisted elevated registrations.

---

## Learning Outcomes and Technical Highlights

- Designing a decoupled monorepo with an Express 5 REST API adaptable to both traditional Node servers and Vercel serverless functions.
- Implementing stateless JWT authentication enhanced with encrypted `httpOnly` cookies, Bearer fallback, and database-backed `tokenVersion` revocation.
- Engineering idempotent financial state transitions with Stripe Checkout Sessions, raw-body webhook HMAC verification, and sparse unique indexes.
- Building server-authoritative assessment grading, timezone-aware streak calculations, and dynamic `pdfkit` + `qrcode` document streaming.
- Structuring normalized Redux Toolkit / RTK Query API slices with automated cache invalidation and role-guarded client routing.

---

## Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository on GitHub.
2. **Create a feature branch**:
   ```bash
   git checkout -b feat/your-feature-name
   ```
3. **Make changes and run verification**:
   ```bash
   npm run lint
   npm test
   npm run build
   ```
4. **Commit your changes**:
   ```bash
   git commit -m "feat: add concise description of your change"
   ```
5. **Push** to your fork and open a **Pull Request** against `main`.

---

## License and Author

### License
This project is licensed under the **ISC License** (declared in [`package.json`](package.json)). *(Note: no standalone `LICENSE` file is currently present in the repository root.)*

### Author
- **Name**: Sandeep Pal
- **GitHub**: [@SandeepCodes31](https://github.com/SandeepCodes31)
- **Repository**: [https://github.com/SandeepCodes31/SkillStack](https://github.com/SandeepCodes31/SkillStack)
- **LinkedIn**: `https://www.linkedin.com/in/<your-linkedin-handle>` *(placeholder — add your profile URL)*
- **Portfolio**: `https://your-portfolio-url.com` *(placeholder — add your portfolio URL)*
