
# 🌾 AI Krishi Assistant

# Project Structure

**Document Version:** 1.0
**Project Version:** 0.1.0
**Status:** Planning

---

# 1. Repository Overview

AI Krishi Assistant একটি modular monorepo structure অনুসরণ করবে।

```text
ai-krishi-assistant/
│
├── apps/
│   ├── web/
│   └── mobile/
│
├── services/
│   ├── api/
│   └── ai-service/
│
├── packages/
│   ├── shared-types/
│   └── shared-config/
│
├── docs/
│
├── infrastructure/
│
├── scripts/
│
├── .env.example
├── .gitignore
├── README.md
└── package.json
```

---

# 2. Complete Project Structure

```text
ai-krishi-assistant/
│
├── apps/
│   │
│   ├── web/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── layouts/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── store/
│   │   │   ├── types/
│   │   │   └── utils/
│   │   │
│   │   ├── public/
│   │   ├── tests/
│   │   ├── package.json
│   │   └── README.md
│   │
│   └── mobile/
│       ├── src/
│       │   ├── screens/
│       │   ├── components/
│       │   ├── navigation/
│       │   ├── services/
│       │   ├── hooks/
│       │   ├── store/
│       │   ├── types/
│       │   └── utils/
│       │
│       ├── assets/
│       ├── tests/
│       ├── package.json
│       └── README.md
│
├── services/
│   │
│   ├── api/
│   │   ├── src/
│   │   │   ├── config/
│   │   │   ├── modules/
│   │   │   │   ├── auth/
│   │   │   │   ├── users/
│   │   │   │   ├── analyses/
│   │   │   │   └── diseases/
│   │   │   │
│   │   │   ├── middleware/
│   │   │   ├── database/
│   │   │   ├── routes/
│   │   │   ├── common/
│   │   │   └── main.ts
│   │   │
│   │   ├── tests/
│   │   ├── migrations/
│   │   ├── package.json
│   │   └── README.md
│   │
│   └── ai-service/
│       ├── app/
│       │   ├── api/
│       │   ├── core/
│       │   ├── models/
│       │   ├── schemas/
│       │   ├── services/
│       │   └── main.py
│       │
│       ├── model/
│       │   ├── weights/
│       │   └── metadata/
│       │
│       ├── training/
│       │   ├── datasets/
│       │   ├── notebooks/
│       │   ├── scripts/
│       │   └── train.py
│       │
│       ├── tests/
│       ├── requirements.txt
│       └── README.md
│
├── packages/
│   │
│   ├── shared-types/
│   │   ├── src/
│   │   └── package.json
│   │
│   └── shared-config/
│       ├── src/
│       └── package.json
│
├── docs/
│   ├── PROJECT_OVERVIEW.md
│   ├── REQUIREMENTS.md
│   ├── ROADMAP.md
│   ├── USER_FLOW.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── API_DOCUMENTATION.md
│   ├── AI_MODEL.md
│   └── PROJECT_STRUCTURE.md
│
├── infrastructure/
│   ├── docker/
│   ├── database/
│   └── deployment/
│
├── scripts/
│   ├── setup.sh
│   ├── seed-database.ts
│   └── validate-environment.ts
│
├── .env.example
├── .gitignore
├── README.md
└── package.json
```

---

# 3. Architecture Overview

```text
                 ┌──────────────┐
                 │  Web App     │
                 └──────┬───────┘
                        │
                 ┌──────▼───────┐
                 │ Mobile App   │
                 └──────┬───────┘
                        │
                        ▼
                 ┌──────────────┐
                 │  API Service │
                 └──────┬───────┘
                        │
              ┌─────────┼─────────┐
              │         │         │
              ▼         ▼         ▼
          Database  AI Service  Storage
```

---

# 4. Frontend Structure

## Web Application

```text
apps/web/
│
├── src/
│   │
│   ├── components/
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── ImageUploader/
│   │   ├── AnalysisCard/
│   │   └── LoadingSpinner/
│   │
│   ├── pages/
│   │   ├── Login/
│   │   ├── Register/
│   │   ├── Dashboard/
│   │   ├── UploadAnalysis/
│   │   ├── AnalysisResult/
│   │   └── History/
│   │
│   ├── services/
│   │   ├── apiClient.ts
│   │   ├── authApi.ts
│   │   └── analysisApi.ts
│   │
│   ├── hooks/
│   │   ├── useAuth.ts
│   │   └── useAnalysis.ts
│   │
│   ├── store/
│   │   └── authStore.ts
│   │
│   └── utils/
│       ├── validation.ts
│       └── formatters.ts
```

---

# 5. Mobile Application Structure

```text
apps/mobile/
│
├── src/
│   │
│   ├── screens/
│   │   ├── LoginScreen
│   │   ├── RegisterScreen
│   │   ├── HomeScreen
│   │   ├── CameraScreen
│   │   ├── AnalysisScreen
│   │   └── HistoryScreen
│   │
│   ├── components/
│   │   ├── PrimaryButton
│   │   ├── ImagePreview
│   │   └── PredictionCard
│   │
│   ├── navigation/
│   │   └── AppNavigator
│   │
│   ├── services/
│   │   ├── apiClient
│   │   └── analysisService
│   │
│   └── store/
│       └── authStore
```

---

# 6. Backend Structure

Backend-এ feature-based modular architecture ব্যবহার করা হবে।

```text
services/api/src/
│
├── config/
│   ├── env.ts
│   └── database.ts
│
├── modules/
│   │
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── auth.routes.ts
│   │   ├── auth.schema.ts
│   │   └── auth.types.ts
│   │
│   ├── users/
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.routes.ts
│   │   └── user.types.ts
│   │
│   ├── analyses/
│   │   ├── analysis.controller.ts
│   │   ├── analysis.service.ts
│   │   ├── analysis.routes.ts
│   │   ├── analysis.schema.ts
│   │   └── analysis.types.ts
│   │
│   └── diseases/
│       ├── disease.controller.ts
│       ├── disease.service.ts
│       ├── disease.routes.ts
│       └── disease.types.ts
│
├── middleware/
│   ├── auth.middleware.ts
│   ├── error.middleware.ts
│   └── validation.middleware.ts
│
├── database/
│   ├── migrations/
│   └── seeders/
│
├── common/
│   ├── errors/
│   ├── logger/
│   └── response/
│
└── main.ts
```

---

# 7. Backend Request Flow

```text
HTTP Request
     ↓
Route
     ↓
Middleware
     ↓
Controller
     ↓
Service
     ↓
Repository / Database
     ↓
Response
```

---

# 8. Example Analysis Flow

```text
POST /analyses
       ↓
analysis.routes.ts
       ↓
auth.middleware.ts
       ↓
analysis.controller.ts
       ↓
analysis.service.ts
       ↓
AI Service
       ↓
Database
       ↓
Response
```

---

# 9. AI Service Structure

```text
services/ai-service/
│
├── app/
│   │
│   ├── api/
│   │   └── routes/
│   │       └── prediction.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   └── logging.py
│   │
│   ├── models/
│   │   └── predictor.py
│   │
│   ├── schemas/
│   │   └── prediction_schema.py
│   │
│   ├── services/
│   │   ├── image_processor.py
│   │   └── prediction_service.py
│   │
│   └── main.py
│
├── model/
│   ├── weights/
│   │   └── rice-disease-v1
│   │
│   └── metadata/
│       └── model-info.json
│
└── training/
    ├── datasets/
    ├── notebooks/
    ├── scripts/
    └── train.py
```

---

# 10. AI Request Flow

```text
Backend API
    ↓
AI Service
    ↓
Image Processor
    ↓
Model Loader
    ↓
Prediction Service
    ↓
Prediction Response
```

---

# 11. Shared Types

Frontend এবং Backend-এর মধ্যে common types রাখা যেতে পারে।

```text
packages/shared-types/
│
└── src/
    ├── user.ts
    ├── analysis.ts
    ├── prediction.ts
    └── disease.ts
```

---

## Example

```typescript
export interface Analysis {
  id: string;
  cropType: string;
  status: AnalysisStatus;
}
```

---

# 12. Environment Configuration

`.env.example`:

```text
DATABASE_URL=
JWT_SECRET=
AI_SERVICE_URL=
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
```

---

# 13. Environment Separation

```text
.env.development
.env.test
.env.production
```

---

## Development

```text
Local Database
Local AI Service
Local API
```

---

## Production

```text
Cloud Database
Cloud API
Production AI Service
Cloud Storage
```

---

# 14. Docker Structure

```text
infrastructure/docker/
│
├── api.Dockerfile
├── ai-service.Dockerfile
└── docker-compose.yml
```

---

# 15. Local Development Architecture

```text
┌──────────────┐
│ Web / Mobile │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ API :3000    │
└──────┬───────┘
       │
       ├─────────────► PostgreSQL
       │
       └─────────────► AI Service :8000
```

---

# 16. Git Branch Strategy

```text
main
 │
 ├── develop
 │     │
 │     ├── feature/auth
 │     ├── feature/image-analysis
 │     ├── feature/ai-service
 │     └── feature/history
 │
 └── release/*
```

---

# 17. Commit Convention

```text
feat: add image upload API
fix: fix analysis status bug
docs: update API documentation
test: add analysis service tests
refactor: improve prediction service
chore: update dependencies
```

---

# 18. Testing Structure

```text
tests/
│
├── unit/
│   ├── auth/
│   ├── analyses/
│   └── diseases/
│
├── integration/
│   └── api/
│
└── e2e/
    └── user-analysis-flow/
```

---

# 19. Testing Flow

```text
Unit Test
    ↓
Integration Test
    ↓
API Test
    ↓
End-to-End Test
```

---

# 20. Documentation Structure

```text
docs/
│
├── PROJECT_OVERVIEW.md
├── REQUIREMENTS.md
├── ROADMAP.md
├── USER_FLOW.md
├── SYSTEM_ARCHITECTURE.md
├── DATABASE_DESIGN.md
├── API_DOCUMENTATION.md
├── AI_MODEL.md
└── PROJECT_STRUCTURE.md
```

---

# 21. Development Order

```text
1. Repository Setup
        ↓
2. Backend Setup
        ↓
3. Database Setup
        ↓
4. Authentication
        ↓
5. Image Upload
        ↓
6. AI Service
        ↓
7. Analysis Result
        ↓
8. Frontend Integration
        ↓
9. Testing
        ↓
10. Deployment
```

---

# 22. MVP Repository

প্রথম version-এ পুরো structure না বানিয়ে এই simplified structure যথেষ্ট:

```text
ai-krishi-assistant/
│
├── apps/
│   └── web/
│
├── services/
│   ├── api/
│   └── ai-service/
│
├── docs/
│
├── .env.example
├── README.md
└── package.json
```

---

# 23. Recommended Starting Structure

প্রথম coding phase-এ:

```text
ai-krishi-assistant/
│
├── apps/
│   └── web/
│
├── services/
│   ├── api/
│   └── ai-service/
│
├── docs/
│
├── .gitignore
├── .env.example
└── README.md
```

এখনই অপ্রয়োজনীয় infrastructure তৈরি না করাই ভালো।

---

# 24. Feature Development Structure

প্রতিটি feature:

```text
Feature
  ↓
Frontend
  ↓
API
  ↓
Database
  ↓
AI / External Service
```

---

## Example

```text
Image Analysis
      ↓
Upload UI
      ↓
POST /analyses
      ↓
crop_analyses
      ↓
AI Service
      ↓
predictions
```

---

# 25. Future Module Expansion

```text
services/
│
├── api/
│
├── ai-service/
│
├── weather-service/
│
├── voice-service/
│
└── drone-service/
```

---

# 26. Project Architecture Principle

```text
Small MVP
    ↓
Modular Architecture
    ↓
Independent Services
    ↓
Scalable Platform
```

---

# 27. Current Project Status

```text
✓ Documentation
✓ System Architecture
✓ Database Design
✓ API Design
✓ AI Model Design
✓ Project Structure
```

---

# 28. Final Repository Vision

```text
                         AI KRISHI ASSISTANT
                                  │
                 ┌────────────────┼────────────────┐
                 │                │                │
                 ▼                ▼                ▼
              Web App         API Service       AI Service
                 │                │                │
                 └────────────────┼────────────────┘
                                  │
                           ┌──────▼──────┐
                           │   Database  │
                           └──────┬──────┘
                                  │
                    ┌─────────────┼─────────────┐
                    │             │             │
                    ▼             ▼             ▼
                Weather          IoT          Drone
```

---

## Current Target

```text
Repository
    ↓
Backend API
    ↓
Database
    ↓
AI Service
    ↓
Frontend
    ↓
Working MVP
```
