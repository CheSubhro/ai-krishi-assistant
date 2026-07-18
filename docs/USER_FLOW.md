
# 🌾 AI Krishi Assistant

# User Flow

**Document Version:** 1.0
**Project Version:** 0.1.0
**Status:** Planning

---

# 1. Overview

এই document-এ AI Krishi Assistant-এর user journey এবং application-এর বিভিন্ন screen-এর flow বর্ণনা করা হয়েছে।

প্রথম MVP-এর মূল user flow:

```text
Open Application
       ↓
Login / Register
       ↓
Dashboard
       ↓
Upload Rice Leaf Image
       ↓
Image Validation
       ↓
AI Analysis
       ↓
View Result
       ↓
Save Analysis History
```

---

# 2. Primary User

## Farmer

Farmer-এর প্রধান কাজ:

```text
ছবি তুলবেন
     ↓
Upload করবেন
     ↓
AI Analysis করবেন
     ↓
বাংলায় Result দেখবেন
```

---

# 3. Complete User Journey

```text
┌──────────────────────┐
│   Open Application    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│  Login / Registration │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│      Dashboard       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   Analyze Crop       │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│ Upload / Take Photo  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   Image Validation   │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   AI Processing      │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   View AI Result     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   Analysis History   │
└──────────────────────┘
```

---

# 4. Application Entry Flow

## Step 1: Open Application

User application খুলবেন।

### Screen

```text
🌾 AI Krishi Assistant

আপনার স্মার্ট কৃষি সহায়ক

[Get Started]
```

---

## Step 2: Authentication Decision

```text
User
  ↓
Already Registered?
  │
  ├── Yes → Login
  │
  └── No → Register
```

---

# 5. Registration Flow

## User Flow

```text
Register
   ↓
Enter Name
   ↓
Enter Mobile / Email
   ↓
Enter Password
   ↓
Submit
   ↓
Account Created
   ↓
Dashboard
```

---

## Registration Screen

```text
নাম
[________________]

মোবাইল / Email
[________________]

Password
[________________]

[Create Account]
```

---

## Validation

System check করবে:

* Name empty কি না
* Mobile/email valid কি না
* Password valid কি না
* User already registered কি না

### Error Example

```text
এই মোবাইল নম্বরটি ইতিমধ্যে ব্যবহার করা হয়েছে।
```

---

# 6. Login Flow

```text
Login
  ↓
Enter Credentials
  ↓
Validate
  ↓
Success?
  │
  ├── Yes → Dashboard
  │
  └── No → Show Error
```

### Error Example

```text
মোবাইল নম্বর অথবা password সঠিক নয়।
```

---

# 7. Dashboard Flow

Login-এর পরে user dashboard দেখতে পাবেন।

```text
┌──────────────────────────┐
│ শুভেচ্ছা, কৃষক           │
│                          │
│ [📷 ফসল পরীক্ষা করুন]    │
│                          │
│ [📋 পূর্বের রিপোর্ট]     │
│                          │
│ [🌦️ আবহাওয়া - Coming]  │
└──────────────────────────┘
```

---

# 8. Crop Analysis Flow

## Step 1: Start Analysis

User button চাপবেন:

```text
[📷 ফসল পরীক্ষা করুন]
```

তারপর system image upload screen দেখাবে।

---

# 9. Image Capture Flow

User দুটি option পাবেন:

```text
┌──────────────────────────┐
│  ধানের পাতার ছবি দিন     │
│                          │
│ [📷 ছবি তুলুন]           │
│                          │
│ [🖼️ Gallery থেকে নিন]    │
└──────────────────────────┘
```

---

## Option A: Take Photo

```text
Open Camera
     ↓
Take Photo
     ↓
Preview Image
     ↓
Use Photo / Retake
```

---

## Option B: Gallery

```text
Open Gallery
     ↓
Select Image
     ↓
Preview Image
     ↓
Use Image / Choose Another
```

---

# 10. Image Validation Flow

Image select করার পরে system validation করবে।

```text
Image Selected
      ↓
Is Valid Image?
      │
      ├── Yes → Continue
      │
      └── No → Show Error
```

---

## Valid Image

```text
Image
  ↓
Valid Format?
  ↓
Valid Size?
  ↓
Readable?
  ↓
Continue Analysis
```

---

## Invalid Image

### Error Example

```text
এই ছবিটি বিশ্লেষণ করা যাচ্ছে না।

অনুগ্রহ করে:
- পরিষ্কার ছবি তুলুন
- পাতাটি কাছ থেকে তুলুন
- পর্যাপ্ত আলো ব্যবহার করুন
```

---

# 11. Image Quality Guidance

User-কে ছবি তোলার সময় guide করা হবে।

### Good Image

```text
✓ পাতাটি পরিষ্কার
✓ পর্যাপ্ত আলো
✓ পাতার কাছ থেকে ছবি
✓ Blur নেই
```

### Bad Image

```text
✗ খুব দূর থেকে তোলা
✗ অন্ধকার
✗ বেশি blur
✗ পাতাটি দেখা যাচ্ছে না
```

---

# 12. AI Analysis Flow

Valid image backend-এ পাঠানো হবে।

```text
User Image
    ↓
Frontend
    ↓
Backend API
    ↓
Image Storage
    ↓
AI Service
    ↓
Model Prediction
    ↓
Confidence Score
    ↓
Database
    ↓
Result
```

---

# 13. Analysis Status Flow

```text
PENDING
   ↓
PROCESSING
   ↓
COMPLETED
```

যদি সমস্যা হয়:

```text
PENDING
   ↓
PROCESSING
   ↓
FAILED
```

---

# 14. Loading Screen

AI analysis চলার সময়:

```text
🌾 আপনার ছবিটি বিশ্লেষণ করা হচ্ছে...

অনুগ্রহ করে অপেক্ষা করুন।
```

### Backend Status

```text
Status: PROCESSING
```

---

# 15. Result Flow

AI analysis complete হলে:

```text
AI Prediction
      ↓
Confidence Score
      ↓
Bengali Translation
      ↓
Result Screen
```

---

## Example Result

```text
🌾 Analysis Result

ফসল:
ধান

সম্ভাব্য সমস্যা:
Brown Spot Disease

Confidence:
87%

বাংলায়:
পাতায় বাদামি দাগ দেখা যাচ্ছে।
এটি Brown Spot রোগের লক্ষণ হতে পারে।

⚠️ এটি একটি প্রাথমিক AI analysis।
```

---

# 16. Confidence-Based Result Flow

```text
Prediction
     ↓
Confidence Level
     │
     ├── High → Show Result
     │
     ├── Medium → Show Result + Warning
     │
     └── Low → Request Better Image
```

---

## High Confidence

```text
Confidence: 85%+
```

### Result

```text
সম্ভাব্য রোগ: Brown Spot
```

---

## Medium Confidence

```text
Confidence: 60% - 84%
```

### Result

```text
সম্ভাব্য সমস্যা: Brown Spot

⚠️ আরও নিশ্চিত ফলাফলের জন্য পরিষ্কার ছবি upload করুন।
```

---

## Low Confidence

```text
Confidence: Below 60%
```

### Result

```text
AI নিশ্চিতভাবে রোগ শনাক্ত করতে পারেনি।

[আবার ছবি তুলুন]
```

---

# 17. Analysis History Flow

Result database-এ save হবে।

```text
Analysis Complete
       ↓
Save Result
       ↓
History
```

---

## History Screen

```text
📋 আমার রিপোর্ট

────────────────
ধান
Brown Spot
87%
18 July 2026
────────────────

ধান
Healthy Leaf
94%
17 July 2026
────────────────
```

---

# 18. View Previous Analysis

```text
History
   ↓
Select Report
   ↓
View Image
   ↓
View Prediction
   ↓
View Confidence
   ↓
View Bengali Explanation
```

---

# 19. Error Flow

## Network Error

```text
Upload
  ↓
Network Error
  ↓
Show Message
```

### Message

```text
ইন্টারনেট সংযোগ পরীক্ষা করুন এবং আবার চেষ্টা করুন।
```

---

## AI Service Error

```text
Image Uploaded
      ↓
AI Service Failed
      ↓
Retry
```

### Message

```text
এই মুহূর্তে AI analysis করা যাচ্ছে না।

[আবার চেষ্টা করুন]
```

---

## Server Error

```text
Server Error
     ↓
Log Error
     ↓
Show User-Friendly Message
```

---

# 20. Complete MVP User Flow

```text
┌──────────────┐
│    Farmer    │
└──────┬───────┘
       ↓
┌──────────────┐
│ Login/Register│
└──────┬───────┘
       ↓
┌──────────────┐
│  Dashboard   │
└──────┬───────┘
       ↓
┌──────────────┐
│ Analyze Crop │
└──────┬───────┘
       ↓
┌──────────────┐
│ Upload Image │
└──────┬───────┘
       ↓
┌──────────────┐
│   Validate   │
└──────┬───────┘
       ↓
┌──────────────┐
│ AI Processing│
└──────┬───────┘
       ↓
┌──────────────┐
│   Prediction │
└──────┬───────┘
       ↓
┌──────────────┐
│ Bengali Result│
└──────┬───────┘
       ↓
┌──────────────┐
│ Save History │
└──────────────┘
```

---

# 21. Future User Flow — Bengali AI Assistant

```text
Farmer
   ↓
Voice / Text Question
   ↓
Speech-to-Text
   ↓
AI Processing
   ↓
Agricultural Knowledge
   ↓
Bengali Response
   ↓
Text / Voice Output
```

---

# 22. Future User Flow — Weather

```text
Farmer Location
      ↓
Weather API
      ↓
Weather Data
      ↓
AI Analysis
      ↓
Farming Advice
```

---

# 23. Future User Flow — Soil Sensor

```text
Soil Sensor
      ↓
IoT Device
      ↓
Internet
      ↓
Backend
      ↓
AI Analysis
      ↓
Recommendation
```

---

# 24. Future User Flow — Drone

```text
Drone
  ↓
Aerial Image
  ↓
Upload
  ↓
AI Analysis
  ↓
Field Health Map
  ↓
Problem Area Detection
```

---

# 25. MVP User Experience Principle

Application-এর user experience হবে:

```text
Simple
  +
Fast
  +
Bengali
  +
Visual
  +
Farmer-Friendly
```

---

# 26. Final MVP Flow

```text
📱 Open App
     ↓
🔐 Login
     ↓
🏠 Dashboard
     ↓
📷 Take / Upload Photo
     ↓
🔍 AI Analysis
     ↓
🌾 Disease Prediction
     ↓
📊 Confidence Score
     ↓
🗣️ Bengali Explanation
     ↓
📋 Save History
```

---

## Current User Flow Status

```text
Status: Defined

Current Flow:
Login
  ↓
Dashboard
  ↓
Image Upload
  ↓
AI Analysis
  ↓
Bengali Result
  ↓
History
```
