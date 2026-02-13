# Bharat Shield – System Design Document

## 1. System Architecture Overview

User → Frontend → Backend API → AI Model → Result → User

Cloud-hosted using AWS infrastructure.

---

## 2. High-Level Architecture

1. User uploads media via web interface.
2. File stored in Amazon S3.
3. Backend triggers detection:
   - AWS Lambda OR EC2-hosted model.
4. AI model processes media.
5. Detection result generated.
6. Response returned to frontend.
7. Report generated and stored.

---

## 3. Component Design

### 3.1 Frontend Layer
- Responsive UI
- Drag & Drop Upload
- Progress Indicator
- Result Visualization
- Heatmap Display

### 3.2 Backend Layer
- REST API using Flask/FastAPI
- File validation
- S3 integration
- AI inference trigger
- Report generation

### 3.3 AI Model Layer
- Pre-trained CNN
- Frame extraction for video
- Face detection preprocessing
- Feature extraction
- Binary classification (Real / Fake)

### 3.4 Database Layer
- Store:
  - Upload metadata
  - Detection result
  - Timestamp
  - Confidence score

---

## 4. AWS Architecture Diagram (Textual)

User
 ↓
Frontend (Hosted on EC2 / S3 Static Hosting)
 ↓
API Gateway
 ↓
AWS Lambda
 ↓
S3 (Media Storage)
 ↓
AI Model (EC2)
 ↓
DynamoDB (Results Storage)

---

## 5. Security Design

- HTTPS enabled
- Secure file upload validation
- Temporary storage cleanup
- AWS IAM role-based access
- Cognito authentication

---

## 6. Scalability Design

- Auto-scaling EC2
- Lambda auto-scaling
- S3 unlimited storage
- Load balancer support

---

## 7. Future Enhancements

- Browser extension
- WhatsApp fake media bot
- Real-time social media scanning
- Mobile app version
- Multilingual support (Indian languages)

---

## 8. Risks & Mitigation

Risk: False positives  
Mitigation: Confidence threshold tuning

Risk: Large video processing delay  
Mitigation: Frame sampling technique

Risk: Data misuse  
Mitigation: Auto-delete uploaded media after processing
