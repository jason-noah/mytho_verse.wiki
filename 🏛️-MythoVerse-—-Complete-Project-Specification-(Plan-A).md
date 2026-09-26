# 🏛️ MythoVerse — Complete Project Specification (Plan A)

**Version:** 1.0  
**Date:** September 26, 2026  
**Author:** Kanooru Noah Jason  
**Project Type:** Full-Stack Microservices Web Application  

---

## Table of Contents

1. [Project Summary](#1-project-summary)
2. [What Is MythoVerse About?](#2-what-is-mythoverse-about)
3. [Development Environment Setup](#3-development-environment-setup)
4. [Technology Stack](#4-technology-stack)
5. [Backend Architecture](#5-backend-architecture)
6. [Database Design](#6-database-design)
7. [API Endpoints](#7-api-endpoints)
8. [Frontend — Pages, UI & User Interactions](#8-frontend--pages-ui--user-interactions)
9. [User Flows — What Happens When You Click](#9-user-flows--what-happens-when-you-click)
10. [Kafka Event Flows](#10-kafka-event-flows)
11. [Authentication & Authorization](#11-authentication--authorization)
12. [API Testing with Karate](#12-api-testing-with-karate)
13. [Build Phases & Timeline](#13-build-phases--timeline)
14. [Resume Skills Covered](#14-resume-skills-covered)

---

## 1. Project Summary

**MythoVerse** is a full-stack mythology and folklore knowledge platform built with microservices architecture. Users can explore myths, gods, and legends from ancient civilizations around the world — discover connections between pantheons, rate and review entries, contribute new content, and discuss mythology with a community.

**Why this project exists:**
- To demonstrate real-world microservices skills (not just CRUD)
- To re-learn Angular, HTML, CSS, and Bootstrap hands-on
- To build a portfolio project that stands out from generic todo/e-commerce apps
- To combine a personal passion (mythology) with professional skills
- To cost exactly ₹0 — no paid services required

---

## 2. What Is MythoVerse About?

### The Core Idea

Imagine a Wikipedia-style platform, but exclusively for mythology — beautifully designed, community-driven, and built with enterprise-grade architecture.

### What Content Does It Display?

| Content Type | What It Is | Example |
|---|---|---|
| **Civilizations** | Ancient cultures with mythological traditions | Greek, Norse, Egyptian, Roman, Hindu, Japanese, Celtic |
| **Deities** | Gods, goddesses, and divine beings | Zeus, Odin, Ra, Vishnu, Amaterasu |
| **Myths** | Stories, legends, and tales | The Twelve Labours of Heracles, Ragnarök, The Churning of the Ocean |
| **Artifacts** | Legendary weapons, items, and objects | Mjolnir (Thor's Hammer), Aegis (Zeus's Shield), Excalibur |
| **Connections** | Cross-pantheon parallels between deities | Zeus (Greek) ↔ Jupiter (Roman) ↔ Thor (Norse) — all sky/thunder gods |
| **Reviews** | User ratings and written reviews | "The myth of Prometheus is one of the most thought-provoking..." ⭐⭐⭐⭐⭐ |
| **Discussions** | Community forum threads | "Who would win: Zeus vs Odin?" |

### When Is Content Displayed?

| Trigger | What Gets Displayed |
|---|---|
| User opens the homepage | Hero banner + search bar + civilization cards + featured/top-rated myths |
| User clicks a civilization card | That civilization's page: pantheon tree, myths list, artifacts list |
| User clicks a deity name | Deity profile: attributes, associated myths, cross-pantheon connections, reviews, discussions |
| User clicks a myth title | Full myth reader: story text, associated deities, civilization tag, rating |
| User types in the search bar | Live search results across all content types (debounced, fires after 300ms pause) |
| User clicks "Contribute" | Multi-step form to submit a new myth or deity (requires login) |
| User clicks "Login" | Login/register modal with form validation |
| User submits a rating | Star rating saved → Kafka event published → aggregate score updated |
| User posts a discussion | Thread created → Kafka event published → activity feed updated |

---

## 3. Development Environment Setup

### Installed Tools

| # | Tool | Version | Purpose | Install Command Used |
|---|---|---|---|---|
| 1 | **Java 17 (OpenJDK)** | 17.0.20.1 | Backend services runtime | `winget install Microsoft.OpenJDK.17` |
| 2 | **Apache Maven** | 3.9.16 | Build & dependency management | Manual download to `C:\Users\MYPC\tools\apache-maven-3.9.16` |
| 3 | **Node.js** | v20.16.0 | Angular frontend runtime | Pre-installed |
| 4 | **npm** | 10.8.2 | JavaScript package manager | Pre-installed (comes with Node.js) |
| 5 | **Angular CLI** | 19.2.27 | Frontend scaffolding & dev server | `npm install -g @angular/cli` |
| 6 | **Git** | 2.53.0 | Version control | Pre-installed |

### Deferred Tool

| Tool | Purpose | Why Deferred | When Needed |
|---|---|---|---|
| **Docker Desktop** | Run PostgreSQL + Kafka in containers | Not needed during development (using H2 in-memory DB) | When deploying or testing with real PostgreSQL/Kafka |

### Environment Variables Set

| Variable | Value |
|---|---|
| `JAVA_HOME` | `C:\Program Files\Microsoft\jdk-17.0.20.101-hotspot` |
| `MAVEN_HOME` | `C:\Users\MYPC\tools\apache-maven-3.9.16` |
| `PATH` (additions) | `%JAVA_HOME%\bin` and `%MAVEN_HOME%\bin` |

### Project Location

```
C:\Users\MYPC\.gemini\antigravity\scratch\mythoverse\
```

---

## 4. Technology Stack

### Backend Technologies

| Technology | Version | Role in Project |
|---|---|---|
| **Java** | 17 | Programming language for all backend services |
| **Spring Boot** | 3.2.5 | Framework for building each microservice |
| **Spring Cloud** | 2023.0.1 | Microservices infrastructure (gateway, discovery, config) |
| **Spring Cloud Gateway** | — | API Gateway — single entry point for all frontend requests |
| **Netflix Eureka** | — | Service Discovery — services find each other dynamically |
| **Spring Cloud Config** | — | Centralized configuration for all services |
| **Spring Data JPA** | — | Database access layer (ORM) |
| **Spring Security + JWT** | — | Authentication and authorization |
| **Apache Kafka** | — | Asynchronous event messaging between services |
| **OpenFeign** | — | Declarative HTTP client for inter-service calls |
| **H2 Database** | — | In-memory database for development (no Docker needed) |
| **PostgreSQL** | 16 | Production database (when Docker is available) |
| **Lombok** | — | Reduces Java boilerplate (getters, setters, builders) |
| **Karate Framework** | — | API test automation |
| **Springdoc OpenAPI** | — | Auto-generated Swagger API documentation |

### Frontend Technologies

| Technology | Version | Role in Project |
|---|---|---|
| **Angular** | 19 | Single Page Application framework |
| **TypeScript** | — | Type-safe JavaScript |
| **Bootstrap 5** | — | Responsive CSS framework (grid, cards, modals, navbars) |
| **RxJS** | — | Reactive programming for HTTP calls, search, event streams |
| **Angular Router** | — | Client-side page navigation |
| **Angular Reactive Forms** | — | Complex form validation (login, register, contribute) |
| **HttpClient + Interceptors** | — | API communication with JWT token injection |

### DevOps & Tooling

| Technology | Role | Cost |
|---|---|---|
| **Git + GitHub** | Version control + remote repository | Free |
| **GitHub Actions** | CI/CD pipeline (auto build + test) | Free (2000 min/month) |
| **GitHub Projects** | Kanban board, work items, sprints | Free |
| **Maven** | Multi-module build system | Free |
| **Docker + Docker Compose** | Containerization (deferred) | Free |

---

## 5. Backend Architecture

### Microservices Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Angular)                        │
│                        http://localhost:4200                      │
└──────────────────────────────┬───────────────────────────────────┘
                               │ HTTP
                               ▼
┌──────────────────────────────────────────────────────────────────┐
│                     API GATEWAY (Port 8080)                       │
│              Routes requests to correct microservice              │
└──┬──────────┬──────────┬──────────┬──────────┬──────────────────┘
   │          │          │          │          │
   ▼          ▼          ▼          ▼          ▼
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│Myth  │ │User  │ │Review│ │Disc. │ │Search│
│Svc   │ │Svc   │ │Svc   │ │Svc   │ │Svc   │
│:8081 │ │:8082 │ │:8083 │ │:8084 │ │:8085 │
└──┬───┘ └──┬───┘ └──┬───┘ └──┬───┘ └──────┘
   │        │        │        │         ▲
   ▼        ▼        ▼        ▼         │
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐    │
│myth  │ │user  │ │review│ │disc. │    │
│_db   │ │_db   │ │_db   │ │_db   │    │
└──────┘ └──────┘ └──────┘ └──────┘    │
   │        │        │        │         │
   └────────┴────────┴────────┘         │
                │  Kafka Events         │
                └───────────────────────┘
```

### Service Responsibilities

#### 1. Eureka Server (Port 8761)
- **What:** Service registry
- **Why:** All microservices register here so they can discover each other without hardcoded URLs
- **No database, no business logic** — pure infrastructure

#### 2. Config Server (Port 8888)
- **What:** Centralized configuration store
- **Why:** All service configs (ports, DB connections, Kafka settings) in one place
- **Reads from:** `config-server/src/main/resources/configurations/` directory

#### 3. API Gateway (Port 8080)
- **What:** Single entry point for the frontend
- **Why:** Frontend only talks to one URL (localhost:8080), gateway routes to correct service
- **Routes:**

| Frontend calls... | Gateway routes to... |
|---|---|
| `/api/myths/**`, `/api/deities/**`, `/api/civilizations/**`, `/api/artifacts/**` | mythology-service (8081) |
| `/api/auth/**`, `/api/users/**` | user-service (8082) |
| `/api/reviews/**`, `/api/ratings/**` | review-service (8083) |
| `/api/discussions/**` | discussion-service (8084) |
| `/api/search/**` | search-service (8085) |

#### 4. Mythology Service (Port 8081) — THE CORE
- **What:** Manages all mythology content
- **Database:** mythology_db
- **Entities:** Civilization, Deity, Myth, Artifact, Connection
- **Key feature:** Cross-pantheon connection graph (Zeus ↔ Jupiter ↔ Thor)

#### 5. User Service (Port 8082)
- **What:** Authentication, user profiles, bookmarks
- **Database:** user_db
- **Entities:** User, UserProfile, Bookmark
- **Key feature:** JWT token generation, role-based access

#### 6. Review & Rating Service (Port 8083)
- **What:** Community ratings and reviews for mythology entries
- **Database:** review_db
- **Entities:** Review, Rating
- **Key feature:** Aggregate score calculation, Feign Client calls to Mythology Service
- **Kafka:** Publishes `REVIEW_CREATED` events

#### 7. Discussion Service (Port 8084)
- **What:** Forum-style threaded discussions
- **Database:** discussion_db
- **Entities:** Discussion, Reply
- **Key feature:** Nested replies, upvote/downvote
- **Kafka:** Publishes `DISCUSSION_CREATED` events

#### 8. Search Service (Port 8085)
- **What:** Cross-service search and discovery
- **No database** — consumes Kafka events to build search index in memory
- **Key feature:** Full-text search across all content types

---

## 6. Database Design

### Mythology Service Database (mythology_db)

**Civilization Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| name | VARCHAR(100) | e.g., "Greek", "Norse" |
| description | TEXT | Overview of the civilization |
| region | VARCHAR(100) | Geographic region |
| era | VARCHAR(100) | Time period |
| image_url | VARCHAR(500) | Representative image |
| created_at | TIMESTAMP | Creation timestamp |

**Deity Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| name | VARCHAR(100) | e.g., "Zeus", "Odin" |
| title | VARCHAR(200) | e.g., "King of the Gods" |
| description | TEXT | Full description |
| domain | VARCHAR(200) | e.g., "Sky, Thunder, Lightning" |
| symbols | VARCHAR(300) | e.g., "Thunderbolt, Eagle, Oak" |
| civilization_id | BIGINT (FK) | Links to Civilization |
| image_url | VARCHAR(500) | Deity image |
| average_rating | DOUBLE | Aggregate community rating |
| created_at | TIMESTAMP | Creation timestamp |

**Myth Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| title | VARCHAR(200) | e.g., "The Twelve Labours of Heracles" |
| content | TEXT | Full myth text |
| summary | VARCHAR(500) | Brief summary for cards |
| civilization_id | BIGINT (FK) | Links to Civilization |
| theme | VARCHAR(100) | e.g., "Heroism", "Creation", "Tragedy" |
| average_rating | DOUBLE | Aggregate community rating |
| created_at | TIMESTAMP | Creation timestamp |

**Artifact Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| name | VARCHAR(100) | e.g., "Mjolnir" |
| description | TEXT | Full description |
| powers | VARCHAR(300) | e.g., "Controls thunder and lightning" |
| deity_id | BIGINT (FK) | Owner deity |
| civilization_id | BIGINT (FK) | Links to Civilization |
| image_url | VARCHAR(500) | Artifact image |

**Connection Table (Cross-Pantheon Links)**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| deity_id_1 | BIGINT (FK) | First deity |
| deity_id_2 | BIGINT (FK) | Second deity |
| connection_type | VARCHAR(50) | e.g., "PARALLEL", "EQUIVALENT", "INSPIRED_BY" |
| description | TEXT | Why they're connected |

**Myth_Deity Join Table**
| Column | Type | Description |
|---|---|---|
| myth_id | BIGINT (FK) | Myth reference |
| deity_id | BIGINT (FK) | Deity reference |

### User Service Database (user_db)

**User Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| username | VARCHAR(50) | Unique username |
| email | VARCHAR(100) | Unique email |
| password | VARCHAR(200) | BCrypt hashed password |
| role | VARCHAR(20) | USER, CONTRIBUTOR, or ADMIN |
| created_at | TIMESTAMP | Registration date |

**Bookmark Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| user_id | BIGINT (FK) | User who bookmarked |
| entity_type | VARCHAR(20) | DEITY, MYTH, or ARTIFACT |
| entity_id | BIGINT | ID of the bookmarked entity |
| created_at | TIMESTAMP | When bookmarked |

### Review Service Database (review_db)

**Review Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| user_id | BIGINT | Author's user ID |
| username | VARCHAR(50) | Author's username (denormalized for display) |
| entity_type | VARCHAR(20) | DEITY, MYTH, or ARTIFACT |
| entity_id | BIGINT | ID of the reviewed entity |
| rating | INT | 1 to 5 stars |
| title | VARCHAR(200) | Review title |
| content | TEXT | Review body |
| created_at | TIMESTAMP | When posted |

### Discussion Service Database (discussion_db)

**Discussion Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| title | VARCHAR(200) | Thread title |
| content | TEXT | Opening post body |
| user_id | BIGINT | Author's user ID |
| username | VARCHAR(50) | Author's username |
| entity_type | VARCHAR(20) | DEITY, MYTH, or GENERAL |
| entity_id | BIGINT | Related entity ID (nullable for GENERAL) |
| upvotes | INT | Upvote count |
| downvotes | INT | Downvote count |
| created_at | TIMESTAMP | When posted |

**Reply Table**
| Column | Type | Description |
|---|---|---|
| id | BIGINT (PK) | Auto-generated ID |
| discussion_id | BIGINT (FK) | Parent discussion |
| parent_reply_id | BIGINT (FK, nullable) | For nested replies |
| content | TEXT | Reply body |
| user_id | BIGINT | Author's user ID |
| username | VARCHAR(50) | Author's username |
| upvotes | INT | Upvote count |
| created_at | TIMESTAMP | When posted |

---

## 7. API Endpoints

### Mythology Service (Port 8081)

**Civilizations**
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/civilizations` | List all civilizations | No |
| GET | `/api/civilizations/{id}` | Get civilization details | No |
| GET | `/api/civilizations/{id}/deities` | Get all deities of a civilization | No |
| GET | `/api/civilizations/{id}/myths` | Get all myths of a civilization | No |
| POST | `/api/civilizations` | Create a civilization | ADMIN |

**Deities**
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/deities` | List deities (paginated, filterable) | No |
| GET | `/api/deities/{id}` | Get deity details | No |
| GET | `/api/deities/{id}/connections` | Get cross-pantheon parallels | No |
| GET | `/api/deities/{id}/myths` | Get associated myths | No |
| GET | `/api/deities/{id}/artifacts` | Get deity's artifacts | No |
| POST | `/api/deities` | Create a deity | CONTRIBUTOR+ |
| PUT | `/api/deities/{id}` | Update a deity | CONTRIBUTOR+ |

**Myths**
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/myths` | List myths (paginated, sortable) | No |
| GET | `/api/myths/{id}` | Get full myth content | No |
| GET | `/api/myths/featured` | Get top-rated/featured myths | No |
| POST | `/api/myths` | Create a myth | CONTRIBUTOR+ |
| PUT | `/api/myths/{id}` | Update a myth | CONTRIBUTOR+ |

**Artifacts**
| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/artifacts` | List artifacts | No |
| GET | `/api/artifacts/{id}` | Get artifact details | No |
| POST | `/api/artifacts` | Create an artifact | CONTRIBUTOR+ |

**Query Parameters for GET lists:**
- `page` — Page number (default: 0)
- `size` — Items per page (default: 10)
- `sort` — Sort field (e.g., `name,asc` or `averageRating,desc`)
- `civilization` — Filter by civilization name
- `theme` — Filter myths by theme (Heroism, Creation, Tragedy, etc.)

### User Service (Port 8082)

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| POST | `/api/auth/register` | Register new account | No |
| POST | `/api/auth/login` | Login → returns JWT token | No |
| GET | `/api/users/me` | Get current user's profile | USER+ |
| PUT | `/api/users/me` | Update profile | USER+ |
| GET | `/api/users/me/bookmarks` | Get user's bookmarks | USER+ |
| POST | `/api/users/me/bookmarks` | Add a bookmark | USER+ |
| DELETE | `/api/users/me/bookmarks/{id}` | Remove a bookmark | USER+ |

### Review Service (Port 8083)

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/reviews` | List reviews (filtered by entity) | No |
| GET | `/api/reviews/{id}` | Get a specific review | No |
| POST | `/api/reviews` | Submit a review (+ star rating) | USER+ |
| PUT | `/api/reviews/{id}` | Edit own review | Owner only |
| DELETE | `/api/reviews/{id}` | Delete own review | Owner only |
| GET | `/api/ratings/average` | Get average rating for an entity | No |

**Query Parameters:**
- `entityType` — DEITY, MYTH, or ARTIFACT
- `entityId` — The entity's ID

### Discussion Service (Port 8084)

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/discussions` | List discussions (filtered by entity) | No |
| GET | `/api/discussions/{id}` | Get discussion with replies | No |
| POST | `/api/discussions` | Start a new discussion | USER+ |
| POST | `/api/discussions/{id}/replies` | Reply to a discussion | USER+ |
| PUT | `/api/discussions/{id}/vote` | Upvote or downvote | USER+ |

### Search Service (Port 8085)

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| GET | `/api/search?q={query}` | Search across all content | No |
| GET | `/api/search/trending` | Get trending content | No |

---

## 8. Frontend — Pages, UI & User Interactions

### Page 1: HOME (`/`)

**What you see:**
- **Navigation bar** (top): MythoVerse logo, Home, Explore, Civilizations, Contribute, Login/Profile
- **Hero section**: Large background image with ancient mythology art, title "MythoVerse — Explore the Legends", subtitle, and a prominent search bar
- **Civilization cards row**: 6-8 horizontal scrollable cards (Greek, Norse, Egyptian, Roman, Hindu, Japanese) with icons and names
- **Featured Myths section**: 3-column grid of myth cards showing title, civilization tag, star rating, brief summary, and a thumbnail

**What happens on this page:**
| User Action | What Happens |
|---|---|
| Types in search bar | After 300ms pause (debounce), calls Search Service → displays dropdown with results |
| Clicks search result | Navigates to that deity/myth/artifact page |
| Clicks a civilization card | Navigates to `/civilizations/{id}` |
| Clicks a myth card | Navigates to `/myths/{id}` |
| Clicks "Login" | Opens login/register form |
| Scrolls down | Infinite scroll or "Load more" for additional featured myths |

**API calls on page load:**
1. `GET /api/civilizations` → civilization cards
2. `GET /api/myths/featured?size=6` → featured myths grid

---

### Page 2: CIVILIZATION DETAIL (`/civilizations/{id}`)

**What you see:**
- **Banner** with civilization image, name, description, era, and region
- **Tabs**: Pantheon | Myths | Artifacts
- **Pantheon tab** (default): Grid of deity cards with name, title, domain, and rating
- **Myths tab**: List of myths from this civilization with summary and rating
- **Artifacts tab**: Grid of artifact cards with name, description, and owner deity

**User interactions:**
| User Action | What Happens |
|---|---|
| Clicks "Pantheon" tab | Shows deity cards grid (loaded from API) |
| Clicks "Myths" tab | Shows myth list (loaded from API) |
| Clicks "Artifacts" tab | Shows artifact cards (loaded from API) |
| Clicks a deity card | Navigates to `/deities/{id}` |
| Clicks a myth card | Navigates to `/myths/{id}` |
| Uses filter dropdown | Filters deities by domain, or myths by theme |
| Uses sort dropdown | Sorts by name, rating, or date |

**API calls:**
1. `GET /api/civilizations/{id}` → banner data
2. `GET /api/civilizations/{id}/deities?page=0&size=12` → deity cards
3. `GET /api/civilizations/{id}/myths?page=0&size=10` → myth list
4. `GET /api/civilizations/{id}/artifacts` → artifact cards (lazy loaded on tab click)

---

### Page 3: DEITY PROFILE (`/deities/{id}`)

**What you see:**
- **Header**: Deity image banner, name ("ZEUS"), title ("King of the Gods"), civilization badge
- **Left sidebar**: Attributes panel — Civilization, Domain, Symbols, Consort, Parents, Offspring
- **Main content tabs**: Overview | Mythology | Community
  - **Overview**: Description text + artifact cards
  - **Mythology**: List of associated myths with thumbnails
  - **Community**: Reviews + discussions side by side
- **Right panel**: Cross-Pantheon Connections — visual network showing parallels (Zeus → Jupiter, Thor, Indra)
- **Related Deities**: Small cards at bottom (Poseidon, Hades, Athena)

**User interactions:**
| User Action | What Happens |
|---|---|
| Clicks "Mythology" tab | Shows list of myths featuring this deity |
| Clicks "Community" tab | Shows reviews + discussions for this deity |
| Clicks a connection node (e.g., "Jupiter") | Navigates to Jupiter's deity page |
| Clicks "Write a Review" | Opens review form (requires login) |
| Submits a review (1-5 stars + text) | POST review → Kafka event → rating recalculated |
| Clicks "Start Discussion" | Opens discussion form (requires login) |
| Clicks a myth in the list | Navigates to `/myths/{id}` |
| Clicks bookmark icon ♡ | Adds deity to user's bookmarks (requires login) |

**API calls:**
1. `GET /api/deities/{id}` → deity data + attributes
2. `GET /api/deities/{id}/connections` → cross-pantheon graph data
3. `GET /api/deities/{id}/myths` → associated myths
4. `GET /api/deities/{id}/artifacts` → deity's artifacts
5. `GET /api/reviews?entityType=DEITY&entityId={id}` → reviews
6. `GET /api/discussions?entityType=DEITY&entityId={id}` → discussions

---

### Page 4: MYTH READER (`/myths/{id}`)

**What you see:**
- **Header**: Myth title, civilization badge, theme tag, star rating
- **Main content**: Full myth text (rich formatted, paragraphs)
- **Sidebar**: Associated deities (clickable cards), related myths, artifact mentions
- **Bottom**: Review section + discussion section

**User interactions:**
| User Action | What Happens |
|---|---|
| Reads the myth content | Scrollable long-form text |
| Clicks a deity name in sidebar | Navigates to deity profile |
| Clicks "Rate this myth" | Star rating widget appears (1-5), submits on click |
| Clicks "Write a Review" | Review form expands below |
| Clicks "Discuss" | Navigates to or expands discussion panel |

**API calls:**
1. `GET /api/myths/{id}` → full myth content
2. `GET /api/reviews?entityType=MYTH&entityId={id}` → reviews
3. `GET /api/discussions?entityType=MYTH&entityId={id}` → discussions

---

### Page 5: EXPLORE (`/explore`)

**What you see:**
- **Filter bar**: Dropdowns for Civilization, Theme, Sort By, and a search input
- **Results grid**: Paginated cards showing mixed content (deities, myths, artifacts)
- **Pagination**: Page numbers or "Load More" button at bottom

**User interactions:**
| User Action | What Happens |
|---|---|
| Selects "Norse" from Civilization dropdown | Filters results to Norse content only |
| Selects "Creation" from Theme dropdown | Filters to creation myths |
| Selects "Highest Rated" from Sort | Re-sorts results by average_rating DESC |
| Types in search box | Live filtering (debounced 300ms) |
| Clicks a result card | Navigates to that entity's detail page |
| Clicks page 2, 3, etc. | Loads next page of results |

**API calls:**
1. `GET /api/search?q={query}&civilization={civ}&theme={theme}&sort={sort}&page={page}` → search results

---

### Page 6: LOGIN / REGISTER (`/login`)

**What you see:**
- **Two-tab form**: Login | Register
- **Login tab**: Email + Password fields + "Login" button + "Forgot password?" link
- **Register tab**: Username + Email + Password + Confirm Password + "Register" button
- All fields have **real-time validation** with error messages

**Form validation rules (Angular Reactive Forms):**
| Field | Validations | Error Messages |
|---|---|---|
| Username | Required, 3-20 chars, alphanumeric only | "Username is required", "Must be 3-20 characters" |
| Email | Required, valid email format | "Email is required", "Invalid email format" |
| Password | Required, min 8 chars, 1 uppercase, 1 number | "Password is required", "Must be at least 8 characters" |
| Confirm Password | Must match Password | "Passwords don't match" |

**User interactions:**
| User Action | What Happens |
|---|---|
| Fills form with valid data + clicks "Register" | POST `/api/auth/register` → success → auto-login → redirect to home |
| Fills login form + clicks "Login" | POST `/api/auth/login` → receives JWT token → stored in localStorage → redirect |
| Types invalid email | Red border + "Invalid email format" appears instantly |
| Submits empty form | All required fields highlight red with error messages |
| Login with wrong password | Error toast: "Invalid email or password" |

---

### Page 7: USER PROFILE (`/profile`)

**What you see:**
- **Profile header**: Username, email, role badge (USER/CONTRIBUTOR/ADMIN), join date
- **Tabs**: Bookmarks | My Reviews | My Contributions | Settings
- **Bookmarks tab**: Grid of bookmarked deities/myths/artifacts
- **My Reviews tab**: List of reviews the user has posted
- **My Contributions tab**: Myths/deities the user has contributed
- **Settings tab**: Edit profile, change password, dark/light mode toggle

**User interactions:**
| User Action | What Happens |
|---|---|
| Clicks bookmark tab | Shows saved deities/myths |
| Clicks remove bookmark (✕) | DELETE bookmark → card disappears with animation |
| Clicks a bookmarked item | Navigates to that entity's page |
| Toggles dark/light mode | CSS variables switch → entire app re-themes → preference saved to localStorage |
| Clicks "Edit Profile" | Form appears for username/email changes |

---

### Page 8: CONTRIBUTE (`/contribute`) — Requires Login

**What you see:**
- **Multi-step form wizard** (Step 1 → 2 → 3 → Review → Submit)
- Step 1: Select type (Deity or Myth) and Civilization
- Step 2: Fill in details (name, description, domains/themes, etc.)
- Step 3: Add relationships (associated deities, cross-pantheon connections)
- Review: Preview of the submission before final submit

**User interactions:**
| User Action | What Happens |
|---|---|
| Selects "Deity" + "Greek" → clicks Next | Moves to step 2 with deity-specific fields |
| Fills in deity details → clicks Next | Moves to step 3 for relationships |
| Clicks "Preview" | Shows formatted preview of the submission |
| Clicks "Submit" | POST to API → success toast → redirects to new entity page |
| Clicks "Back" on any step | Returns to previous step (form data preserved) |

---

### Page 9: DISCUSSION FORUM (`/discussions`)

**What you see:**
- **Thread list**: Cards showing discussion title, author, date, upvote/downvote count, reply count
- **Filters**: By civilization, entity type, most recent, most popular
- **Clicking a thread**: Expands to show full thread with nested replies

**User interactions:**
| User Action | What Happens |
|---|---|
| Clicks a thread title | Navigates to `/discussions/{id}` showing full thread |
| Clicks "New Discussion" | Opens form: title + content + optional entity link |
| Clicks ▲ upvote | PUT vote → count updates in real-time |
| Clicks "Reply" | Reply form appears below the post |
| Clicks "Reply" on a reply | Nested reply form appears (1 level deep) |

---

### Global UI Features (Present on All Pages)

| Feature | Behavior |
|---|---|
| **Dark/Light Mode Toggle** | Moon/sun icon in navbar → toggles CSS custom properties → saved in localStorage |
| **Responsive Design** | Bootstrap grid: 3 columns on desktop → 2 on tablet → 1 on mobile |
| **Loading Spinners** | Angular loading indicator while API calls are in progress |
| **Toast Notifications** | Success/error messages appear as dismissible toasts (top-right) |
| **Breadcrumb Navigation** | "Home > Civilizations > Greek > Zeus" — shows navigation path |
| **JWT Auth State** | Navbar shows "Login" when logged out, or username + avatar when logged in |

---

## 9. User Flows — What Happens When You Click

### Flow 1: New User Discovers Zeus

```
1. User opens MythoVerse (/)
   → API: GET /api/civilizations, GET /api/myths/featured
   → Page renders: hero + civilization cards + featured myths

2. User clicks "Greek" civilization card
   → Navigate to /civilizations/1
   → API: GET /api/civilizations/1, GET /api/civilizations/1/deities
   → Page renders: Greek banner + deity cards (Zeus, Poseidon, Athena...)

3. User clicks "Zeus" deity card
   → Navigate to /deities/1
   → API: GET /api/deities/1, GET /api/deities/1/connections, GET /api/reviews?entityType=DEITY&entityId=1
   → Page renders: Zeus profile with attributes, cross-pantheon graph, reviews

4. User sees Zeus is connected to Jupiter (Roman) → clicks "Jupiter"
   → Navigate to /deities/15
   → Same APIs for Jupiter → shows Roman pantheon context
```

### Flow 2: User Registers and Reviews a Myth

```
1. User clicks "Login" in navbar → /login page
2. User clicks "Register" tab → fills form → clicks "Register"
   → API: POST /api/auth/register {username, email, password}
   → Response: {token: "eyJhbG...", user: {id: 42, username: "NoahJ", role: "USER"}}
   → Token stored in localStorage → navbar updates to show "NoahJ"

3. User browses to a myth → /myths/5 (Ragnarök)
   → API: GET /api/myths/5
   → Page renders full myth content

4. User clicks "Write a Review" → review form appears
5. User selects 5 stars, writes review → clicks "Submit"
   → API: POST /api/reviews {entityType: "MYTH", entityId: 5, rating: 5, content: "..."}
   → Header includes: Authorization: Bearer eyJhbG...
   → Response: 201 Created
   → Kafka event published: REVIEW_CREATED {mythId: 5, rating: 5}
   → Mythology Service consumes event → recalculates average rating
   → Review appears in the list with success toast
```

### Flow 3: Search

```
1. User types "thunder" in search bar
   → After 300ms pause (debounce)
   → API: GET /api/search?q=thunder
   → Dropdown shows: Zeus (Deity), Thor (Deity), Mjolnir (Artifact), "Zeus and the Thunderbolt" (Myth)

2. User clicks "Thor"
   → Navigate to /deities/8
   → Thor's deity profile loads
```

---

## 10. Kafka Event Flows

### What Events Flow Through Kafka and Why

```
┌──────────────┐    REVIEW_CREATED     ┌──────────────────┐
│ Review       │ ──────────────────→   │ Mythology Service│ 
│ Service      │    {entityType,       │ (updates average │
│              │     entityId,         │  rating on deity/ │
│              │     rating}           │  myth entity)     │
└──────────────┘                       └──────────────────┘
                                              │
                                              ▼
┌──────────────┐    REVIEW_CREATED     ┌──────────────────┐
│ Review       │ ──────────────────→   │ Search Service   │
│ Service      │                       │ (updates search  │
│              │                       │  index with new   │
│              │                       │  rating data)     │
└──────────────┘                       └──────────────────┘

┌──────────────┐  DISCUSSION_CREATED   ┌──────────────────┐
│ Discussion   │ ──────────────────→   │ Search Service   │
│ Service      │    {title, content,   │ (adds discussion │
│              │     entityType,       │  to search index) │
│              │     entityId}         │                   │
└──────────────┘                       └──────────────────┘
```

**Why Kafka instead of direct HTTP calls?**
- Services stay **decoupled** — Review Service doesn't need to know about Search Service
- If Search Service is down, events are **queued** and processed when it comes back
- Multiple services can **independently react** to the same event
- This is exactly the pattern used in enterprise production systems (like at Infosys)

---

## 11. Authentication & Authorization

### How JWT Auth Works

```
1. User clicks "Login" → sends email + password
   → POST /api/auth/login

2. User Service validates credentials
   → Generates JWT token containing: {userId, username, role, expiry}
   → Returns token to frontend

3. Frontend stores token in localStorage

4. Every subsequent API call includes the token:
   → Header: Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

5. API Gateway (or individual service) validates the JWT
   → If valid → request proceeds
   → If expired/invalid → 401 Unauthorized

6. Token expires after 24 hours → user must re-login
```

### Role-Based Access

| Role | Can Do |
|---|---|
| **Anonymous** (no login) | Browse civilizations, deities, myths, artifacts, read reviews & discussions |
| **USER** | Everything above + write reviews, post discussions, bookmark, manage profile |
| **CONTRIBUTOR** | Everything above + create new deities, myths, and artifacts |
| **ADMIN** | Everything above + create civilizations, manage users, delete any content |

---

## 12. API Testing with Karate

### What We Test

| Test Category | What It Validates |
|---|---|
| **Smoke Tests** | Each endpoint returns correct status codes |
| **CRUD Tests** | Create, read, update, delete operations work correctly |
| **Pagination Tests** | Page/size parameters return correct subsets |
| **Auth Tests** | Protected endpoints reject anonymous requests (401), wrong roles (403) |
| **Validation Tests** | Invalid payloads return proper error messages |
| **Integration Tests** | Cross-service flows (review creation → rating update) work end-to-end |

### Example Test

```gherkin
Feature: Deity API Tests

  Background:
    * url 'http://localhost:8080/api'

  Scenario: List all Greek deities
    Given path '/deities'
    And param civilization = 'GREEK'
    And param page = 0
    And param size = 10
    When method GET
    Then status 200
    And match response.content[*].civilization.name contains 'Greek'
    And match response.totalElements == '#number'

  Scenario: Creating a deity requires authentication
    Given path '/deities'
    And request { name: 'Test God', title: 'Test', civilizationId: 1 }
    When method POST
    Then status 401

  Scenario: Authenticated contributor can create a deity
    Given path '/deities'
    And header Authorization = 'Bearer ' + contributorToken
    And request { name: 'Helios', title: 'Titan of the Sun', domain: 'Sun', civilizationId: 1 }
    When method POST
    Then status 201
    And match response.name == 'Helios'
```

---

## 13. Build Phases & Timeline

| Phase | What Gets Built | Estimated Time | Status |
|---|---|---|---|
| **Phase 1** | Eureka Server, Config Server, API Gateway, Docker Compose | Week 1-2 | ✅ Complete |
| **Phase 2** | Mythology Service (entities, APIs, seed data, Karate tests) | Week 2-3 | 🔜 Next |
| **Phase 3** | User Service (JWT auth, registration, profiles, roles) | Week 3-4 | ⬜ Pending |
| **Phase 4** | Review + Discussion Services (ratings, forums, Kafka events) | Week 4-5 | ⬜ Pending |
| **Phase 5** | Angular Frontend (all pages, routing, forms, dark mode) | Week 5-7 | ⬜ Pending |
| **Phase 6** | Search Service, CI/CD, Docker full-stack, deployment | Week 7-8 | ⬜ Pending |

---

## 14. Resume Skills Covered

| Resume Skill | Where in MythoVerse | How It's Demonstrated |
|---|---|---|
| **Java** | All 5 backend services | 5 independent Spring Boot applications |
| **Spring Boot** | Every microservice | REST controllers, JPA repositories, service layer |
| **Microservices** | Overall architecture | 5 services + gateway + discovery + config |
| **REST APIs** | 30+ endpoints | Full CRUD with pagination, filtering, sorting |
| **Apache Kafka** | Review & Discussion events | Async event-driven communication |
| **SQL** | 4 databases, 10+ tables | Complex queries, joins, aggregations |
| **Git & GitHub** | Version control | Branching, PRs, GitHub Actions CI/CD |
| **Karate Framework** | API test suites | Functional, integration, and regression tests |
| **API Automation Testing** | Karate tests across all services | Auth flow testing, payload validation |
| **Angular** | Entire frontend SPA | Components, routing, guards, services, RxJS |
| **Bootstrap** | All UI pages | Responsive grid, cards, modals, dark/light mode |
| **Azure DevOps** | GitHub Projects | Kanban boards, work items (equivalent workflow) |
| **Software Architecture** | System design | Microservices patterns, event-driven, API gateway |
| **Data Structures & Algorithms** | Cross-pantheon connections | Graph traversal (BFS) to find deity parallels |
| **Problem Solving** | Complex domain modeling | Multi-entity relationships across civilizations |

---

*This document serves as the complete blueprint for MythoVerse. Every page, every click, every API call, and every database table is specified above. We build from this.*
