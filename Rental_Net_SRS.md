# Software Requirements Specification (SRS)
## Ethiopian House Rental & Sales Platform (Rental Net - ኪራይ ኔት)

---

## 1. System Overview

Rental Net is a centralized web and mobile-responsive platform designed to connect property owners (landlords/sellers) directly with seekers (tenants/buyers), minimizing the need for traditional brokers. The platform facilitates transparent property listings, direct communication, secure digital lease agreements, and local payment integrations.

**Vision:** To centralize the entire rental journey—from discovery to communication, agreement, and payment—within a single trusted digital platform, eventually expanding into a super app for multiple rental domains across Africa.

### 1.1 Problem Statement
The current rental market faces critical challenges:
- High dependency on brokers leading to extra costs.
- Difficulty finding verified and suitable rental properties.
- Lack of trust due to fake listings and misinformation.
- Inefficient communication between tenants and owners.
- Uncontrolled sharing of personal contact information (privacy concerns).

---

## 2. User Roles

1. **Guest:** Unregistered user capable of browsing basic (limited) property listings.
2. **Tenant/Buyer:** Registered user looking to rent or buy a property.
3. **Landlord/Seller:** Registered user listing properties for rent or sale.
4. **Admin:** Platform owner resolving disputes, approving verified listings/KYC, monitoring the system, and generating reports.
5. **Verified Agent (Optional):** Formalized, rated broker using the platform transparently while adhering to rules.

---

## 3. High-Level System Architecture

The ecosystem relies on a robust Application Gateway orchestrating the Flutter and Next.js clients against a structured PostgreSQL database. 

```mermaid
graph TD
    Client_Flutter["📱 Flutter Mobile App<br/>(iOS & Android)"]
    Client_Web["💻 Next.js Web App<br/>(PWA & Sub-Admin Dashboard)"]
    
    API_Gateway["⚙️ NestJS API Service<br/>(REST API & WebSockets)"]
    
    DB_Postgres[("🐘 PostgreSQL<br/>(Primary Data Source)")]
    Cache_Redis[("⚡ Redis<br/>(Auth/Session Cache & OTP Rate Limit)")]
    Storage_S3["☁️ Cloud Storage (AWS S3)<br/>(Images, IDs & Short Videos)"]
    
    Ext_Chapa["💳 Chapa Payment API<br/>(Telebirr/CBE Birr Aggregator)"]
    Ext_Afro["📨 AfroMessage API<br/>(SMS OTP Delivery)"]
    Ext_Map["🗺️ Mapbox / Google Maps<br/>(Geospatial Engine)"]

    Client_Flutter --> |HTTPS / WSS| API_Gateway
    Client_Web --> |HTTPS / WSS| API_Gateway
    
    API_Gateway --> |CRUD Operations| DB_Postgres
    API_Gateway --> |State Management| Cache_Redis
    API_Gateway --> |Media Transfer| Storage_S3
    
    API_Gateway --> |Payment Handlers| Ext_Chapa
    API_Gateway --> |Trigger SMS| Ext_Afro
    Client_Flutter --> |Native Maps Lookup| Ext_Map
    Client_Web --> |JS Maps Lookup| Ext_Map
```

---

## 4. Module Breakdown & Phases

The system will be released iteratively based on the following module roadmap:

### Phase 1: MVP & Core Foundation
- **User Authentication Module:** Phone-Based registration utilizing **AfroMessage** for OTP delivery. Role schemas (Tenant/Landlord).
- **Property Management Module:** Upload properties with mandatory filters (Type, Location, Price). Media uploads with strict limit rules (e.g., videos capped at 30 seconds). KYC verification queue.
- **Search & Discovery Module:** Basic map integration and advanced search filtering (Price, Beds, Water-Tank availability, etc.).

### Phase 2: Communication & Booking Connect
- **In-App Messaging Module:** Direct live chat system preventing exposure of private phone numbers utilizing WebSockets.
- **Calendar & Viewing Module:** Schedule physical/virtual viewings.
- **Lease Agreement Module:** Digital standard lease templates enforceable by an e-signature interface.

### Phase 3: Monetization & Trust Guarantee
- **Payments Module:** Integration natively with **Chapa** for deposits, subscription plans, platform fees, and potentially monthly rent settlements.
- **Reputation Module:** Rating and review mechanism tied to verified transactions.
- **Admin Insight Module:** Generative reports, monitoring dashboards, dispute handling tools.

---

## 5. System Database Design (ERD)

The relational architecture ensures transactions, properties, and users are strictly linked.

```mermaid
erDiagram
    USERS {
        uuid id PK
        string phone_number
        string role
        boolean is_verified
        string full_name
        timestamp created_at
    }
    
    PROPERTIES {
        uuid id PK
        uuid owner_id FK
        string property_type
        float price_etb
        string wereda_location
        string status
        boolean is_verified
    }
    
    MEDIA {
        uuid id PK
        uuid property_id FK
        string type
        string url
        integer duration_limit
    }
    
    AGREEMENTS {
        uuid id PK
        uuid property_id FK
        uuid tenant_id FK
        string status
        date lease_start_date
        date lease_end_date
    }
    
    PAYMENTS {
        uuid id PK
        uuid agreement_id FK
        uuid user_id FK
        float amount_etb
        string status
        string chapa_tx_ref
    }
    
    MESSAGES {
        uuid id PK
        uuid sender_id FK
        uuid receiver_id FK
        string text_content
        datetime sent_at
    }

    USERS ||--o{ PROPERTIES : "owns/manages"
    PROPERTIES ||--o{ MEDIA : "contains (Image/Video)"
    USERS ||--o{ AGREEMENTS : "signs as tenant"
    PROPERTIES ||--o{ AGREEMENTS : "operates under"
    AGREEMENTS ||--o{ PAYMENTS : "monetizes via"
    USERS ||--o{ MESSAGES : "sends"
    USERS ||--o{ MESSAGES : "receives"
```

---

## 6. Standard Monorepo Folder Structure

Organized cleanly to manage both Web, Mobile, and API concurrently.

```text
Rental-Net/
├── apps/
│   ├── web/                      # Next.js Web Application (Admin & Users)
│   │   ├── src/
│   │   │   ├── app/              # Next.js App Router (Pages & Routes)
│   │   │   ├── components/       # Reusable Vanilla UI Components
│   │   │   ├── styles/           # Vanilla CSS (index.css / Glassmorphism)
│   │   │   └── lib/              # Client-Side Utils & Store
│   │   └── package.json
│   │
│   ├── mobile/                   # Flutter Mobile Application
│   │   ├── lib/
│   │   │   ├── screens/          # Application Screens (Auth, Search, Chat)
│   │   │   ├── widgets/          # Reusable Native UI Components
│   │   │   ├── services/         # API HTTP Handlers & WebSockets
│   │   │   └── models/           # Dart Data Models
│   │   └── pubspec.yaml
│   │
│   └── api/                      # NestJS Backend API Service
│       ├── src/
│       │   ├── auth/             # Logic for AfroMessage OTP verification
│       │   ├── users/            # KYC Data & Profiles
│       │   ├── properties/       # Property CRUD & Limits
│       │   ├── chat/             # Socket.IO Gateway 
│       │   └── payments/         # Chapa Integration Controller
│       └── package.json
│
├── packages/                     # Monorepo Shared Libraries
│   ├── db/                       # Prisma Schema (PostgreSQL mapping)
│   └── types/                    # Shared DTOs and Interfaces
│
├── .env.example
├── README.md
└── package.json                  # Root Monorepo configuration
```

---

## 7. Functional Requirements Details

- **FR-1**: Phone-Based Registration & Role Switching. Support for Safaricom/EthioTelecom OTP.
- **FR-2**: Landlord Property creation with mandatory mapping of Type, Woreda, Price, and structured Multimedia capabilities heavily restricted by short video limits.
- **FR-3**: Advanced map-based tenant filtering and system notification alerts.
- **FR-4**: Secure real-time WebSocket communication and legally binding generic digital lease generation natively stored on the platform.
- **FR-5**: Platform-wide transaction enforcement orchestrated by the Chapa Payment API.

## 8. Non-Functional Requirements Details

- **NFR-1**: Multilingual UI (Amharic & English), ensuring a seamless Mobile-First responsive experience with low-bandwidth 3G considerations.
- **NFR-2**: Target Core Web Vitals resulting in sub-3-second load times optimizing AWS/Cloudinary CDN distribution for media.
- **NFR-3**: Encryption at rest (PostgreSQL) and in transit (HTTPS), utilizing Redis to protect against brute-force login attacks.

---
**End of Document**
