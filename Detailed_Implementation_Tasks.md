# Rental Net (ኪራይ ኔት) - Master Development & Implementation Plan

This document serves as the comprehensive software development blueprint, detailing architectural decisions, security models, database schemas, business rules, step-by-step tasks, and verification plans for the Ethiopian House Rental & Sales Platform.

---

## 1. High-Level Architecture

The architecture relies on a loosely coupled **Microservices-ready Monolith** design utilizing:
- **Frontend (Web):** `Next.js` utilizing Server-Side Rendering (SSR) for fast 3G loading and SEO optimization.
- **Frontend (Mobile):** `Flutter` acting as the cross-platform native wrapper for iOS and Android.
- **Backend API:** `Node.js` with `NestJS`, chosen for its strict TypeScript decorator-based architecture, easily breakable into microservices in the future.
- **Persistent Data:** `PostgreSQL` managed via Prisma ORM.
- **Cache & Message Broker:** `Redis` to manage User Sessions, API Rate Limiting, and WebSocket scaling.
- **Storage:** `AWS S3` or a compatible object storage schema for optimized image sizes and strict 30-sec video caching.
- **Integrations:** `Chapa API` (Payments) & `AfroMessage API` (SMS Auth).

---

## 2. Project Directory Structure

```text
Rental-Net-Workspace/
├── apps/
│   ├── web/                      # Next.js App
│   │   ├── src/
│   │   │   ├── app/              # App Router (Pages: /login, /properties/[id])
│   │   │   ├── components/       # UI Components (Cards, Modals)
│   │   │   ├── hooks/            # Custom React Hooks
│   │   │   ├── services/         # Axios/Fetch API configurations
│   │   │   ├── stores/           # Zustand or Redux global state
│   │   │   ├── styles/           # Global and modular CSS
│   │   │   └── utils/            # Formatters for Birr, Date
│   ├── mobile/                   # Flutter App
│   │   ├── lib/
│   │   │   ├── core/             # Themes, Constants, Route config
│   │   │   ├── data/             # Repositories & API clients
│   │   │   ├── domain/           # Business logic & Models
│   │   │   ├── presentation/     # Screens (Auth, Home, Chat) & Widgets
│   │   │   └── main.dart         # Entry Point
│   └── api/                      # NestJS Backend
│       ├── src/
│       │   ├── modules/          
│       │   │   ├── auth/         # JWT + AfroMessage OTP Logic
│       │   │   ├── users/        # Profile & KYC management
│       │   │   ├── properties/   # CRUD + Search logic
│       │   │   ├── agreements/   # PDF Generator
│       │   │   ├── chat/         # WebSockets (Socket.IO) Setup
│       │   │   └── payments/     # Chapa Webhook Listeners
│       │   ├── common/           # Custom Guards, Interceptors, Filters
│       │   └── main.ts           # Bootstrapping
├── packages/                     # Monorepo Packages
│   ├── database/                 # Prisma Schema & Migrations
│   ├── types/                    # Shared Interface DTOs across Web/API
│   └── ui-kit/                   # (Optional) Shared design system tokens
└── docker-compose.yml            # Local Redis & DB setup
```

---

## 3. Comprehensive Database Schema Design (PostgreSQL / Prisma)

### Table: `User`
- `id`: UUID (PK)
- `phone`: String (Unique, Indexed)
- `role`: Enum [TENANT, LANDLORD, ADMIN, VERIFIED_AGENT]
- `name`: String
- `kyc_document_url`: String (Nullable)
- `kyc_status`: Enum [PENDING, VERIFIED, REJECTED]
- `created_at` / `updated_at`: DateTime

### Table: `Property`
- `id`: UUID (PK)
- `owner_id`: UUID (FK to User.id)
- `title`: String
- `description`: Text
- `type`: Enum [APARTMENT, VILLA, CONDO, COMMERCIAL, ROOM]
- `price_etb`: Decimal
- `location_woreda`: String (Indexed)
- `latitude` / `longitude`: Float
- `amenities`: JSONB (e.g., `{"water_tank": true, "generator": false}`)
- `status`: Enum [AVAILABLE, LEASED, PENDING_VERIFICATION, SUSPENDED]
- `created_at` / `updated_at`: DateTime

### Table: `Media`
- `id`: UUID (PK)
- `property_id`: UUID (FK to Property.id)
- `type`: Enum [IMAGE, VIDEO]
- `url`: String
- `is_primary`: Boolean
- `duration_seconds`: Int (Validations < 30s)

### Table: `Agreement`
- `id`: UUID (PK)
- `property_id`: UUID (FK to Property.id)
- `tenant_id`: UUID (FK to User.id)
- `status`: Enum [DRAFT, SIGNED, EXPIRED, TERMINATED]
- `document_pdf_url`: String
- `start_date` / `end_date`: DateTime

### Table: `Payment`
- `id`: UUID (PK)
- `agreement_id`: UUID (Nullable) (FK to Agreement.id)
- `user_id`: UUID (FK to User.id)
- `amount_etb`: Decimal
- `payment_type`: Enum [PLATFORM_FEE, DEPOSIT, MONTHLY_RENT]
- `gateway_tx_ref`: String (Unique, Chapa Ref)
- `status`: Enum [PENDING, SUCCESS, FAILED]

### Table: `Message`
- `id`: UUID (PK)
- `sender_id`: UUID (FK User)
- `receiver_id`: UUID (FK User)
- `content`: Text (Encrypted at rest optionally)
- `read_status`: Boolean
- `created_at`: DateTime

---

## 4. Key Business Rules

1. **Authentication Rules:** No email is strictly required; phone number format must match '+2519...' or '+2517...'. OTP code expires in 3 minutes. Maximum 3 OTP attempts per 15 minutes.
2. **Creation Constraints:** A property listing goes to `PENDING_VERIFICATION` upon creation if the landlord has a KYC status > `PENDING`. Video media strictly `< 30 seconds`.
3. **Lease Privacy:** Full property details (like exact house number/owner phone) are masked from the Guest. Unlocking mapping details requires a verified account or a gateway payment.
4. **Chat Constraints:** Users cannot share raw phone numbers within chat (Regex filter to block `09...` or `07...` patterns in messages prior to lease signing).
5. **Commissions:** Platform fees must be paid through Chapa before generating the final cryptographic PDF lease agreement.

---

## 5. Security Model

- **Data Privacy:** Passwords not used (OTP only). User tokens use JWT (short-lived 15 mins) paired with HttpOnly Refresh Cookies.
- **Data Encryption:** IDs/Passports stored in S3 with strict Bucket Policies (No public read access; accessible only via short-lived signed URLs from NestJS).
- **Network Security:** 
  - `Helmet` & `CORS` restricted to `*.rentalnet.et` and mobile app signatures.
  - `Redis Rate Limiting:` 5 requests/min on Auth endpoints, 100/min on Data endpoints.
- **Authorization:** Implementation of custom NestJS `@Roles()` Guards to ensure Tenants cannot utilize Landlord specific APIs.

---

## 6. Integration Implementation Guides

### 6.1 AfroMessage (SMS OTP) Integration Walkthrough
- **Trigger:** User submits phone number.
- **Backend Task:** NestJS generates a 6-digit random code, saves to Redis with `EX TTL 180s`.
- **Api Call:** POST to AfroMessage `https://api.afromessage.com/api/send` including API Key.
- **Verification:** User submits OTP. NestJS compares with Redis. If match, generate JWT.

### 6.2 Chapa (Payment) Integration Walkthrough
- **Trigger:** Tenant pays Deposit/Platform fee.
- **Initialization:** Backend calls Chapa `/transaction/initialize` with amount, returning a checkout URL. Mobile opens this URL in an in-app WebView or uses Chapa Native SDK.
- **Webhook Implementation:** NestJS exposes a protected POST `/payments/webhook` route that Chapa calls automatically.
- **Validation:** On webhook trigger, verify the payload hash using Chapa Secret Key, then update database `Payment.status = SUCCESS` and unlock properties.

---

## 7. Detailed Walkthrough & Software Development Tasks

The project will execute following an Agile methodology mapped over 5 core sprints.

### Phase 1: Foundation & Backend Setup
- [ ] Task 1.1: Initialize the Monorepo (TurboRepo/Nx) and configure ESLint/Prettier.
- [ ] Task 1.2: Construct `docker-compose` for local PostgreSQL and Redis mapping.
- [ ] Task 1.3: Initialize NestJS App. Setup Prisma ORM, generate schemas, and run initial migrations.
- [ ] Task 1.4: Implement global exception filters, standard response interceptors, and Winston/Pino logging.
- [ ] Task 1.5: Build `AuthModule` (OTP generation, Redis storage, AfroMessage API client).
- [ ] Task 1.6: Build JWT Strategy and `@Roles` guards for Role-based routing.

### Phase 2: Frontend Base & Application Bootstrapping
- [ ] Task 2.1: Initialize Next.js Web App with basic layouts, vanilla CSS variables (colors, typography).
- [ ] Task 2.2: Initialize Flutter App. Configure basic routing (GoRouter) and define Theme constants.
- [ ] Task 2.3: Integrate APIs in both clients: Build custom Axios interceptors (Next.js) and Dio interceptors (Flutter) to handle automatically refreshing JWT tokens.
- [ ] Task 2.4: Build the Login/OTP verification screens on Web and Mobile.

### Phase 3: Core Domain (Properties & Files)
- [ ] Task 3.1: Backend `PropertiesModule`: Implement CRUD operations and geospatial indexing (PostGIS).
- [ ] Task 3.2: Implement `Multer` locally, then hook AWS S3 SDK for file uploads. Add `ffmpeg` layer to detect & reject videos > 30s.
- [ ] Task 3.3: Web Client: Build Property Listing Dashboard for Landlords.
- [ ] Task 3.4: Flutter Client: Build the Home Map View and Advanced Filters logic connecting to `GET /properties`.

### Phase 4: Comms & Agreements
- [ ] Task 4.1: Integrate `Socket.IO` in NestJS. Map socket IDs to user IDs in Redis for clustered scaling.
- [ ] Task 4.2: Build chat interface in Flutter and Web.
- [ ] Task 4.3: Implement the PDF Generation engine (Puppeteer) in NestJS ensuring Amharic font support.

### Phase 5: Monetization & Polish
- [ ] Task 5.1: Build Chapa Initialization controllers and Webhook listeners.
- [ ] Task 5.2: Create the "Checkout" flow in the Mobile/Web UI.
- [ ] Task 5.3: Build the Admin Dashboard (Next.js Admin routes) to manually handle KYC approvals.

---

## 8. Verification & QA Plan

1. **Unit Testing (Backend):** Use `Jest` in NestJS to mock AfroMessage/Chapa dependencies to guarantee core pricing and role logic always holds.
2. **Integration Testing:** Write API tests in `Postman/Newman` or `Supertest` validating the OTP flow end-to-end.
3. **Mobile Testing:** Verify layout constraints on low resolution Android devices. Test WebView behavior during Chapa checkouts.
4. **Performance Testing:** Utilize Chrome Lighthouse for Next.js to ensure First Contentful Paint is under 1.5s. Simulate 1000 concurrent WebSockets utilizing `Artillery.io`.
5. **Security Audits:** Check S3 bucket permissions manually. Ensure Chapa webhooks fail securely when a forged hash is provided.

---

## 9. Future Extensibility Enhancements

- **Microservices Shift:** If the WebSocket traffic (chat) overwhelms HTTP traffic, the `ChatModule` can be detached into a separate Node.js service independently scaled using Redis Pub/Sub.
- **AI Recommendation:** Add an `Elasticsearch` engine to synchronize with PostgreSQL, suggesting properties based on tenant viewing history.
- **Super App Expansion:** The DB schema uses dynamic enums. Adding a 'CAR' property type makes it function for car rentals without rewriting the entire core structure. 
- **AfroMessage USSD:** In areas without 3G, future integrations can include USSD menus (`*123#`) mapped to existing NestJS controllers.
