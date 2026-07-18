
# 🌾 AI Krishi Assistant

# API Documentation

**Document Version:** 1.0
**Project Version:** 0.1.0
**Status:** Planning
**API Style:** REST API
**API Version:** v1

---

# 1. API Overview

AI Krishi Assistant-এর Backend API Frontend, Database এবং AI Service-এর মধ্যে communication তৈরি করবে।

```text
┌──────────────┐
│   Frontend   │
└──────┬───────┘
       │
       │ REST API
       ▼
┌──────────────┐
│  Backend API │
└───┬──────┬───┘
    │      │
    ▼      ▼
Database  AI Service
```

---

# 2. Base URL

Development:

```text
http://localhost:3000/api/v1
```

Production:

```text
https://api.example.com/api/v1
```

> Production URL project deployment-এর সময় নির্ধারণ করা হবে।

---

# 3. API Standards

## Request Format

```text
Content-Type: application/json
```

Image upload-এর ক্ষেত্রে:

```text
Content-Type: multipart/form-data
```

---

## Response Format

সাধারণ response format:

```json
{
  "success": true,
  "data": {},
  "message": "Success"
}
```

---

# 4. HTTP Status Codes

| Status Code | Meaning               |
| ----------- | --------------------- |
| 200         | Success               |
| 201         | Created               |
| 400         | Bad Request           |
| 401         | Unauthorized          |
| 403         | Forbidden             |
| 404         | Not Found             |
| 422         | Validation Error      |
| 500         | Internal Server Error |
| 503         | Service Unavailable   |

---

# 5. Authentication APIs

---

## 5.1 Register User

### Endpoint

```text
POST /auth/register
```

### Request

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "mobile": "9876543210",
  "password": "SecurePassword123"
}
```

### Response

```json
{
  "success": true,
  "message": "User registered successfully",
  "data": {
    "user_id": "user-001",
    "name": "Rahul"
  }
}
```

---

## 5.2 Login User

### Endpoint

```text
POST /auth/login
```

### Request

```json
{
  "email": "rahul@example.com",
  "password": "SecurePassword123"
}
```

### Response

```json
{
  "success": true,
  "message": "Login successful",
  "data": {
    "access_token": "jwt-token",
    "user": {
      "id": "user-001",
      "name": "Rahul"
    }
  }
}
```

---

## 5.3 Get Current User

### Endpoint

```text
GET /auth/me
```

### Headers

```text
Authorization: Bearer <access_token>
```

### Response

```json
{
  "success": true,
  "data": {
    "id": "user-001",
    "name": "Rahul",
    "email": "rahul@example.com"
  }
}
```

---

# 6. User APIs

---

## 6.1 Get User Profile

### Endpoint

```text
GET /users/me
```

### Authentication

Required.

### Response

```json
{
  "success": true,
  "data": {
    "id": "user-001",
    "name": "Rahul",
    "preferred_language": "bn"
  }
}
```

---

## 6.2 Update User Profile

### Endpoint

```text
PATCH /users/me
```

### Request

```json
{
  "name": "Rahul Kumar",
  "preferred_language": "bn"
}
```

---

# 7. Crop Analysis APIs

---

## 7.1 Create Crop Analysis

এই endpoint-এর মাধ্যমে user crop image upload করবেন।

### Endpoint

```text
POST /analyses
```

### Authentication

Required.

### Content-Type

```text
multipart/form-data
```

### Form Data

```text
image: rice_leaf.jpg
crop_type: rice
```

---

## Request Flow

```text
Frontend
   ↓
POST /analyses
   ↓
Backend
   ↓
Validate Image
   ↓
Create Analysis
   ↓
AI Processing
```

---

## Initial Response

```json
{
  "success": true,
  "message": "Image uploaded successfully",
  "data": {
    "analysis_id": "analysis-001",
    "status": "PENDING"
  }
}
```

---

# 8. Get Analysis Status

### Endpoint

```text
GET /analyses/:analysisId
```

### Example

```text
GET /analyses/analysis-001
```

### Response

```json
{
  "success": true,
  "data": {
    "id": "analysis-001",
    "crop_type": "rice",
    "status": "PROCESSING"
  }
}
```

---

# 9. Completed Analysis Response

```json
{
  "success": true,
  "data": {
    "id": "analysis-001",
    "crop_type": "rice",
    "status": "COMPLETED",
    "prediction": {
      "disease_code": "brown_spot",
      "disease_name_en": "Brown Spot",
      "disease_name_bn": "বাদামি দাগ রোগ",
      "confidence_score": 0.87
    }
  }
}
```

---

# 10. Get Analysis History

### Endpoint

```text
GET /analyses
```

### Query Parameters

```text
?page=1
&limit=10
&crop_type=rice
```

### Example

```text
GET /analyses?page=1&limit=10
```

### Response

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "analysis-001",
        "crop_type": "rice",
        "status": "COMPLETED",
        "prediction": "brown_spot",
        "confidence_score": 0.87,
        "created_at": "2026-07-18T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 1
    }
  }
}
```

---

# 11. Retry Analysis

যদি analysis failed হয়, user পুনরায় চেষ্টা করতে পারবেন।

### Endpoint

```text
POST /analyses/:analysisId/retry
```

### Response

```json
{
  "success": true,
  "message": "Analysis restarted",
  "data": {
    "analysis_id": "analysis-001",
    "status": "PENDING"
  }
}
```

---

# 12. Disease APIs

---

## 12.1 Get All Diseases

### Endpoint

```text
GET /diseases
```

### Response

```json
{
  "success": true,
  "data": [
    {
      "code": "healthy_leaf",
      "name_en": "Healthy Leaf",
      "name_bn": "সুস্থ পাতা"
    },
    {
      "code": "brown_spot",
      "name_en": "Brown Spot",
      "name_bn": "বাদামি দাগ রোগ"
    }
  ]
}
```

---

## 12.2 Get Disease Details

### Endpoint

```text
GET /diseases/:code
```

### Example

```text
GET /diseases/brown_spot
```

### Response

```json
{
  "success": true,
  "data": {
    "code": "brown_spot",
    "name_en": "Brown Spot",
    "name_bn": "বাদামি দাগ রোগ",
    "description_bn": "ধানের পাতায় বাদামি দাগ দেখা যেতে পারে।"
  }
}
```

---

# 13. AI Service API

AI Service Backend-এর internal service হিসেবে কাজ করবে।

---

## 13.1 Analyze Image

### Endpoint

```text
POST /internal/ai/analyze
```

### Request

```json
{
  "image_url": "https://storage.example.com/image.jpg",
  "crop_type": "rice"
}
```

### Response

```json
{
  "prediction": "brown_spot",
  "confidence": 0.87,
  "model_version": "rice-disease-v1"
}
```

---

# 14. AI Prediction Flow

```text
Backend
   ↓
Send Image URL
   ↓
AI Service
   ↓
Load Model
   ↓
Preprocess Image
   ↓
Run Inference
   ↓
Generate Prediction
   ↓
Return Result
```

---

# 15. AI Confidence Rules

```text
Confidence >= 0.85
        ↓
High Confidence
```

```text
0.60 <= Confidence < 0.85
        ↓
Medium Confidence
```

```text
Confidence < 0.60
        ↓
Low Confidence
```

---

## Example

```text
0.87 → High
0.72 → Medium
0.43 → Low
```

---

# 16. Bengali Response Generation

Backend বা AI response layer prediction-কে Bengali explanation-এ convert করবে।

### Input

```json
{
  "disease_code": "brown_spot",
  "confidence": 0.87
}
```

### Output

```json
{
  "title_bn": "সম্ভাব্য সমস্যা: বাদামি দাগ রোগ",
  "description_bn": "পাতায় বাদামি দাগ দেখা যাচ্ছে।",
  "warning_bn": "এটি একটি প্রাথমিক AI analysis।"
}
```

---

# 17. Error Response Format

সব error একই structure অনুসরণ করবে।

```json
{
  "success": false,
  "error": {
    "code": "INVALID_IMAGE",
    "message": "Invalid image file"
  }
}
```

---

# 18. Common Error Codes

| Error Code          | Meaning                 |
| ------------------- | ----------------------- |
| INVALID_IMAGE       | Invalid image           |
| FILE_TOO_LARGE      | File too large          |
| UNAUTHORIZED        | Login required          |
| INVALID_CREDENTIALS | Wrong login credentials |
| ANALYSIS_NOT_FOUND  | Analysis not found      |
| AI_SERVICE_ERROR    | AI service error        |
| AI_LOW_CONFIDENCE   | Low confidence          |
| INTERNAL_ERROR      | Server error            |

---

# 19. Authentication Flow

```text
User
  ↓
Login API
  ↓
Backend Validates Credentials
  ↓
JWT Generated
  ↓
Frontend Stores Token
  ↓
Protected API Request
  ↓
Authorization Header
```

---

## Authorization Header

```text
Authorization: Bearer <JWT_TOKEN>
```

---

# 20. API Security

API security requirements:

* HTTPS
* JWT authentication
* Password hashing
* Input validation
* File validation
* Rate limiting
* Authorization checks
* Secure error responses

---

# 21. API Rate Limiting

ভবিষ্যতে abuse প্রতিরোধের জন্য rate limiting থাকবে।

Example:

```text
100 requests / 15 minutes / user
```

AI analysis-এর জন্য আলাদা limit থাকতে পারে:

```text
20 analyses / hour / user
```

---

# 22. API Versioning

API versioning ব্যবহার করা হবে।

```text
/api/v1
```

ভবিষ্যতে:

```text
/api/v2
```

এতে পুরনো client compatibility বজায় রাখা সহজ হবে।

---

# 23. Future Weather APIs

### Get Current Weather

```text
GET /weather/current
```

### Get Forecast

```text
GET /weather/forecast
```

---

# 24. Future Voice APIs

### Speech-to-Text

```text
POST /voice/transcribe
```

### AI Question

```text
POST /assistant/ask
```

### Text-to-Speech

```text
POST /voice/synthesize
```

---

# 25. Future Field APIs

```text
POST   /fields
GET    /fields
GET    /fields/:fieldId
PATCH  /fields/:fieldId
DELETE /fields/:fieldId
```

---

# 26. Future IoT APIs

```text
POST /iot/sensors/data
GET  /fields/:fieldId/sensors
GET  /fields/:fieldId/soil-data
```

---

# 27. Future Drone APIs

```text
POST /drone/analyses
GET  /drone/analyses/:id
GET  /fields/:fieldId/health-map
```

---

# 28. Complete MVP API Map

```text
/api/v1
│
├── /auth
│   ├── POST /register
│   ├── POST /login
│   └── GET  /me
│
├── /users
│   ├── GET   /me
│   └── PATCH /me
│
├── /analyses
│   ├── POST / 
│   ├── GET  /
│   ├── GET  /:id
│   └── POST /:id/retry
│
└── /diseases
    ├── GET /
    └── GET /:code
```

---

# 29. Complete MVP API Flow

```text
POST /auth/register
        ↓
POST /auth/login
        ↓
POST /analyses
        ↓
GET /analyses/:id
        ↓
AI Prediction
        ↓
GET /analyses
```

---

# 30. API Development Priority

## Priority 1

```text
POST /auth/register
POST /auth/login
```

## Priority 2

```text
POST /analyses
GET /analyses/:id
```

## Priority 3

```text
GET /analyses
```

## Priority 4

```text
GET /diseases
GET /diseases/:code
```

---

# 31. API Status

```text
Status: Designed

MVP APIs:
✓ Authentication
✓ User Profile
✓ Crop Analysis
✓ Analysis History
✓ Disease Information
✓ AI Service Integration

Future APIs:
○ Weather
○ Voice Assistant
○ IoT
○ Drone
```

---

# 32. Final MVP API Flow

```text
┌──────────────┐
│   Frontend   │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│ POST /auth/login │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ POST /analyses   │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│   AI Service     │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Prediction       │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Bengali Result   │
└──────────────────┘
```

---

## Current Target

```text
Authentication
      ↓
Image Upload
      ↓
AI Analysis
      ↓
Prediction
      ↓
Bengali Result
      ↓
History
```
