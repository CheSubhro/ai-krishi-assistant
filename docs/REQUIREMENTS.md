
# 🌾 AI Krishi Assistant

# Requirements Document

**Document Version:** 1.0
**Project Version:** 0.1.0
**Status:** Planning
**Primary MVP:** Rice Leaf Disease Detection

---

# 1. Introduction

এই document-এ AI Krishi Assistant project-এর functional এবং non-functional requirements সংজ্ঞায়িত করা হয়েছে।

প্রথম version-এর লক্ষ্য হলো:

> একজন user যেন ধানের পাতার ছবি upload করে AI-এর মাধ্যমে সম্ভাব্য রোগের প্রাথমিক prediction পেতে পারেন এবং ফলাফল বাংলায় দেখতে পারেন।

---

# 2. Project Scope

## 2.1 MVP Scope

প্রথম version-এ নিম্নলিখিত feature থাকবে:

```text
User
  ↓
Image Upload
  ↓
Image Validation
  ↓
AI Analysis
  ↓
Disease Prediction
  ↓
Confidence Score
  ↓
Bengali Result
```

---

## 2.2 Out of Scope for MVP

নিম্নলিখিত feature প্রথম version-এ থাকবে না:

* Drone integration
* IoT sensor
* Soil sensor
* Automated pesticide recommendation
* Automated drone operation
* Market price prediction
* Full-scale farming automation

এই feature-গুলো ভবিষ্যৎ version-এ যুক্ত করা হবে।

---

# 3. User Types

## 3.1 Farmer

Farmer-এর কাজ:

* Crop image upload করা
* AI analysis result দেখা
* Bengali information পড়া
* নিজের পূর্ববর্তী analysis দেখা

---

## 3.2 Administrator

Administrator-এর কাজ:

* User management
* Uploaded image monitoring
* Prediction data দেখা
* Disease class management
* System monitoring

---

## 3.3 Future: Agriculture Expert

ভবিষ্যতে agriculture expert:

* AI prediction review করতে পারবেন
* Correct disease classification দিতে পারবেন
* Agricultural knowledge যোগ করতে পারবেন

---

# 4. Functional Requirements

## FR-001: User Registration

System user registration support করবে।

### Input

* Name
* Mobile number অথবা email
* Password

### Expected Result

User সফলভাবে account তৈরি করতে পারবেন।

---

## FR-002: User Login

User authentication system-এ login করতে পারবেন।

### Input

* Email / Mobile number
* Password

### Expected Result

সফল login-এর পরে user dashboard দেখতে পারবেন।

---

## FR-003: Crop Image Upload

User ধানের পাতার ছবি upload করতে পারবেন।

### Supported Format

* JPG
* JPEG
* PNG

### Initial Maximum Size

```text
Maximum File Size: 10 MB
```

---

## FR-004: Image Validation

System upload করা image validate করবে।

System check করবে:

* File type
* File size
* Image readability
* Image availability

### Invalid Image Example

```text
File is not a valid image.
```

---

## FR-005: AI Image Analysis

Valid image AI service-এ পাঠানো হবে।

```text
Image
  ↓
AI Model
  ↓
Prediction
```

AI model সম্ভাব্য class শনাক্ত করবে।

---

## FR-006: Disease Classification

MVP-তে system নিম্নলিখিত class support করবে:

```text
1. Healthy Leaf
2. Brown Spot
3. Leaf Blast
4. Bacterial Leaf Blight
```

---

## FR-007: Confidence Score

AI prediction-এর সঙ্গে confidence score প্রদান করা হবে।

### Example

```text
Disease: Brown Spot

Confidence: 87%
```

Confidence score user-কে prediction-এর certainty সম্পর্কে ধারণা দেবে।

---

## FR-008: Bengali Result

AI result বাংলায় প্রদর্শিত হবে।

### Example

```text
সম্ভাব্য সমস্যা: ধানের বাদামি দাগ রোগ

Confidence: 87%

পাতায় বাদামি দাগ দেখা যাচ্ছে।
আরও নিশ্চিত ফলাফলের জন্য পরিষ্কার ছবি ব্যবহার করুন।
```

---

## FR-009: Low Confidence Handling

যদি AI confidence কম হয়, system user-কে সতর্ক করবে।

### Example

```text
AI নিশ্চিতভাবে সমস্যাটি শনাক্ত করতে পারেনি।

অনুগ্রহ করে:
- আরও পরিষ্কার ছবি upload করুন
- পাতার কাছ থেকে ছবি তুলুন
- পর্যাপ্ত আলো ব্যবহার করুন
```

---

## FR-010: Analysis History

User পূর্ববর্তী analysis দেখতে পারবেন।

### History Data

* Image
* Prediction
* Confidence score
* Date
* Analysis status

---

## FR-011: Analysis Status

প্রতিটি analysis-এর status থাকবে।

```text
PENDING
PROCESSING
COMPLETED
FAILED
```

---

# 5. Backend Requirements

Backend system নিম্নলিখিত কাজ করবে:

```text
Frontend
   ↓
Backend API
   ↓
Image Validation
   ↓
AI Service
   ↓
Prediction
   ↓
Database
   ↓
Frontend Response
```

Backend-এর দায়িত্ব:

* Authentication
* Image upload
* Image storage
* AI service communication
* Prediction storage
* History retrieval

---

# 6. AI Service Requirements

AI service:

1. Image গ্রহণ করবে
2. Image preprocess করবে
3. Model prediction করবে
4. Class return করবে
5. Confidence score return করবে

### Expected Response

```json
{
  "prediction": "brown_spot",
  "confidence": 0.87
}
```

---

# 7. Database Requirements

System-এর database-এ নিম্নলিখিত data সংরক্ষণ করা হবে।

## User

```text
User
├── id
├── name
├── email
├── mobile
├── password_hash
└── created_at
```

---

## Crop Analysis

```text
CropAnalysis
├── id
├── user_id
├── image_url
├── crop_type
├── prediction
├── confidence
├── status
└── created_at
```

---

# 8. API Requirements

## Authentication

```text
POST /api/auth/register
POST /api/auth/login
```

---

## Image Analysis

```text
POST /api/analysis
GET  /api/analysis/:id
GET  /api/analysis/history
```

---

## Example Request

```text
POST /api/analysis
```

### Request

```text
multipart/form-data
```

```text
image = rice_leaf.jpg
```

---

## Example Response

```json
{
  "id": "analysis_001",
  "crop": "rice",
  "prediction": "brown_spot",
  "confidence": 0.87,
  "status": "COMPLETED"
}
```

---

# 9. Frontend Requirements

Frontend application-এ নিম্নলিখিত screen থাকবে।

## 9.1 Welcome Screen

```text
AI Krishi Assistant

[Start Analysis]
```

---

## 9.2 Login Screen

```text
Mobile / Email
Password

[Login]
```

---

## 9.3 Dashboard

```text
Welcome, Farmer

[Analyze Crop]
[History]
[Weather - Coming Soon]
```

---

## 9.4 Image Upload Screen

```text
Upload Rice Leaf Image

[Take Photo]
[Choose From Gallery]

[Analyze]
```

---

## 9.5 Result Screen

```text
Analysis Result

Crop: Rice

Possible Disease:
Brown Spot

Confidence:
87%

বাংলায় বিস্তারিত তথ্য
```

---

# 10. Non-Functional Requirements

## NFR-001: Usability

Application সহজ হতে হবে।

কৃষকের জন্য:

* কম text
* বড় button
* সহজ navigation
* Bengali language support

---

## NFR-002: Performance

Image upload এবং analysis reasonable সময়ের মধ্যে সম্পন্ন হওয়া উচিত।

Target:

```text
Image Upload: < 5 seconds
AI Analysis: < 10 seconds
```

> বাস্তব performance network এবং AI model-এর উপর নির্ভর করবে।

---

## NFR-003: Availability

System যতটা সম্ভব available থাকতে হবে।

---

## NFR-004: Security

System:

* Password hash করবে
* Authentication ব্যবহার করবে
* Unauthorized API access prevent করবে
* User data protect করবে

---

## NFR-005: Scalability

ভবিষ্যতে system support করতে পারবে:

```text
100 Users
      ↓
1,000 Users
      ↓
10,000+ Users
```

---

## NFR-006: Localization

প্রথম priority:

```text
Bengali
```

Future:

```text
Hindi
English
Other Regional Languages
```

---

# 11. AI Safety Requirements

AI result:

* নিশ্চিত diagnosis হিসেবে প্রদর্শিত হবে না
* সম্ভাব্য prediction হিসেবে দেখানো হবে
* confidence score দেখানো হবে
* low-confidence result-এর ক্ষেত্রে সতর্কতা দেখানো হবে

### Example

```text
⚠️ এটি একটি AI-based preliminary analysis।

চূড়ান্ত সিদ্ধান্তের জন্য কৃষি বিশেষজ্ঞের পরামর্শ নিন।
```

---

# 12. Future Requirements

## Weather Intelligence

```text
Weather API
     ↓
Weather Data
     ↓
AI Analysis
     ↓
Farming Advice
```

---

## Voice Assistant

```text
Farmer Voice
     ↓
Speech-to-Text
     ↓
AI
     ↓
Bengali Response
     ↓
Text-to-Speech
```

---

## Soil Intelligence

```text
Soil Sensor
     ↓
IoT
     ↓
Backend
     ↓
AI
     ↓
Recommendation
```

---

## Drone Intelligence

```text
Drone Image
     ↓
AI Image Analysis
     ↓
Field Health Map
```

---

# 13. MVP Acceptance Criteria

MVP সম্পূর্ণ হয়েছে বলে ধরা হবে যদি:

* [ ] User account তৈরি করতে পারেন
* [ ] User login করতে পারেন
* [ ] User rice leaf image upload করতে পারেন
* [ ] System image validate করতে পারে
* [ ] AI image analyze করতে পারে
* [ ] Disease class return করতে পারে
* [ ] Confidence score return করতে পারে
* [ ] Result Bengali language-এ প্রদর্শিত হয়
* [ ] Analysis history সংরক্ষণ হয়
* [ ] Low-confidence warning দেখানো হয়

---

# 14. MVP Definition

```text
MVP =

Authentication
        +
Image Upload
        +
AI Analysis
        +
Disease Prediction
        +
Confidence Score
        +
Bengali Result
        +
Analysis History
```

---

# 15. Requirement Priority

## Must Have

* User registration
* User login
* Image upload
* Image validation
* AI prediction
* Confidence score
* Bengali result

## Should Have

* Analysis history
* Image quality checking
* Admin dashboard

## Could Have

* Voice input
* Weather information
* Multiple crop support

## Future

* IoT
* Drone
* Smart farming automation

````


````

