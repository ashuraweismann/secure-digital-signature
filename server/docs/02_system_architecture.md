# System Architecture

---

## 1. Architecture Style
The system follows a **3-tier architecture**:

- Presentation Layer (Frontend)
- Application Layer (Backend API)
- Data Layer (Database)

---

## 2. Technology Stack

### Frontend
- React.js
- React Router
- Axios

### Backend
- Node.js
- Express.js

### Database
- MongoDB (Atlas Free Tier)

### Security Tools
- JWT (Authentication)
- bcrypt (Password hashing)
- crypto (Document hashing)

---

## 3. System Flow

1. User registers or logs in
2. User uploads a document
3. System generates SHA-256 hash
4. User signs document digitally
5. Signature is stored in database
6. Other users verify document integrity
7. All actions logged in audit system

---

## 4. High-Level Architecture Diagram

```text
React Frontend
      ↓
Express API Server
      ↓
Authentication Middleware (JWT)
      ↓
Signature & Hashing Service
      ↓
MongoDB Database