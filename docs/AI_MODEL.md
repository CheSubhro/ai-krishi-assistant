
# 🌾 AI Krishi Assistant

# AI Model Design

**Document Version:** 1.0
**Project Version:** 0.1.0
**Status:** Planning
**Model Purpose:** Rice Leaf Disease Detection

---

# 1. Objective

AI model-এর মূল লক্ষ্য হলো ধানের পাতার ছবি বিশ্লেষণ করে সম্ভাব্য রোগ শনাক্ত করা।

```text
Input:
ধানের পাতার ছবি

       ↓

AI Model

       ↓

Output:
সম্ভাব্য রোগ
+
Confidence Score
```

---

# 2. MVP Model Scope

প্রথম version-এ শুধুমাত্র ধানের পাতার ছবি নিয়ে কাজ করা হবে।

### Initial Classes

```text
1. Healthy Leaf
2. Brown Spot
3. Leaf Blast
4. Bacterial Leaf Blight
```

---

# 3. Model Input

```text
Image
  ↓
RGB Image
  ↓
Resize
  ↓
224 x 224 Pixels
  ↓
Model Input
```

### Input Specification

```text
Image Type: RGB
Image Size: 224 x 224
Channels: 3
```

---

# 4. Model Output

```json
{
  "prediction": "brown_spot",
  "confidence": 0.87
}
```

---

# 5. AI Model Pipeline

```text
┌────────────────┐
│  Input Image   │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│ Image Quality  │
│    Check       │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│ Preprocessing  │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│  AI Model      │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│ Classification │
└───────┬────────┘
        │
        ▼
┌────────────────┐
│  Prediction    │
└────────────────┘
```

---

# 6. Dataset

AI model-এর quality dataset-এর উপর অনেকটাই নির্ভর করবে।

```text
Dataset
   ↓
Clean Images
   ↓
Correct Labels
   ↓
Train / Validation / Test
   ↓
Model Training
```

---

# 7. Dataset Structure

```text
dataset/
│
├── train/
│   ├── healthy/
│   ├── brown_spot/
│   ├── leaf_blast/
│   └── bacterial_leaf_blight/
│
├── validation/
│   ├── healthy/
│   ├── brown_spot/
│   ├── leaf_blast/
│   └── bacterial_leaf_blight/
│
└── test/
    ├── healthy/
    ├── brown_spot/
    ├── leaf_blast/
    └── bacterial_leaf_blight/
```

---

# 8. Dataset Split

প্রাথমিকভাবে:

```text
Training Data:
70%

Validation Data:
15%

Testing Data:
15%
```

```text
100% Dataset
      │
      ├── 70% Training
      ├── 15% Validation
      └── 15% Testing
```

---

# 9. Dataset Quality

প্রতিটি image-এর জন্য:

* Clear image
* Correct disease label
* Proper lighting
* Different angles
* Different backgrounds
* Different growth stages

---

# 10. Local Dataset Strategy

আপনার project-এর সবচেয়ে বড় advantage হতে পারে local dataset।

```text
Local Farmers
      ↓
Collect Images
      ↓
Verify Disease
      ↓
Add Correct Label
      ↓
Local Dataset
      ↓
Better Model
```

---

## Target Dataset Growth

```text
Phase 1:
100 Images

Phase 2:
500 Images

Phase 3:
1,000 Images

Phase 4:
5,000+ Images
```

---

# 11. Data Collection Process

```text
Farmer
  ↓
Takes Photo
  ↓
Uploads Photo
  ↓
AI Prediction
  ↓
Expert Verification
  ↓
Verified Dataset
```

---

# 12. Data Labeling

প্রতিটি image-এর সঠিক label থাকা দরকার।

### Example

```text
image_001.jpg
      ↓
brown_spot

image_002.jpg
      ↓
healthy

image_003.jpg
      ↓
leaf_blast
```

---

# 13. Data Preprocessing

Model training-এর আগে:

```text
Original Image
      ↓
Resize
      ↓
Normalize
      ↓
Augmentation
      ↓
Training Data
```

---

# 14. Image Augmentation

একই image-এর বিভিন্ন variation তৈরি করা যায়।

```text
Original
   ↓
Rotation
   ↓
Flip
   ↓
Zoom
   ↓
Brightness Change
   ↓
Training Variation
```

এতে model বিভিন্ন পরিস্থিতিতে ভালো কাজ করতে পারে।

---

# 15. Model Approach

প্রথম version-এর জন্য:

```text
Transfer Learning
```

অর্থাৎ একটি pre-trained image model-এর উপর agriculture-specific training করা হবে।

---

# 16. Model Architecture

Conceptual architecture:

```text
Input Image
     ↓
Feature Extraction
     ↓
Deep Neural Network
     ↓
Classification Layer
     ↓
Softmax
     ↓
Disease Probability
```

---

# 17. Prediction Example

```text
Input Image
     ↓
Model
     ↓
Probabilities
```

```text
Healthy Leaf              0.08
Brown Spot                0.87
Leaf Blast                0.03
Bacterial Leaf Blight     0.02
```

Final prediction:

```text
Brown Spot
Confidence: 87%
```

---

# 18. Confidence Score

Confidence score model-এর prediction certainty বোঝায়।

```text
0.90 - 1.00
High Confidence

0.70 - 0.89
Medium-High Confidence

0.50 - 0.69
Low Confidence

Below 0.50
Uncertain
```

---

# 19. Low Confidence Handling

যদি confidence কম হয়:

```text
AI Prediction
      ↓
Confidence < 60%
      ↓
Uncertain Result
```

User-কে বলা হবে:

```text
“ছবিটি দেখে নিশ্চিতভাবে সমস্যা শনাক্ত করা যাচ্ছে না।
আরও পরিষ্কার ছবি তুলুন অথবা কৃষি বিশেষজ্ঞের পরামর্শ নিন।”
```

---

# 20. Model Evaluation

Model evaluation-এর জন্য:

```text
Accuracy
Precision
Recall
F1 Score
Confusion Matrix
```

---

# 21. Accuracy

```text
Correct Predictions
───────────────────── × 100
Total Predictions
```

Example:

```text
900 Correct
1000 Total

Accuracy = 90%
```

---

# 22. Precision

একটি disease বলার পর কতবার সঠিক হয়েছে।

```text
True Positive
────────────────────────
All Positive Predictions
```

---

# 23. Recall

আসল disease-এর কতগুলো model শনাক্ত করতে পেরেছে।

```text
True Positive
────────────────────────
All Actual Positive Cases
```

---

# 24. F1 Score

Precision এবং Recall-এর balance।

```text
F1 Score =
2 × Precision × Recall
──────────────────────
Precision + Recall
```

---

# 25. Confusion Matrix

```text
                  Predicted
              Healthy  Brown  Blast
Actual
Healthy          ✓       ✗      ✗

Brown            ✗       ✓      ✗

Blast            ✗       ✗      ✓
```

এতে বোঝা যায় কোন disease-এর সঙ্গে কোন disease confuse হচ্ছে।

---

# 26. Model Versioning

প্রতিটি model-এর version থাকবে।

```text
rice-disease-v1
rice-disease-v2
rice-disease-v3
```

---

## Version Example

```text
v1:
4 Disease Classes

v2:
More Local Images

v3:
More Disease Classes

v4:
Multiple Crops
```

---

# 27. Model Registry

```text
Model Registry
      │
      ├── rice-disease-v1
      ├── rice-disease-v2
      └── rice-disease-v3
```

প্রতিটি version-এর সঙ্গে:

```text
Model Name
Version
Accuracy
Dataset Size
Training Date
Status
```

---

# 28. AI Inference Service

Training এবং prediction আলাদা রাখা হবে।

```text
Training
    ↓
Model File
    ↓
AI Inference Service
    ↓
Prediction
```

---

# 29. AI Service Architecture

```text
┌──────────────┐
│ Backend API  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ AI Service   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Load Model   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Image Input  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│ Prediction   │
└──────────────┘
```

---

# 30. AI Model API

### Endpoint

```text
POST /internal/ai/analyze
```

### Request

```json
{
  "image_url": "image-url",
  "crop_type": "rice"
}
```

### Response

```json
{
  "disease_code": "brown_spot",
  "confidence": 0.87,
  "model_version": "rice-disease-v1"
}
```

---

# 31. Model Training Pipeline

```text
Dataset
   ↓
Data Cleaning
   ↓
Data Labeling
   ↓
Train / Validation / Test Split
   ↓
Training
   ↓
Evaluation
   ↓
Model Selection
   ↓
Deployment
```

---

# 32. Model Improvement Loop

```text
User Images
      ↓
AI Prediction
      ↓
Low Confidence / Incorrect Result
      ↓
Expert Verification
      ↓
New Training Data
      ↓
Retraining
      ↓
Better Model
```

---

# 33. Human-in-the-Loop

AI-এর prediction সবসময় final truth হিসেবে ধরা হবে না।

```text
AI
 ↓
Prediction
 ↓
Confidence
 ↓
Human Verification
 ↓
Improved Dataset
```

---

# 34. Model Safety

AI response-এ:

```text
High Confidence
      ↓
Possible Disease
```

কিন্তু:

```text
AI Result ≠ Final Agricultural Diagnosis
```

User-এর জন্য safe message:

```text
“এটি AI-এর প্রাথমিক বিশ্লেষণ।
নিশ্চিত সিদ্ধান্তের জন্য কৃষি বিশেষজ্ঞের পরামর্শ নিন।”
```

---

# 35. Model Deployment

```text
Trained Model
      ↓
Model File
      ↓
AI Service
      ↓
Container
      ↓
Cloud Server
      ↓
Production
```

---

# 36. AI Model Monitoring

Production-এ track করা হবে:

```text
Prediction Count
Average Confidence
Low Confidence Rate
Processing Time
Error Rate
```

---

# 37. Model Drift

সময়ের সঙ্গে data পরিবর্তিত হতে পারে।

```text
Old Dataset
      ↓
Old Model
      ↓
New Field Conditions
      ↓
Accuracy Decline
```

তাই নিয়মিত:

```text
New Data
   ↓
Retraining
   ↓
New Model Version
```

---

# 38. Future Model Expansion

## Phase 1

```text
Rice Leaf Disease
```

## Phase 2

```text
Rice
+
Potato
+
Tomato
```

## Phase 3

```text
Multiple Crops
+
Pest Detection
+
Nutrient Deficiency
```

---

# 39. Future AI Capabilities

```text
Crop Disease
      +
Pest Detection
      +
Weather Data
      +
Soil Data
      +
Field Images
      ↓
Smart Agriculture Intelligence
```

---

# 40. Current MVP AI Scope

```text
Input:
Rice Leaf Image

       ↓

AI Model

       ↓

Output:
Disease Class
+
Confidence Score
+
Bengali Explanation
```

---

# 41. AI Model Status

```text
Status: Architecture Defined

Current Classes:
✓ Healthy Leaf
✓ Brown Spot
✓ Leaf Blast
✓ Bacterial Leaf Blight

Future:
○ More Diseases
○ More Crops
○ Pest Detection
○ Nutrient Deficiency
○ Local Bengali Dataset
```

---

# 42. Final AI Model Vision

```text
                 Farmer Image
                      │
                      ▼
              Image Quality Check
                      │
                      ▼
                 Preprocessing
                      │
                      ▼
                  AI Model
                      │
                      ▼
               Disease Prediction
                      │
                      ▼
                Confidence Score
                      │
                      ▼
              Bengali Explanation
                      │
                      ▼
             Farmer Decision Support
```

---

## Current Target

```text
Rice Leaf Image
      ↓
AI Model
      ↓
Disease Prediction
      ↓
Confidence Score
      ↓
Bengali Result
```
