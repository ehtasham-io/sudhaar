# Sudhaar — Civic Issue Reporting Platform

> Citizens report. Authorities respond. NGOs fund. Everyone sees the proof.

![Django](https://img.shields.io/badge/Django-5.0-092E20?style=flat-square&logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-3.14-ff1709?style=flat-square&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-3.4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

<!-- Add a screenshot here once deployed -->
<!-- ![Sudhaar Screenshot](docs/screenshot.png) -->

---

## The Problem

In Pakistani cities, reporting a broken road or burst pipe means calling someone who doesn't answer, or filing a form that disappears. There's no record. No follow-up. No accountability.

Sudhaar (*Urdu: سدھار — improvement*) fixes that. Built for Narowal District, it gives every stakeholder — citizen, NGO, government official — a single platform where issues are filed, tracked, funded, and resolved with a public audit trail.

---

## Features

### Citizens
- Report civic issues — Roads, Water, Sanitation, Electricity, Health, Environment, Education — with photo and GPS pin
- Track your report through a live timeline: **Open → Verified → In Progress → Resolved**
- Upvote issues filed by others to push high-priority problems to the top
- Comment on any issue and watch the resolution unfold

### NGOs
- Launch fundraising campaigns with itemised budget breakdowns
- Submit expense reports with receipt images — donors see every rupee accounted for
- Track donations, donor count, and campaign progress from a dedicated NGO dashboard

### Government Officials
- View all issues sorted by upvotes, category, or priority
- Update status in one click — the platform automatically logs every change to the timeline
- Access resolution rate stats and district-wide analytics

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│              React 19 + TypeScript Frontend               │
│              Vite · Tailwind · Framer Motion              │
│                                                           │
│  /               LandingPage    live stats from API       │
│  /dashboard      Dashboard      citizen issue feed        │
│  /dashboard/ngo  NGODashboard   campaign management       │
│  /reports        MyReports      personal report history   │
│  /donate         DonationPage   campaign discovery        │
└──────────────────────┬───────────────────────────────────┘
                       │  Axios · JWT Bearer Token
┌──────────────────────▼───────────────────────────────────┐
│               Django REST Framework                        │
│                                                           │
│  /api/auth/         register · login (email) · refresh   │
│  /api/issues/       CRUD + upvote + comments + timeline  │
│  /api/campaigns/    role-filtered queryset               │
│  /api/donations/    user-scoped + signal-synced totals   │
│  /api/transparency/ expense reports + receipts           │
│  /api/dashboard/    aggregate stats                      │
└──────────────────────┬───────────────────────────────────┘
                       │  Django ORM
┌──────────────────────▼───────────────────────────────────┐
│  User  ·  Issue  ·  IssueTimeline  ·  IssueUpvote        │
│  Comment  ·  Campaign  ·  BudgetItem                     │
│  Donation  ·  TransparencyReport                         │
│                            SQLite (dev) · PostgreSQL-ready│
└──────────────────────────────────────────────────────────┘
```

### Issue Status Flow

```
Open → Pending → Verified → In Progress → Resolved
                                        ↘ Rejected
                                Critical (escalated)
```

Every transition is automatically logged to `IssueTimeline`. Nothing gets lost.

---

## Data Models

| Model | Key Fields |
|-------|-----------|
| `User` | Role (citizen / ngo / official), CNIC, phone, organization |
| `Issue` | 9 categories, 7 status states, GPS coordinates, upvotes, image |
| `IssueTimeline` | Auto-generated on every status change via `Issue.save()` |
| `IssueUpvote` | `unique_together` prevents double voting |
| `Comment` | Threaded comments with owner checks |
| `Campaign` | Goal, raised amount, donor count, `progress_percentage` property |
| `BudgetItem` | Line-item cost breakdown per campaign |
| `Donation` | Amount, anonymous flag, payment method, transaction ID |
| `TransparencyReport` | Receipt image, amount spent, linked campaign |

---

## Technical Highlights

### 1. Email-based JWT authentication
Django defaults to username login. `CustomTokenObtainPairSerializer` overrides `username_field` and `validate()` to accept email instead — the JWT standard is preserved, the developer experience is standard, and no frontend changes were needed.

### 2. Automated status timeline via `Issue.save()`
The `save()` method is overridden to detect when `status` changes. Every transition automatically creates an `IssueTimeline` entry and manages the `resolved_at` timestamp. No developer can forget to log a status change — the model enforces it.

### 3. Signal-driven donation aggregation
`post_save` and `post_delete` signals on `Donation` recalculate `Campaign.raised_amount` using a database aggregate after every change. The campaign total is mathematically guaranteed to match the donation records — no manual update paths that can drift.

### 4. Role-filtered querysets
`CampaignViewSet.get_queryset()` serves three different datasets from one ViewSet: NGOs see their own campaigns including unverified ones; everyone else sees only verified, active campaigns. Role logic lives in one place.

### 5. Optimistic UI with automatic rollback
`IssueCard` updates vote count and state instantly on click, notifies the parent component, then fires the API call. If the request fails, both local state and parent state roll back to pre-click values. Zero loading spinners on upvotes; guaranteed consistency on failure.

### 6. Type-safe API contract
`types.ts` defines `Issue`, `IssueStatus`, and `IssueCategory` with dual field names (`desc` / `description`, `author` / `author_name`) to match different serializer contexts. TypeScript absorbs the API inconsistency at the type layer instead of scattering null checks across components.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.12 · Django 5.0.1 |
| API | Django REST Framework 3.14 |
| Auth | SimpleJWT 5.3 (email-based) |
| CORS | django-cors-headers |
| Filtering | django-filter |
| Images | Pillow |
| Frontend | React 19 · TypeScript 5.9 |
| Build | Vite 7 |
| Styling | Tailwind CSS 3 |
| Routing | React Router v7 |
| Animation | Framer Motion |
| Maps | Leaflet + React Leaflet |
| Charts | Recharts |
| Icons | Lucide React |
| Database | SQLite (dev) · PostgreSQL-ready |

---

## Project Structure

```
sudhaar/
├── backend/
│   ├── api/
│   │   ├── models.py          241 lines · 10 models
│   │   ├── serializers.py     288 lines · 12 serializers
│   │   ├── views.py           326 lines · 7 ViewSets/APIViews
│   │   ├── urls.py            router + auth + stats endpoints
│   │   ├── signals.py         donation → campaign sync
│   │   └── validators.py      CNIC · phone · password · name
│   ├── sudhaar_backend/
│   │   ├── settings.py        Django config
│   │   └── urls.py            root URL conf + media
│   ├── manage.py
│   └── requirements.txt
│
└── src/
    ├── features/
    │   ├── auth/              LandingPage · LoginPage · RegisterPage
    │   ├── dashboard/         Dashboard · NGODashboard · CampaignManagement · TransparencyHub
    │   ├── issues/            MyReports · IssueCard · ReportModal · types.ts
    │   ├── donations/         DonationPage · CampaignModal · CampaignCard
    │   └── transparency/      TransparencyPage · ResolvedArchivePage
    ├── components/
    │   ├── layout/            DashboardLayout · ProtectedRoute · AuthLayout
    │   └── ui/                ImageWithFallback
    ├── services/              auth · issues · campaigns · api (Axios wrappers)
    ├── config/api.ts          base URL + endpoint constants
    └── App.tsx                router + role-based dashboard switch
```

---

## Getting Started

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate       # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Set environment variable (never commit your secret key)
export DJANGO_SECRET_KEY="your-secret-key-here"

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

API → `http://localhost:8000`  
Admin → `http://localhost:8000/admin`

**Seed test data (optional)**
```bash
python create_dummy_users.py
python create_dummy_issues.py
python create_dummy_campaigns.py
```

### Frontend

```bash
npm install
npm run dev
```

App → `http://localhost:5173`

---

## API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/register/` | — | Register (citizen / ngo / official) |
| POST | `/api/auth/login/` | — | Login with email → returns JWT |
| GET | `/api/issues/` | — | All issues (paginated) |
| POST | `/api/issues/` | ✓ | File new issue |
| POST | `/api/issues/{id}/upvote/` | ✓ | Upvote an issue |
| POST | `/api/issues/{id}/update_status/` | ✓ Official | Change status + log timeline |
| GET | `/api/issues/stats/` | — | Resolution stats (landing page) |
| GET | `/api/campaigns/` | — | Verified campaigns |
| POST | `/api/campaigns/` | ✓ NGO | Create campaign |
| POST | `/api/donations/` | ✓ | Make donation |
| GET | `/api/dashboard/stats/` | ✓ | Platform-wide stats |

---

## Environment

Create `backend/.env` (never commit this):

```
DJANGO_SECRET_KEY=your-secret-key-here
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
```

---

## Course Context

Built for the *Software Engineering* course at  
**University of Engineering & Technology (UET) Lahore** — Narowal Campus, 2025.

---

## Author

**Muhammad Ehtasham Ali**  
BS Computer Science — UET Lahore

[LinkedIn](https://linkedin.com/in/m-ehtasham-ali) · [GitHub](https://github.com/ehtasham-io)